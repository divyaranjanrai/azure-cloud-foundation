# Azure Cloud Foundation (Enterprise Landing Zone)

[![Terraform](https://img.shields.io/badge/Terraform-1.9%2B-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-Landing_Zone-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

Enterprise Azure Landing Zone implementation using modular Terraform, including Management Groups, Subscriptions, RBAC, Azure Policy, Hub-Spoke Networking, Azure Firewall, Private DNS, Key Vault, and isolated `dev`, `uat`, and `prod` environments.

## Architecture Diagram

```mermaid
graph TD
    MG["Root Management Group"] -->|Azure Policy & RBAC| PLAT["Platform MG"]
    MG --> WL["Workload MG"]
    PLAT --> HUB["Hub VNet (Azure Firewall + Private DNS)"]
    PLAT --> SEC["Security (Key Vault + Log Analytics)"]
    WL --> DEV["DEV Environment"]
    WL --> UAT["UAT Environment"]
    WL --> PROD["PROD Environment"]
    HUB <-->|VNet Peering| DEV
    HUB <-->|VNet Peering| UAT
    HUB <-->|VNet Peering| PROD
```

## Repository Structure

```text
azure-cloud-foundation/
├── environments/
│   ├── dev/
│   ├── uat/
│   └── prod/
│       ├── main.tf
│       └── terraform.tfvars.example
├── modules/
│   ├── management_groups/
│   ├── hub_spoke_network/
│   └── security_keyvault/
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

```bash
cd environments/prod
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```
