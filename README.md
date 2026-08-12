# Windows Server Active Directory Domain Controller on Azure with Terraform

[![Terraform Validate](https://github.com/devinlaws50-wq/terraform-azure-domain-controller/actions/workflows/terraform-validate.yml/badge.svg)](https://github.com/devinlaws50-wq/terraform-azure-domain-controller/actions/workflows/terraform-validate.yml)

![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=for-the-badge\&logo=microsoftazure\&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?style=for-the-badge\&logo=terraform)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D6?style=for-the-badge\&logo=windows)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-003366?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-Integrated-2563EB?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=for-the-badge)

## Project Overview

This project deploys a Windows Server 2022 virtual machine in Microsoft Azure and automatically configures it as an Active Directory Domain Services domain controller using Terraform and an Azure VM Custom Script Extension.

The environment combines Infrastructure as Code with Windows identity infrastructure by automating:

* Azure networking
* Windows Server deployment
* Active Directory Domain Services installation
* New forest and domain creation
* DNS integration
* Domain-controller promotion
* Credential-aware post-deployment configuration
* Infrastructure validation with PowerShell
* Automated Terraform validation through GitHub Actions

The resulting environment provides a reusable lab foundation for Windows Server administration, Active Directory, Group Policy, DNS, identity management, and future domain-joined workloads.

---

## Business and Identity Problem

Active Directory remains a core identity platform in many enterprise environments.

Deploying domain controllers manually can introduce inconsistent configuration and repeatable administrative effort. Infrastructure as Code provides a way to standardize the underlying infrastructure while automation can perform the initial server-role configuration.

This project demonstrates how cloud infrastructure and identity services can be deployed together in a repeatable workflow.

The project addresses several common infrastructure requirements:

* Standardized Windows Server deployment
* Centralized identity services
* Integrated DNS
* Repeatable network configuration
* Automated domain creation
* Post-deployment configuration
* Operational validation
* Controlled credential handling

---

## Architecture

The environment consists of a Windows Server 2022 virtual machine deployed inside an Azure virtual network.

```text
Administrator Workstation
          │
          │ RDP TCP/3389
          ▼
    Azure Public IP
          │
          ▼
Network Security Group
          │
          ▼
         NIC
          │
          ▼
┌──────────────────────────────┐
│ Azure Virtual Network        │
│ 10.0.0.0/16                  │
│                              │
│  ┌────────────────────────┐  │
│  │ Subnet                 │  │
│  │ 10.0.1.0/24            │  │
│  │                        │  │
│  │ Windows Server 2022    │  │
│  │ Domain Controller      │  │
│  │                        │  │
│  │ AD DS                  │  │
│  │ DNS                    │  │
│  │ corp.devinlaws.com     │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

---

## Environment Summary

| Component                  | Configuration                    |
| -------------------------- | -------------------------------- |
| Cloud Platform             | Microsoft Azure                  |
| Infrastructure as Code     | Terraform                        |
| Operating System           | Windows Server 2022 Datacenter   |
| VM Size                    | `Standard_D2s_v3`                |
| VNet                       | `10.0.0.0/16`                    |
| Subnet                     | `10.0.1.0/24`                    |
| Administrative Protocol    | RDP / TCP 3389                   |
| Active Directory Domain    | `corp.devinlaws.com`             |
| NetBIOS Domain             | `CORP`                           |
| Directory Service          | Active Directory Domain Services |
| DNS                        | Active Directory-integrated DNS  |
| Post-Deployment Automation | Azure VM Custom Script Extension |

---

## Technologies Used

| Technology                       | Purpose                                          |
| -------------------------------- | ------------------------------------------------ |
| Microsoft Azure                  | Cloud infrastructure platform                    |
| Terraform                        | Infrastructure provisioning                      |
| AzureRM Provider                 | Terraform integration with Azure                 |
| Windows Server 2022              | Domain-controller operating system               |
| Active Directory Domain Services | Centralized identity and directory services      |
| DNS                              | AD-integrated name resolution                    |
| PowerShell                       | Windows role and domain configuration            |
| Azure VM Custom Script Extension | Automated post-deployment configuration          |
| Azure CLI                        | Azure authentication and subscription management |
| RDP                              | Windows Server administrative access             |
| Git                              | Source control                                   |
| GitHub Actions                   | Automated Terraform validation                   |

---

## Infrastructure Deployed

Terraform provisions:

* Azure Resource Group
* Virtual Network
* Subnet
* Network Security Group
* Public IP Address
* Network Interface
* Windows Server 2022 Virtual Machine
* Azure VM Custom Script Extension

The VM extension then performs the Active Directory configuration required to turn the server into a domain controller.

---

## Security Controls

### Sensitive Terraform Variables

The administrator and Directory Services Restore Mode credentials are defined as sensitive Terraform variables.

```hcl
variable "admin_password" {
  description = "Local admin password for the VM."
  type        = string
  sensitive   = true
}

