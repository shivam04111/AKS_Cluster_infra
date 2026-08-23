# 🏗️ Azure Kubernetes Service (AKS) & Container Registry (ACR) Infrastructure

[![Terraform Version](https://img.shields.io/badge/Terraform-%3E%3D%201.3.0-blueviolet?style=flat-square&logo=terraform)](https://www.terraform.io/)
[![Azure Provider](https://img.shields.io/badge/AzureRM-~%3E%203.0-blue?style=flat-square&logo=microsoftazure)](https://registry.terraform.io/providers/hashicorp/azurerm/latest)
[![Platform](https://img.shields.io/badge/Platform-Azure-0078D4?style=flat-square&logo=microsoftazure)](https://azure.microsoft.com/)
[![Environment](https://img.shields.io/badge/Environment-Dev-success?style=flat-square)](./microservice-infra/environments/dev)

A production-ready, highly modular Terraform repository designed to provision and manage **Azure Kubernetes Service (AKS)** clusters, **Azure Container Registries (ACR)**, and associated networking & resource grouping in a structured, reusable manner.

This infrastructure-as-code (IaC) setup follows cloud design patterns, adopting a **decoupled multi-module architecture** that allows teams to easily scale, replicate environments (Dev, QA, Prod), and manage multiple cloud resources dynamically via variable maps.

---

## 🗺️ System Architecture

The following diagram illustrates how the modular setup instantiates Azure resources dynamically and links them logically:

```mermaid
graph TD
    subgraph User Workspace
        Config[environments/dev/terraform.tfvars]
    end

    subgraph Terraform Orchestration [Root Environment: environments/dev]
        Main[main.tf]
        Vars[variables.tf]
    end

    subgraph Local Reusable Modules [modules/]
        RG_Mod[resource_group]
        ACR_Mod[acr]
        AKS_Mod[aks]
    end

    subgraph Azure Cloud [Subscription]
        subgraph RG [Resource Group: rg-micro-prod]
            AKS_Clus[AKS Cluster: aks-micro-dev]
            ACR_Reg[ACR: acrmicrodev0403]
        end
    end

    %% Configuration flow
    Config -->|Supplies Vars| Vars
    Vars -->|Feeds| Main

    %% Module calls
    Main -->|Invokes| RG_Mod
    Main -->|Invokes| ACR_Mod
    Main -->|Invokes| AKS_Mod

    %% Resource creation
    RG_Mod -->|Provisions| RG
    ACR_Mod -->|Provisions| ACR_Reg
    AKS_Mod -->|Provisions| AKS_Clus

    %% Dependencies
    AKS_Clus -.->|Pulls images from| ACR_Reg
    ACR_Reg -.->|Stores in same| RG
```

---

## 📂 Repository Structure

The codebase is organized cleanly into reusable infrastructure **modules** and environment-specific deployment configurations (**environments**):

```text
.
├── README.md                           # This README documentation
└── microservice-infra
    ├── environments
    │   └── dev                         # Dev environment workspace definition
    │       ├── .terraform.lock.hcl     # Provider lock file
    │       ├── main.tf                 # Main orchestration block (module instantiation)
    │       ├── outputs.tf              # Dev environment outputs definitions
    │       ├── providers.tf            # AzureRM provider configuration
    │       ├── terraform.tfvars        # Environment-specific configuration values
    │       └── variables.tf            # Variable schemas and validation rules
    └── modules
        ├── acr                         # Reusable Azure Container Registry module
        │   ├── main.tf
        │   ├── outputs.tf
        │   └── variables.tf
        ├── aks                         # Reusable Azure Kubernetes Service module
        │   ├── main.tf
        │   ├── outputs.tf
        │   └── variables.tf
        └── resource_group              # Reusable Resource Group lifecycle module
            ├── main.tf
            ├── outputs.tf
            └── variables.tf
```

---

## ⚙️ Module Design & Capabilities

To maintain clean and dry (Don't Repeat Yourself) configurations, all resources are built on top of generic modules that support maps (`for_each` declarations). This allows provisioning *n* number of clusters or registries using a single module block.

### 1. 🗄️ Resource Group Module (`resource_group`)
*   **Path:** [`modules/resource_group`](file:///d:/k8s_infra/AKS_Cluster_infra/microservice-infra/modules/resource_group)
*   **Purpose:** Standardizes the deployment of Azure Resource Groups with consistent tagging schema.
*   **Outputs:** Returns maps of Resource Group Names and Resource Group IDs.

### 2. 🐳 Azure Container Registry Module (`acr`)
*   **Path:** [`modules/acr`](file:///d:/k8s_infra/AKS_Cluster_infra/microservice-infra/modules/acr)
*   **Purpose:** Provisions private container registries (ACR) to securely store Docker/OCI images.
*   **Security & Network:**
    *   Supports dynamic network rule-set mapping (restricting registry access to specific IP ranges or CIDR blocks).
    *   Supports standard SKU configuration (Basic, Standard, Premium) and Admin User activation toggle.

### 3. ☸️ Azure Kubernetes Service Module (`aks`)
*   **Path:** [`modules/aks`](file:///d:/k8s_infra/AKS_Cluster_infra/microservice-infra/modules/aks)
*   **Purpose:** Deploys highly scalable, fully managed Kubernetes clusters in Azure.
*   **Senior Architecture Features:**
    *   **Managed Identities:** Uses `SystemAssigned` identity model by default (no static service principal secrets to rotate).
    *   **Networking:** Configurable network plugins (defaults to `kubenet`, ready for `azure` CNI configuration).
    *   **Node Pools:** Fully customizable system default node pools backed by Azure Virtual Machine Scale Sets (VMSS) with specified SKU sizes (e.g., `Standard_D2ps_v6`) and node counts.
    *   **Ingress Controller Integration:** Supports out-of-the-box integration with Azure Application Gateway Ingress Controller (`ingress_application_gateway`) for advanced layer-7 load balancing.

---

## 🚀 Deployment Playbook

Follow these instructions to safely plan and deploy the infrastructure to your target Azure environment.

### 📋 Prerequisites

Before executing Terraform, verify that your workstation is set up with:
1.  [Terraform CLI](https://developer.hashicorp.com/terraform/downloads) (`>= 1.3.0`)
2.  [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (`>= 2.40.0`)
3.  An active Azure Subscription with Owner/Contributor permissions.

### 🔒 Step 1: Azure Authentication

Sign in to your Azure Tenant and ensure your CLI context is targeting the correct subscription:

```bash
# Log in to Azure
az login

# List subscriptions to identify your Target Subscription ID
az account list --output table

# Set active subscription
az account set --subscription "<your-subscription-id>"
```

### 🛠️ Step 2: Initialize Terraform

Navigate to the target environment directory (e.g., `dev`) and initialize the working directory to download providers and modules:

```bash
cd microservice-infra/environments/dev
terraform init
```

### 🔍 Step 3: Execution Planning

Generate an execution plan to verify what resources will be created, modified, or destroyed. This is a critical safety step to avoid accidental modifications to running clusters:

```bash
terraform plan -out=tfplan.binary
```

Inspect the output plan details. Look for:
*   Correct Resource Group regions (e.g., `Central India`).
*   Correct AKS node counts and instance sizes.
*   Validation of registry settings.

### 🚀 Step 4: Apply Configuration

Apply the generated plan to begin provisioning resources. This step can take anywhere from **5 to 15 minutes**, primarily due to AKS cluster startup sequences:

```bash
terraform apply tfplan.binary
```

---

## ⚡ Post-Deployment: Connecting to AKS

Once the apply phase completes successfully, Terraform outputs several variables including the cluster IDs and container registry login servers.

### 1. Extract Kubeconfig & Connect

To authenticate `kubectl` to your newly created AKS cluster, retrieve the access credentials:

```bash
# Retrieve resource group name and AKS cluster name from variables/outputs
az aks get-credentials --resource-group rg-micro-prod --name aks-micro-dev
```

Test connection to the cluster:

```bash
kubectl get nodes
```

### 2. Authenticate ACR with AKS (Image Pull Rights)

Since the AKS cluster needs to pull container images from your private ACR, you must attach the ACR to the AKS cluster. Run the following command:

```bash
az aks update --name aks-micro-dev --resource-group rg-micro-prod --attach-acr acrmicrodev0403
```

---

## 🛡️ Design Decisions & Production Hardening

Here are key architectural decisions implemented in this repository to align with senior-level infrastructure standards:

*   **Dynamic Variable Binding:** Instead of hardcoding relationships (e.g. passing resource group names directly), the environment layer (`main.tf`) parses complex configuration structures and dynamically injects module names:
    ```hcl
    resource_group_name = module.resource_groups.resource_group_names[v.rg_key]
    ```
    This acts as a logical dependency barrier, forcing Terraform to build Resource Groups *before* spinning up ACRs or AKS clusters.
*   **Security & Secrets Management:** Kubeconfig files are marked as `sensitive = true` in outputs, preventing them from leaking into standard console logs or CI/CD runner build outputs.
*   **Scale Ready:** Default node pools use Azure VMSS (Virtual Machine Scale Sets). This enables you to easily configure auto-scaling or introduce user-defined node pools for workload segregation without rebuilding the system.