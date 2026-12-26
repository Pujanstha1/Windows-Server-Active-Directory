# Windows Server & Active Directory – On-Premises Infrastructure Labs

A hands-on collection of practical IT infrastructure labs focused on building, configuring, managing and troubleshooting a Windows Server-based enterprise environment.

## Project Overview

This repository documents my practical journey into on-premises IT infrastructure administration, using VMware virtualization, Windows Server and Windows client operating systems.

The objective is to simulate a small enterprise IT environment and develop practical skills relevant to IT Support, Service Desk, Systems Administration and Infrastructure Engineering roles.

Rather than focusing solely on theory, each lab documents the implementation process, configuration decisions, validation steps, troubleshooting scenarios and outcomes, supported by screenshots and technical documentation.

## Lab Environment

| Component | Technology |
|---|---|
| Hypervisor | VMware |
| Host Machine | Apple MacBook Pro (Apple Silicon) |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Virtual Networking | NAT |
| Administration | Windows Server Manager, PowerShell |
| Documentation | Markdown, GitHub |

*Note: The virtual machine architecture and supported VMware features depend on the host platform.*

## Lab Roadmap

The repository is organised into progressive labs, moving from virtualization fundamentals to enterprise Windows infrastructure administration.

| Lab | Topic | Key Learning Objectives |
|---|---|---|
| 01 | Virtualization & VM Setup | VMware configuration, virtual networking, Windows Server and Windows client installation |
| 02 | Active Directory Installation | AD DS installation, domain controller promotion and domain configuration |
| 03 | DNS Configuration | DNS zones, records, name resolution and troubleshooting |
| 04 | Domain Joining | Joining Windows 11 clients to an Active Directory domain |
| 05 | Users, Groups & OUs | User provisioning, security groups and Organizational Units |
| 06 | Group Policy Management | GPO creation, configuration, application and troubleshooting |
| 07 | DHCP Configuration | DHCP scopes, reservations, exclusions and IP allocation |
| 08 | File Server & Permissions | Shared folders, NTFS permissions and access management |
| 09 | Infrastructure Troubleshooting | DNS, connectivity, authentication and domain-related troubleshooting |

*Additional labs will be added as the environment evolves.*

## Repository Structure

```text
windows-server-active-directory-labs/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── ip-addressing.md
│   └── lab-environment.md
│
├── labs/
│   ├── 01-virtualization-and-vm-setup/
│   ├── 02-active-directory-domain-services/
│   ├── 03-configure-dns/
│   ├── 04-domain-join/
│   ├── 05-users-groups-and-ou/
│   ├── 06-group-policy/
│   ├── 07-dhcp/
│   ├── 08-file-server-and-permissions/
│   └── 09-troubleshooting/
│
└── scripts/
    └── powershell/
```

Each lab contains its own README documenting:

- Objectives and requirements
- Lab architecture and configuration
- Step-by-step implementation
- Screenshots and evidence
- Testing and validation
- Issues encountered and troubleshooting
- Final outcomes and skills demonstrated

## Skills Developed

### Virtualization & Infrastructure
- VMware virtual machine deployment and configuration
- Virtual networking and NAT
- Windows Server installation and administration
- Windows client deployment

### Identity & Access Management
- Active Directory Domain Services (AD DS)
- Domain controller administration
- User and group management
- Organizational Units (OUs)
- Group Policy Objects (GPOs)
- Authentication and access control

### Networking & Services
- TCP/IP configuration
- DNS administration and name resolution
- DHCP scope management
- Client-server connectivity
- Network troubleshooting

### IT Support & Troubleshooting
- Windows operating system administration
- User account and permission management
- Domain join and authentication issues
- Event Viewer and PowerShell
- Root cause analysis and technical documentation

## Learning Approach

Each lab follows a practical implementation and validation approach:

1. **Understand:** Identify the business scenario and technical requirements.
2. **Design:** Plan the architecture, networking and configurations.
3. **Implement:** Configure the infrastructure and services.
4. **Validate:** Test functionality and confirm expected results.
5. **Troubleshoot:** Investigate issues and document resolutions.
6. **Document:** Capture screenshots, configurations and lessons learned.

## Project Goals

- Develop practical Windows Server administration experience.
- Understand how on-premises enterprise IT environments operate.
- Build confidence in Active Directory and identity management.
- Strengthen networking and Windows troubleshooting capabilities.
- Develop PowerShell administration skills.
- Create a documented technical portfolio demonstrating practical IT capabilities.

## Portfolio Context

This project is part of my broader IT infrastructure learning portfolio, alongside:

- **Azure:** Cloud infrastructure, networking, governance and security.
- **Microsoft 365:** Entra ID, Exchange Online, identity administration and enterprise IT management.
- **On-Premises Infrastructure:** Windows Server, Active Directory, DNS, DHCP and Group Policy.

Together, these projects explore the technologies used to manage modern hybrid enterprise IT environments.

## Disclaimer

This repository is intended for educational and demonstration purposes. All virtual machines, configurations and test accounts are created within a controlled lab environment.

No production credentials, sensitive information or confidential organisational data are included.

---

**Author:** Pujan Shrestha  
**Focus Areas:** IT Support | Windows Server | Active Directory | Microsoft 365 | Azure | Cloud Infrastructure