variable "dsrm_password" {
  description = "Directory Services Restore Mode password for AD DS."
  type        = string
  sensitive   = true
}
```

Marking them `sensitive` prevents Terraform from displaying them unnecessarily in normal CLI output.

It is important to understand that `sensitive = true` does **not** prevent sensitive values from being stored in Terraform state.

### Sanitized Example Variables

The public repository contains only placeholder values in:

```text
terraform.tfvars.example
```

Real credentials belong in a local:

```text
terraform.tfvars
```

file that is excluded from source control.

### Protected VM Extension Settings

The domain-promotion command is stored under:

```hcl
protected_settings
```

rather than ordinary VM extension `settings`.

This reduces unnecessary exposure of the DSRM password through Azure extension configuration.

### AutoLogon Removed

Automatic administrator logon was removed from the Windows VM configuration.

This avoids embedding the administrative password in unattended AutoLogon configuration and represents a more appropriate security posture for an identity-focused project.

### Repository Hygiene

The repository excludes:

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.pem
*.key
.env
```

while preserving:

```text
terraform.tfvars.example
.terraform.lock.hcl
```

### CI Validation

GitHub Actions automatically runs:

```text
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

on pushes to `main` and pull requests.

The validation workflow does not deploy infrastructure and does not require Azure credentials.

---

## Deployment

### Prerequisites

Before deployment:

* Install Terraform
* Install Azure CLI
* Authenticate to Azure
* Select the appropriate Azure subscription
* Create a local `terraform.tfvars` file
* Ensure passwords meet Azure complexity requirements

Authenticate:

```bash
az login
```

Select the subscription:

```bash
az account set --subscription "<subscription-name-or-id>"
```

---

## Terraform Variables

Start with:

```text
terraform/terraform.tfvars.example
```

Example:

```hcl
yourname       = "your-name-or-alias"
location       = "eastus"
admin_password = "REPLACE_WITH_SECURE_ADMIN_PASSWORD"
dsrm_password  = "REPLACE_WITH_SECURE_DSRM_PASSWORD"
domain_name    = "corp.yourdomain.com"
domain_netbios = "CORP"
```

Copy the example into a local file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Then replace the placeholders locally.

Do not commit the resulting `terraform.tfvars` file.

---

## Terraform Workflow

From the `terraform/` directory:

```bash
terraform init
```

Validate formatting and configuration:

```bash
terraform fmt
terraform validate
```

Review the execution plan:

```bash
terraform plan
```

Deploy:

```bash
terraform apply
```

Terraform provisions the Azure infrastructure and attaches the VM extension responsible for Active Directory configuration.

---

## Implementation

### 1. Terraform Initialization

Terraform initialized the AzureRM provider and prepared the working directory.

![Terraform initialization](screenshots/01-terraform-init.png)

### 2. Deployment Plan

The execution plan was reviewed before resources were created.

![Terraform plan](screenshots/02-terraform-plan.png)

### 3. Infrastructure Deployment

Terraform began provisioning the Azure network and Windows Server resources.

![Terraform apply running](screenshots/03-terraform-apply-running.png)

### 4. Successful Terraform Apply

The infrastructure deployment completed successfully.

![Terraform apply complete](screenshots/04-terraform-apply-complete.png)

### 5. Terraform Outputs

Terraform outputs were used to retrieve deployment information required for validation and administration.

![Terraform outputs](screenshots/05-terraform-outputs.png)

### 6. Project Organization

The project separates Terraform configuration, documentation, and deployment evidence.

![Project structure](screenshots/06-project-structure.png)

### 7. Infrastructure Configuration

The Terraform configuration defines the Azure network, VM, and post-deployment automation.

![Terraform main configuration](screenshots/07-main-tf-config.png)

### 8. Local Variable Configuration

Environment-specific values were supplied through the Terraform variable workflow.

![Terraform variable configuration](screenshots/08-tfvars-config.png)

---

## Active Directory Deployment

The Azure VM Custom Script Extension performs the Windows Server configuration required for domain-controller promotion.

The automation:

1. Installs Active Directory Domain Services
2. Loads the AD DS deployment module
3. Creates a new Active Directory forest
4. Creates the configured domain
5. Enables DNS
6. Configures the Directory Services Restore Mode password
7. Promotes the Windows Server VM to a domain controller
8. Reboots the server to complete promotion

The deployed domain is:

```text
corp.devinlaws.com
```

with NetBIOS name:

```text
CORP
```

---

## Remote Administration

After Terraform deployment and domain-controller promotion, the Windows Server VM requires time to reboot and initialize directory services.

![RDP ready](screenshots/09-rdp-ready.png)

Administrative access is performed through RDP.

![RDP login](screenshots/10-rdp-login.png)

After successful authentication:

![Successful RDP session](screenshots/11-rdp-success.png)

After promotion, domain credentials can be used:

```text
CORP\adadmin
```

or:

```text
adadmin@corp.devinlaws.com
```

---

## Validation

PowerShell was used to verify that the server was functioning correctly after promotion.

![PowerShell validation](screenshots/12-powershell-open.png)

### Server Hostname

The system hostname was validated after deployment.

![Server hostname](screenshots/13-server-hostname.png)

### AD DS Service

The NTDS service was checked:

```powershell
Get-Service NTDS | Select-Object Name, Status
```

Expected state:

```text
Running
```

![NTDS running](screenshots/14-ntds-running.png)

### Domain Controller Validation

Active Directory tools were used to confirm the server was operating as a domain controller.

```powershell
Get-ADDomainController -Filter *
```

![Domain controller validation](screenshots/15-domain-controller.png)

### Domain Validation

The Active Directory domain was queried:

```powershell
Get-ADDomain
```

![Domain verification](screenshots/16-domain-verification.png)

### DNS Validation

DNS resolution was tested against the Active Directory domain:

```powershell
Resolve-DnsName corp.devinlaws.com
```

![DNS resolution](screenshots/17-dns-resolution.png)

These checks confirmed that:

* Windows Server deployed successfully
* AD DS was installed
* NTDS was running
* The Active Directory forest was created
* The VM was functioning as a domain controller
* DNS was resolving the AD domain correctly

---

## Challenges and Troubleshooting

### Domain Controller Reboot

Domain-controller promotion triggers a reboot.

Attempting to connect through RDP before Windows and Active Directory services have fully initialized can cause:

* Failed authentication
* Black screens
* RDP connection failures

The solution was to allow the server sufficient time to reboot and complete AD DS initialization before validation.

### Local vs. Domain Authentication

After domain promotion, the authentication context changes.

Domain credentials such as:

```text
CORP\adadmin
```

should be used instead of relying on:

```text
.\adadmin
```

for normal domain administration.

### Credential Exposure

The original project design exposed credentials more broadly than necessary through unattended configuration and standard VM-extension settings.

The configuration was hardened by:

* Removing AutoLogon
* Marking credential variables sensitive
* Sanitizing the public `terraform.tfvars.example`
* Moving the domain-promotion command to `protected_settings`
* Excluding state and local variable files from Git

### Terraform State

Even with sensitive variables and protected extension settings, Terraform state can contain sensitive infrastructure data.

For that reason, state files are explicitly excluded from the repository.

---

## Security Considerations

This project is intentionally a lab environment and would require additional hardening before production use.

Current security improvements include:

* Sanitized public variable examples
* Sensitive Terraform password variables
* AutoLogon removed
* Protected VM extension configuration
* Terraform state excluded from Git
* Local `.tfvars` files excluded from Git
* GitHub Actions validation without Azure credentials
* Infrastructure definitions stored in version control

For production, additional improvements should include:

* Azure Bastion instead of direct public RDP
* No directly exposed public IP on the domain controller
* RDP restricted through private networking
* Azure Key Vault for secret management
* Remote encrypted Terraform state
* Terraform state locking
* Multiple domain controllers for resiliency
* Active Directory Sites and Services configuration
* Backup and recovery planning
* Microsoft Defender for Servers
* Just-in-Time VM access
* Network segmentation
* Azure Firewall
* Centralized monitoring and alerting

---

## Cost Considerations

The environment uses billable Azure resources including:

* Windows Server virtual machine compute
* Managed disk
* Public IP
* Networking resources

For lab environments:

* Shut down or destroy the VM when it is not being used
* Review Azure Cost Management regularly
* Avoid leaving test domain controllers running unnecessarily
* Verify all resources are removed after Terraform cleanup

---

## Cleanup

To remove the Terraform-managed environment:

```bash
cd terraform
terraform destroy
```

Review the destruction plan before confirming.

This removes the Terraform-managed Azure resources associated with the lab.

Because Terraform state is intentionally excluded from GitHub, destruction must be performed from the environment containing the corresponding state.

---

## Key Outcomes

This project demonstrated the ability to:

* Deploy Windows Server infrastructure in Azure using Terraform
* Automate Active Directory Domain Services installation
* Promote Windows Server to a domain controller
* Create an Active Directory forest and domain
* Configure integrated DNS
* Automate post-deployment configuration with PowerShell
* Use Azure VM Custom Script Extensions
* Validate AD DS services with PowerShell
* Troubleshoot RDP and domain-authentication behavior
* Harden Terraform credential handling
* Remove insecure AutoLogon configuration
* Protect extension configuration
* Maintain secure repository hygiene
* Validate Terraform automatically with GitHub Actions

---

## Skills Demonstrated

```text
Microsoft Azure
Terraform
Infrastructure as Code
Windows Server 2022
Active Directory Domain Services
AD DS
Domain Controllers
Windows DNS
PowerShell
Azure VM Extensions
Azure Networking
Virtual Networks
Subnets
Network Security Groups
RDP
Identity Infrastructure
Windows Administration
Cloud Infrastructure
Security Hardening
Git
GitHub
GitHub Actions
CI/CD
Technical Troubleshooting
```

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── terraform-validate.yml
├── screenshots/
│   ├── 01-terraform-init.png
│   ├── 02-terraform-plan.png
│   ├── 03-terraform-apply-running.png
│   ├── 04-terraform-apply-complete.png
│   ├── 05-terraform-outputs.png
│   ├── 06-project-structure.png
│   ├── 07-main-tf-config.png
│   ├── 08-tfvars-config.png
│   ├── 09-rdp-ready.png
│   ├── 10-rdp-login.png
│   ├── 11-rdp-success.png
│   ├── 12-powershell-open.png
│   ├── 13-server-hostname.png
│   ├── 14-ntds-running.png
│   ├── 15-domain-controller.png
│   ├── 16-domain-verification.png
│   └── 17-dns-resolution.png
├── terraform/
│   ├── .terraform.lock.hcl
│   ├── main.tf
│   ├── outputs.tf
│   ├── terraform.tfvars.example
│   └── variables.tf
├── .gitignore
└── README.md
```

---

## Future Improvements

Future iterations could extend the project with:

* Azure Bastion
* Private-only domain controller networking
* Azure Key Vault
* Remote Terraform state
* Secondary domain controller deployment
* AD replication validation
* Organizational Unit automation
* User and group provisioning
* Group Policy automation
* Domain-joined client deployment
* Windows event forwarding
* Microsoft Sentinel integration
* Defender for Identity
* Infrastructure security scanning in CI

---

## Author

**Devin Laws**
Systems Administrator | Cloud Infrastructure & Security

[LinkedIn](https://linkedin.com/in/dlaws2030) | [GitHub](https://github.com/devinlaws50-wq)
