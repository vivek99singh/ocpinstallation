# OpenShift Single Node (SNO) Installation on Azure

This repository contains Terraform configurations and scripts for deploying OpenShift Single Node (SNO) on Microsoft Azure following the Red Hat UPI (User Provisioned Infrastructure) approach.

## Two-Phase Deployment Approach

### Phase 1: Infrastructure Deployment
- Creates Azure infrastructure (Resource Group, VNet, Storage, NSG)
- No VMs created in this phase
- Clean separation of infrastructure from OpenShift installation

### Phase 2: OpenShift Installation
- Uses official OpenShift installer
- Generates proper manifests and ignition files
- Follows Red Hat UPI documentation

## Prerequisites

1. **Azure CLI** - Logged in with appropriate permissions
2. **Terraform** - Version >= 1.0
3. **Azure Service Principal** - With Contributor role
4. **Red Hat Pull Secret** - Downloaded from Red Hat Console
5. **SSH Key Pair** - For VM access

## Quick Start

### 1. Setup Credentials
```bash
# Copy and fill in your Azure Service Principal details
cp terraform-sno/azure-credentials.env.example terraform-sno/azure-credentials.env

# Copy and customize Terraform variables
cp terraform-sno/terraform.tfvars.example terraform-sno/terraform.tfvars

# Add your Red Hat pull secret
# Download from https://console.redhat.com/openshift/install/pull-secret
# Save as terraform-sno/pull-secret.txt
```

### 2. Phase 1: Deploy Infrastructure
```bash
cd terraform-sno
terraform init
terraform apply -auto-approve
```

### 3. Phase 2: Install OpenShift
```bash
./phase2-openshift-install.ps1
```

## File Structure

```
terraform-sno/
├── main.tf                          # Main Terraform configuration
├── phase1-infrastructure.tf         # Phase 1 infrastructure resources
├── variables.tf                     # Variable definitions
├── outputs.tf                       # Output definitions
├── terraform.tfvars.example         # Example Terraform variables
├── azure-credentials.env.example    # Example Azure credentials
├── install-config.yaml.template     # OpenShift install config template
├── phase2-openshift-install.ps1     # Phase 2 installation script
├── deploy-sno.ps1                   # Legacy deployment script
└── bastion-init.sh                  # Bastion host initialization
```

## Security Notes

- Never commit sensitive files (credentials, pull secrets, terraform state)
- All sensitive files are excluded via `.gitignore`
- Use Azure Key Vault for production deployments

## Support

This configuration follows Red Hat's official UPI documentation for Azure:
https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/installing/installing-on-azure