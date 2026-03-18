# Isaac Lab Training on Azure — No-Fluff Setup Guide

End-to-end steps to deploy OSMO on Azure and run Isaac Lab reinforcement learning training. Every command you need, nothing you don't.

---

## Prerequisites

Install these on your local machine:

- **Azure CLI** — `az` ([install](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli))
- **Terraform** >= 1.9
- **kubectl**
- **Helm**
- **jq**
- An **Azure subscription** with Contributor role
- An **existing Azure Resource Group**
- A GPU that meets [Isaac Sim system requirements](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html) (RTX 5080 or better recommended)

---

## Step 1: Install the OSMO CLI

```bash
curl -fsSL https://raw.githubusercontent.com/NVIDIA/osmo/main/install.sh | bash
```

Verify:

```bash
osmo --version
```

---

## Step 2: Deploy OSMO on Azure (Automated)

The fastest path. This single script provisions Azure infrastructure (AKS, PostgreSQL, Redis) and deploys all OSMO services via Helm.

```bash
cd deployments/scripts

# Interactive — prompts for subscription ID, resource group, postgres password
./deploy-osmo-minimal.sh --provider azure
```

Or fully non-interactive:

```bash
./deploy-osmo-minimal.sh --provider azure \
  --subscription-id "YOUR-AZURE-SUBSCRIPTION-ID" \
  --resource-group "your-resource-group" \
  --postgres-password "YourSecurePassword123!" \
  --cluster-name "osmo-cluster" \
  --region "East US 2" \
  --non-interactive
```

If you need NGC private registry access:

```bash
./deploy-osmo-minimal.sh --provider azure \
  --subscription-id "YOUR-AZURE-SUBSCRIPTION-ID" \
  --resource-group "your-resource-group" \
  --postgres-password "YourSecurePassword123!" \
  --ngc-api-key "$NGC_API_KEY"
```

What this creates:
- AKS cluster with auto-scaling node pools
- Azure Database for PostgreSQL Flexible Server
- Azure Cache for Redis
- VNet with private/database subnets + NAT Gateway
- All OSMO services (API, UI, Router, Backend Operator)

### Access OSMO After Deployment

```bash
# API docs
kubectl port-forward service/osmo-service 9000:80 -n osmo-minimal
# Visit: http://localhost:9000/api/docs

# Web UI
kubectl port-forward service/osmo-ui 3000:80 -n osmo-minimal
# Visit: http://localhost:3000

# Login via CLI
osmo login http://localhost:9000 --method=dev --username=testuser
```

---

## Step 2 (Alternative): Manual Terraform + Helm Deployment

If you want more control, do it in two stages.

### 2a. Provision Azure Infrastructure with Terraform

```bash
cd deployments/terraform/azure/example

cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` — the key values to set:

```hcl
subscription_id     = "your-azure-subscription-id"
resource_group_name = "your-existing-resource-group-name"
cluster_name        = "osmo-cluster"
azure_region        = "East US 2"
postgres_password   = "REPLACE_WITH_SECURE_PASSWORD"

# For Isaac Lab GPU workloads, use GPU-capable node types:
# node_instance_type = "Standard_NC6s_v3"        # V100
# node_instance_type = "Standard_ND96asr_v4"     # A100
# node_instance_type = "Standard_ND96isr_H100_v5" # H100
```

Deploy:

```bash
az login
terraform init
terraform plan
terraform apply
```

Get kubectl access:

```bash
az aks get-credentials \
  --resource-group $(terraform output -raw resource_group_name) \
  --name $(terraform output -raw aks_cluster_name)

kubectl get nodes
```

### 2b. Deploy OSMO via Helm

Install KAI Scheduler (required prerequisite):

```bash
helm upgrade --install kai-scheduler \
  oci://ghcr.io/nvidia/kai-scheduler/kai-scheduler \
  --version v0.8.1 \
  --create-namespace -n kai-scheduler \
  --set global.nodeSelector.node_group=kai-scheduler \
  --set "scheduler.additionalArgs[0]=--default-staleness-grace-period=-1s" \
  --set "scheduler.additionalArgs[1]=--update-pod-eviction-condition=true" \
  --wait
```

Install OSMO quick-start chart:

```bash
helm repo add osmo https://helm.ngc.nvidia.com/nvidia/osmo
helm repo update

helm upgrade --install osmo osmo/quick-start \
  --create-namespace -n osmo
```

---

## Step 3: Set Up Azure Blob Storage

### Create Storage Account & Container

1. In the [Azure Portal](https://portal.azure.com), create a Storage Account (or use an existing one)
2. Go to the storage account → **Data Storage** → **Containers** → **+ Container**
3. Create a container (e.g., `osmo-data`)

### Configure Networking

In the storage account → **Security + Networking** → **Networking**:
- Set **Public network access** to **Enabled**
- Set scope to **Enabled from all networks**

### Set Up IAM

In the storage account → **Access Control (IAM)** → **Add** → **Add role assignment**:
- Role: **Storage Blob Data Contributor**
- Assign to: your users/service principal

### Get Your Connection String

Storage account → **Access keys** → copy the **Connection string**.

### Register the Credential in OSMO

```bash
osmo credential set my-azure-cred \
  --type DATA \
  --payload \
  endpoint=azure://<your-storage-account-name> \
  region=eastus \
  access_key_id=<your-storage-account-name> \
  access_key="<your-connection-string>"
```

> **Note**: `endpoint` should ONLY have the storage account name (not the full URL). `access_key` is the full Azure connection string. `access_key_id` can be any string (e.g., your storage account name).

URI format for referencing data: `azure://<account>/<container>/<path>`

---

## Step 4: Set Up NGC Registry Credential (for Isaac Lab Image)

The Isaac Lab image (`nvcr.io/nvidia/isaac-lab:2.2.0`) is on NGC. Set up a registry credential:

```bash
osmo credential set ngc-cred \
  --type REGISTRY \
  --payload registry=nvcr.io \
  username='$oauthtoken' \
  auth=<your-ngc-api-key>
```

Get an NGC API key at https://org.ngc.nvidia.com/setup/api-keys (select **Private Registry** in Services).

---

## Step 5: Configure Data Storage in OSMO

Tell OSMO where to store workflow logs and intermediate data:

```bash
# Configure workflow logs storage
cat << EOF > /tmp/workflow_log_config.json
{
  "workflow_log": {
    "credential": {
      "endpoint": "azure://<your-storage-account>/osmo-data/workflows",
      "access_key_id": "<your-storage-account>",
      "access_key": "<your-connection-string>",
      "region": "eastus"
    }
  }
}
EOF

osmo config update WORKFLOW --file /tmp/workflow_log_config.json

# Configure workflow data storage
cat << EOF > /tmp/workflow_data_config.json
{
  "workflow_data": {
    "credential": {
      "endpoint": "azure://<your-storage-account>/osmo-data/workflows",
      "access_key_id": "<your-storage-account>",
      "access_key": "<your-connection-string>",
      "region": "eastus"
    }
  }
}
EOF

osmo config update WORKFLOW --file /tmp/workflow_data_config.json
```

> **Skip this step** if you used the automated `deploy-osmo-minimal.sh` script — it sets up LocalStack S3 storage automatically.

---

## Step 6: Verify the Backend is Online

```bash
osmo pool list
```

You should see something like:

```
Pool      Description    Status    GPU [#]
                                 Quota Used   Quota Limit   Total Usage   Total Capacity
=============================================================================================
default   Default pool   ONLINE    N/A          N/A           0             24
```

If the pool isn't linked to your backend:

```bash
cat << EOF > /tmp/pool_config.json
{
  "pools": {
    "default": {
      "backend": "default",
      "description": "Azure GPU pool"
    }
  }
}
EOF

osmo config update POOL --file /tmp/pool_config.json
```

---

## Step 7: Run Isaac Lab Training

### Option A: Single-GPU Training (Stable Baselines 3)

Save this as `train_policy.yaml`:

```yaml
workflow:
  name: train-robot-policy
  tasks:
  - name: train
    command: ["bash"]
    args: ["/tmp/entry.sh"]
    image: nvcr.io/nvidia/isaac-lab:2.2.0
    environment:
      ACCEPT_EULA: Y
      NO_NUCLEUS: Y
      OMNI_KIT_ALLOW_ROOT: '1'
      OMNI_SERVER: isaac-dev.ov.nvidia.com
    files:
    - contents: |2-

        set -euxo pipefail

        ./isaaclab.sh -p -m tensorboard.main --logdir=logs &

        ./isaaclab.sh -p scripts/reinforcement_learning/sb3/train.py \
          --task Isaac-Velocity-Flat-Unitree-A1-v0 --headless

        apt update && apt install -y ffmpeg
        ./isaaclab.sh -p scripts/reinforcement_learning/sb3/play.py \
          --task Isaac-Velocity-Flat-Unitree-A1-v0 --headless --video --video_length 200

        mv logs/ {{output}}/

        pkill -f "python3 -m tensorboard.main --logdir=logs" || true

      path: /tmp/entry.sh
    outputs:
    - dataset:
        name: robot-policy-dataset
  resources:
    default:
      cpu: 30
      gpu: 1
      memory: 64Gi
      storage: 64Gi
```

Submit:

```bash
osmo workflow submit train_policy.yaml
```

Or download and submit directly:

```bash
curl -O https://raw.githubusercontent.com/NVIDIA/OSMO/main/cookbook/reinforcement_learning/single_gpu/train_policy.yaml
osmo workflow submit train_policy.yaml
```

### Option B: Multi-GPU Training (RSL-RL, single node)

```yaml
workflow:
  name: train-robot-multi-gpu
  tasks:
  - name: train
    command: ["bash"]
    args: ["/tmp/entry.sh"]
    image: nvcr.io/nvidia/isaac-lab:2.2.0
    environment:
      ACCEPT_EULA: Y
      NO_NUCLEUS: Y
      OMNI_KIT_ALLOW_ROOT: '1'
    files:
    - contents: |2-

        set -euxo pipefail

        _isaac_sim/python.sh -m torch.distributed.run --nnodes=1 --nproc_per_node={{num_gpu}} \
          --rdzv_endpoint=localhost:5555 \
          scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Cartpole-v0 \
          --headless --distributed

        mv logs/ {{output}}/

      path: /tmp/entry.sh
    outputs:
    - dataset:
        name: robot-policy-dataset
  resources:
    default:
      cpu: 30
      gpu: {{num_gpu}}
      memory: 64Gi
      storage: 64Gi

default-values:
  num_gpu: 2
```

Submit (default 2 GPUs):

```bash
osmo workflow submit train_policy.yaml
```

Submit with 4 GPUs:

```bash
osmo workflow submit train_policy.yaml --set num_gpu=4
```

### Option C: Multi-Node Training (RSL-RL, distributed)

```yaml
workflow:
  name: train-robot-multi-node
  groups:
  - name: training
    tasks:
    - name: master
      lead: true
      command: ["bash"]
      args: ["/tmp/entry.sh"]
      image: nvcr.io/nvidia/isaac-lab:2.2.0
      environment:
        ACCEPT_EULA: Y
        NO_NUCLEUS: Y
        OMNI_KIT_ALLOW_ROOT: '1'
      files:
      - contents: |2-

          set -euxo pipefail

          _isaac_sim/python.sh -m torch.distributed.run --nproc_per_node={{num_gpu}} --nnodes={{num_nodes}} --node_rank=0 \
            --rdzv_id=123 --rdzv_backend=c10d --rdzv_endpoint=localhost:5555 \
            scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Cartpole-v0 --headless \
            --distributed

          mv logs/ {{output}}/

        path: /tmp/entry.sh
      outputs:
      - dataset:
          name: robot-policy-dataset
    {% for i in range(1, num_nodes) %}
    - name: worker-{{i}}
      command: ["bash"]
      args: ["/tmp/entry.sh"]
      image: nvcr.io/nvidia/isaac-lab:2.2.0
      environment:
        ACCEPT_EULA: Y
        NO_NUCLEUS: Y
        OMNI_KIT_ALLOW_ROOT: '1'
      files:
      - contents: |2-

          set -euxo pipefail

          _isaac_sim/python.sh -m torch.distributed.run --nproc_per_node={{num_gpu}} --nnodes={{num_nodes}} --node_rank={{i}} \
            --rdzv_backend=c10d --rdzv_endpoint={{host:master}}:5555 \
            --rdzv_id=123 scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Cartpole-v0 \
            --headless --distributed

          mv logs/ {{output}}/

        path: /tmp/entry.sh
    {% endfor %}
  resources:
    default:
      cpu: 30
      gpu: {{num_gpu}}
      memory: 64Gi
      storage: 64Gi

default-values:
  num_gpu: 2
  num_nodes: 2
```

Submit:

```bash
osmo workflow submit train_policy.yaml
# Or with custom GPU/node count:
osmo workflow submit train_policy.yaml --set num_gpu=4
```

---

## Step 8: Monitor Training with TensorBoard

While the workflow is running:

```bash
osmo workflow port-forward <workflow-id> train --port 6006
```

Open http://localhost:6006 in your browser.

---

## Step 9: Download Results

After the workflow completes, download the trained policy and videos:

```bash
osmo dataset download robot-policy-dataset ~/
```

Output structure:

```
robot-policy-dataset/
└── logs/
    └── sb3/
        └── Isaac-Velocity-Flat-Unitree-A1-v0/
            └── <date>/
                ├── model.zip
                ├── model_4096000_steps.zip
                ├── model_8192000_steps.zip
                ├── ...
                ├── model_vecnormalize.pkl
                ├── params/
                └── videos/
                    └── play/
                        └── rl-video-step-0.mp4
```

---

## Using Other RL Libraries

Swap out the training script in the entry file. Isaac Lab supports:

| Library | Train Script | Play Script |
|---------|-------------|-------------|
| **Stable Baselines 3** | `scripts/reinforcement_learning/sb3/train.py` | `scripts/reinforcement_learning/sb3/play.py` |
| **RSL-RL** | `scripts/reinforcement_learning/rsl_rl/train.py` | `scripts/reinforcement_learning/rsl_rl/play.py` |
| **RL Games** | `scripts/reinforcement_learning/rl_games/train.py` | `scripts/reinforcement_learning/rl_games/play.py` |
| **SKRL** | `scripts/reinforcement_learning/skrl/train.py` | `scripts/reinforcement_learning/skrl/play.py` |

Example with RSL-RL (Franka arm reaching):

```bash
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
  --task Isaac-Reach-Franka-v0 --headless

apt update && apt install -y ffmpeg
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py \
  --task Isaac-Reach-Franka-v0 --headless --video --video_length 200
```

---

## Cleanup

### Destroy Everything

```bash
# If you used the automated script:
cd deployments/scripts
./deploy-osmo-minimal.sh --provider azure --destroy

# If you used manual Terraform:
cd deployments/terraform/azure/example
terraform destroy
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| **Azure auth errors** | `az login` then `az account set --subscription "your-id"` |
| **Terraform state corrupted** | `cd deployments/terraform/azure/example && rm -rf .terraform* terraform.tfstate*` |
| **Pods failing** | `kubectl logs -n osmo-minimal -l app=osmo-service` |
| **Private AKS cluster access** | `az aks command invoke --resource-group "your-rg" --name "your-cluster" --command "kubectl get pods -n osmo-minimal"` |
| **Backend token expired** | Recreate: `osmo token set backend-token --user backend-operator --expires-at 2027-01-01 --roles osmo-backend`, then update the k8s secret |
| **Pool shows no GPUs** | Make sure your AKS node pool uses GPU VM sizes (Standard_NC*, Standard_ND*) and the NVIDIA device plugin is installed |

---

## Azure GPU VM Quick Reference

| VM Size | GPU | Use Case |
|---------|-----|----------|
| `Standard_NC6s_v3` | 1x V100 | Single-GPU training |
| `Standard_NC24s_v3` | 4x V100 | Multi-GPU training |
| `Standard_ND96asr_v4` | 8x A100 | Large-scale training |
| `Standard_ND96isr_H100_v5` | 8x H100 | Highest performance |
