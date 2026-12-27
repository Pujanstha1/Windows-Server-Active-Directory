# Windows Server 2022 Active Directory Home Lab

## Build an on-premises Active Directory domain with DNS and a Windows 11 client

A hands-on home lab demonstrating how a small organisation can centrally manage Windows identities, computers, authentication and Group Policy using **Active Directory Domain Services (AD DS)**.

| Item | Lab configuration |
|---|---|
| Hypervisor | VMware Workstation Pro (Type 2) |
| Host operating system | Windows |
| Server | Windows Server 2022 |
| Client | Windows 11 Pro |
| Domain controller | `DC01` |
| Client computer | `WIN11-PC001` |
| AD DNS domain | `ad.southerncross.test` |
| NetBIOS domain | `SOUTHERNCROSS` |
| Domain user | `pshrestha` |
| Domain controller IPv4 | `192.168.1.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| DNS server for domain devices | `192.168.1.100` |

> **Network note:** The IP settings above reflect the lab configuration at the time of executing the lab. Confirm that `192.168.1.1` is the actual gateway on the VMware network being used. Both VMs must be able to communicate on the same virtual network (or through valid routing). With VMware NAT, check the actual VMnet8 subnet and gateway in Virtual Network Editor rather than assuming they match your physical LAN.

---

## Contents

- [1. Project overview](#1-project-overview)
- [2. Lab architecture](#2-lab-architecture)
- [3. Active Directory fundamentals](#3-active-directory-fundamentals)
- [4. VMware networking and hypervisors](#4-vmware-networking-and-hypervisors)
- [5. Prepare the virtual machines](#5-prepare-the-virtual-machines)
- [6. Configure Windows Server](#6-configure-windows-server)
- [7. Install AD DS and DNS](#7-install-ad-ds-and-dns)
- [8. Promote DC01 to a domain controller](#8-promote-dc01-to-a-domain-controller)
- [9. Explore Active Directory management tools](#9-explore-active-directory-management-tools)
- [10. Create an OU, user and security group](#10-create-an-ou-user-and-security-group)
- [11. Configure and join the Windows 11 client](#11-configure-and-join-the-windows-11-client)
- [12. Verify the domain environment](#12-verify-the-domain-environment)
- [13. Common IT support scenarios](#13-common-it-support-scenarios)
- [14. Troubleshooting](#14-troubleshooting)
- [15. Useful commands](#15-useful-commands)
- [16. Lab completion checklist](#16-lab-completion-checklist)
- [17. Lab versus production](#17-lab-versus-production)
- [References](#references)

---

## 1. Project overview

This project builds a small on-premises Windows domain for a fictional organisation, **Southern Cross**. The environment contains two virtual machines:

1. **DC01 – Windows Server 2022:** provides Active Directory Domain Services and DNS.
2. **WIN11-PC001 – Windows 11 Pro:** acts as a domain-joined employee workstation.

The purpose is to practise common tasks performed by IT support and junior systems administrators, including:

- Preparing and configuring Windows virtual machines.
- Configuring IPv4 and DNS.
- Installing AD DS and DNS.
- Creating a domain and promoting a domain controller.
- Creating organisational units, users and groups.
- Joining a Windows workstation to the domain.
- Checking domain authentication and Group Policy.
- Troubleshooting common DNS, network and sign-in problems.
- Handling basic account support requests.

### Learning objectives

By completing the lab, you should be able to explain and demonstrate the basic components of an on-premises Active Directory environment and perform routine administration using the Windows graphical tools.

---

## 2. Lab architecture

### Virtualisation hierarchy

VMware Workstation Pro is installed on the physical Windows computer. It runs the two guest operating systems as virtual machines.


<img src="screenshots/virtualisation-hierarchy.png" alt="Virtualisation hierarchy" width="700">

### Active Directory lab topology

The Windows Server VM provides AD DS and DNS. The Windows 11 VM uses the domain controller for DNS and joins the `ad.southerncross.test` domain.

<img src="screenshots/Home Network VMware Lab Topology.png" alt="Active Directory lab topology" width="700">

### Virtual machines

| VM | Operating system | Purpose |
|---|---|---|
| `DC01` | Windows Server 2022 Standard (Desktop Experience) | Domain controller and DNS server |
| `WIN11-PC001` | Windows 11 Pro | Domain-joined client workstation |

### Addressing and naming

| Setting | Value |
|---|---|
| Domain controller | `DC01` |
| Client computer | `WIN11-PC001` |
| AD DNS domain (FQDN) | `ad.southerncross.test` |
| NetBIOS domain | `SOUTHERNCROSS` |
| Domain controller IP | `192.168.1.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| Preferred DNS on DC | `192.168.1.100` |
| Preferred DNS on client | `192.168.1.100` |
| Domain username | `pshrestha` |
| Domain sign-in | `SOUTHERNCROSS\pshrestha` |
| UPN sign-in | `pshrestha@ad.southerncross.test` |

The Windows 11 client can obtain its IP address through DHCP, provided it is on the correct VMware network. Its preferred DNS server must point to `DC01`.

---

## 3. Active Directory fundamentals

### What is Active Directory?

**Active Directory (AD)** is Microsoft's directory service for traditional Windows domain environments. It stores information about network objects such as users, computers, groups and other resources. It allows an organisation to centrally manage identities, access and configuration.

For example, instead of creating a separate local account on every employee workstation, an administrator can create a domain account and use it to sign in to permitted domain-joined computers.

### What is Active Directory Domain Services?

**Active Directory Domain Services (AD DS)** is the Windows Server role that provides the directory service for an on-premises Windows domain. It stores directory information and supports domain authentication and directory lookups.

### What is a domain controller?

A **domain controller (DC)** is a Windows Server running AD DS. It stores a copy of the Active Directory database and provides domain services, including:

- Authenticating domain users and computers.
- Providing directory information to clients and administrators.
- Supporting Group Policy processing.
- Working with DNS so domain devices can locate domain services.

In this lab, `DC01` becomes the domain controller.

### Key terms

| Term | Plain-English explanation |
|---|---|
| Domain | A group of users and computers managed through a shared directory. |
| Forest | The top-level AD DS structure. It can contain one or more domains that share a schema and configuration. |
| Authentication | Verifying an identity, such as checking a user's credentials. |
| Authorisation | Determining what an authenticated identity is allowed to access. |
| Kerberos | The primary domain authentication protocol in modern AD environments. |
| LDAP | A protocol used to query and modify directory information. |
| DNS | Resolves names and helps clients locate domain controllers through DNS records. |
| Global Catalog | Provides a searchable, partial representation of objects across the forest. |
| Organisational Unit (OU) | A directory container used to organise objects, delegate administration and apply Group Policy. |
| Security group | A collection of accounts that can be assigned permissions together. |
| Group Policy | Centralised configuration settings delivered through Group Policy Objects (GPOs). |
| SYSVOL | A shared folder on domain controllers that stores Group Policy files and logon scripts. |
| DSRM | Directory Services Restore Mode, used for certain AD recovery and maintenance tasks. |

### Authentication, authorisation and auditing

| Concept | Meaning | Example |
|---|---|---|
| Authentication | Verifying an identity | Checking domain credentials at sign-in |
| Authorisation | Determining permitted access | Allowing a finance group to access a finance share |
| Auditing | Recording and reviewing activity | Checking security logs for sign-in events |

AD DS participates in authentication and supplies identity information. The resource being accessed, such as a file server, also enforces its own permissions.

### AD DS compared with Microsoft Entra ID

| Area | On-premises AD DS | Microsoft Entra ID |
|---|---|---|
| Environment | Traditional on-premises Windows networks | Cloud identity service |
| Structure | Forests, domains, OUs and domain controllers | Tenants, users, groups, devices and directory roles |
| Common protocols | Kerberos, LDAP and NTLM where required | OAuth 2.0, OpenID Connect and SAML |
| Device management | Domain join and Group Policy | Entra join and cloud management tools such as Intune |
| Typical use | Windows domain resources and legacy applications | Microsoft 365 and cloud applications |

Organisations can use both services in a hybrid identity environment. They remain distinct services with different capabilities.

---

## 4. VMware networking and hypervisors

### VMware network connection types

Open a VM's settings in VMware Workstation Pro:

**VM > Settings > Network Adapter**

| Network type | How it works | Common use |
|---|---|---|
| Bridged | VM connects to the physical LAN as another device and normally receives an address from the physical network's DHCP server. | When the VM needs to be visible on the physical LAN. |
| NAT | VM uses a private VMware network and accesses external networks through the host's connection. | Convenient home labs with internet access and VM-to-VM communication. |
| Host-only | VM communicates with the host and other VMs on the private virtual network; internet is unavailable by default. | Isolated testing. |

**Recommendation:** NAT is usually a good starting point for a home lab. Connect both VMs to the same VMware NAT network (normally VMnet8), then check its subnet, gateway and DHCP range in **Edit > Virtual Network Editor**.

Important points:

1. Both VMs must use the same virtual network unless routing is configured.
2. Give the domain controller a static IP address that belongs to the actual virtual network.
3. Keep the DC address outside the DHCP pool or reserve it to avoid an address conflict.
4. Configure the client to use the DC's IP address for DNS.
5. Do not use a public DNS server such as `8.8.8.8` as an alternate DNS server on domain clients.
6. Keep Windows Defender Firewall enabled. Diagnose the specific rule or connection instead of disabling the firewall.

### Type 1 and Type 2 hypervisors

A **Type 2 hypervisor** runs as an application on top of a host operating system. VMware Workstation Pro is a Type 2 hypervisor.

A **Type 1 hypervisor** runs directly on the physical hardware. VMware ESXi is a common example.

---

## 5. Prepare the virtual machines

Create two virtual machines in VMware Workstation Pro.

### Suggested VM resources

| Setting | DC01 | WIN11-PC001 |
|---|---:|---:|
| Guest OS | Windows Server 2022 | Windows 11 Pro |
| vCPU | 2 | 2 (4 if available) |
| Memory | 4 GB | 4–8 GB |
| Virtual disk | 60 GB | 80 GB |
| Network | Same VMware network | Same VMware network |
| Firmware | UEFI | UEFI |
| TPM | Not normally required for this Server VM | TPM 2.0 for Windows 11 |

Adjust resources to suit the host computer. Windows 11 Home cannot join a traditional AD DS domain; use Pro, Enterprise or Education.

### Install Windows Server 2022

1. Create a new VM and attach the Windows Server 2022 ISO.
2. Start the VM and boot from the ISO.
3. Select **Windows Server 2022 Standard Evaluation (Desktop Experience)** for the graphical interface.
4. Choose a custom installation on the empty virtual disk.
5. Complete setup and set a strong local Administrator password.

### Install Windows 11 Pro

1. Create a second VM and attach the Windows 11 ISO.
2. Install **Windows 11 Pro**.
3. Create a local administrator account for initial setup.
4. Complete Windows setup and sign in.

### Install VMware Tools

For each VM:

1. Start the VM.
2. In VMware Workstation, select **VM > Install VMware Tools**.
3. Run the installer inside the guest operating system.
4. Complete the installation and restart if requested.

VMware Tools improves guest integration, including display handling and mouse interaction.

---

## 6. Configure Windows Server

Sign in to the Windows Server VM using its local Administrator account.

### 6.1 Open Server Manager

Server Manager normally opens automatically after sign-in. If it does not, open Start and search for **Server Manager**.

Server Manager is the main graphical console for adding server roles, features and managing server settings.

![Server Manager - Local Server](screenshots/09-local-server-before.png)

### 6.2 Rename the server to DC01

Rename the server before promoting it to a domain controller.

1. In **Server Manager > Local Server**, select the computer name.
2. Select **Change**.
3. Enter `DC01`.
4. Confirm the changes and restart the server.

![Rename server](screenshots/rename.png)

### 6.3 Check the current network configuration

Open Command Prompt and run:

```cmd
ipconfig
```

Review the IPv4 address, subnet mask and default gateway.

![IP configuration](screenshots/ipconfig.png)

### 6.4 Configure a static IPv4 address

A domain controller should have a stable IP address so that domain clients can reliably find its services.

1. Press `Win + R`.
2. Enter `ncpa.cpl`.
3. Right-click the active Ethernet adapter and select **Properties**.
4. Open **Internet Protocol Version 4 (TCP/IPv4)**.
5. Select **Use the following IP address** and enter the lab values.

| Field | Value |
|---|---|
| IP address | `192.168.1.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| Preferred DNS server | `192.168.1.100` after DNS is installed |
| Alternate DNS server | Leave blank |

![DC01 static IP settings](screenshots/10-dc01-static-ip.png)

> **Check the gateway:** The gateway must be the actual router or VMware virtual-network gateway for the subnet in use. Do not assume it is `.1`. If the lab is using VMware NAT, check the gateway and subnet in Virtual Network Editor and ensure the DC's static IP belongs to that NAT subnet.

### 6.5 Review Local Server settings

Review these settings in **Server Manager > Local Server**:

| Setting | Lab recommendation |
|---|---|
| Remote Management | Leave enabled if required for administration. |
| Remote Desktop | Optional; enable only when needed and restrict access. |
| NIC Teaming | Disabled; this lab uses one virtual network adapter. |
| Windows Update | Install required updates. |
| Microsoft Defender Antivirus | Keep real-time protection enabled. |
| Windows Defender Firewall | Keep enabled for all profiles. |
| IPv6 | Leave enabled unless there is a specific reason to change it. |
| Time zone | Select the appropriate Australian Eastern time zone for the host's location. |

![Local Server settings](screenshots/local_server.png)

For Melbourne, select **(UTC+10:00) Canberra, Melbourne, Sydney**. Windows applies daylight saving changes automatically.


<img src="screenshots/time_zone.png" alt="Time zone" width="500">

### 6.6 Verify server configuration

Restart if required, then run:

```cmd
hostname
ipconfig /all
ping 192.168.1.1
```

Confirm that the computer name is `DC01` and that the IPv4 configuration matches the lab network.

![DC01 IP verification](screenshots/11-dc01-ipconfig.png)

---

## 7. Install AD DS and DNS

Active Directory relies on DNS so that domain computers can locate domain controllers and other domain services.

1. Open **Server Manager**.
2. Select **Manage > Add Roles and Features**.
3. Select **Role-based or feature-based installation**.
4. Select `DC01` from the server pool.
5. On **Server Roles**, select **Active Directory Domain Services**.
6. Select **Add Features** when prompted.
7. Select **DNS Server** and accept its required features.
8. Continue through the wizard and select **Install**.
9. Wait for the installation to complete.

![Select AD DS and DNS roles](screenshots/12-roles-adds-dns.png)

![Role installation complete](screenshots/13-install-complete.png)

Installing the AD DS role does not automatically make the server a domain controller. The server must be promoted in the next phase.

---

## 8. Promote DC01 to a domain controller

After installing the roles:

1. In Server Manager, select the notification flag.
2. Select **Promote this server to a domain controller**.
3. Under **Deployment Configuration**, choose **Add a new forest**.
4. Enter the root domain name:

```text
ad.southerncross.test
```

![Create a new forest](screenshots/14-new-forest.png)

### Domain Controller Options

- Select DNS Server.
- Keep Global Catalog selected.
- Do not select Read-only domain controller for this first writable DC.
- Choose a strong Directory Services Restore Mode (DSRM) password.

The DSRM password is used for specific directory recovery operations. Store it securely and do not put it in the repository or screenshots.

![Domain Controller Options](screenshots/15-dc-options.png)

### DNS Options

A warning that a DNS delegation cannot be created is expected for a standalone lab forest without a parent DNS zone. Leave DNS delegation unticked and continue.

### NetBIOS domain name

Use:

```text
SOUTHERNCROSS
```

This is the short domain name used in sign-in formats such as:

```text
SOUTHERNCROSS\pshrestha
```

### Database, log and SYSVOL paths

The default paths are suitable for this small lab:

| Component | Default path |
|---|---|
| AD database | `C:\Windows\NTDS` |
| AD log files | `C:\Windows\NTDS` |
| SYSVOL | `C:\Windows\SYSVOL` |

Review the configuration and run the prerequisite check. Read any warnings and resolve errors before selecting **Install**.

![Prerequisite check](screenshots/16-prereq-check.png)

The server will be promoted and normally restart automatically.

### Sign in after promotion

After restart, sign in using the domain Administrator account:

```text
SOUTHERNCROSS\Administrator
```

![Domain sign-in](screenshots/17-domain-signin.png)

### Verify the domain controller

Open Command Prompt and run:

```cmd
hostname
whoami
ipconfig /all
```

Open Server Manager > Tools and confirm that Active Directory and DNS management tools are available.

![Domain controller verification](screenshots/18-dc-verification.png)

---

## 9. Explore Active Directory management tools

Open **Server Manager > Tools**.

| Tool | Run command | Purpose |
|---|---|---|
| Active Directory Users and Computers | `dsa.msc` | Manage users, computers, groups and OUs |
| Active Directory Administrative Center | `dsac.exe` | Additional AD administration |
| Active Directory Domains and Trusts | `domain.msc` | Manage domain and trust settings |
| Active Directory Sites and Services | `dssite.msc` | Manage sites, subnets and replication |
| DNS Manager | `dnsmgmt.msc` | Manage DNS zones and records |
| Group Policy Management | `gpmc.msc` | Create and manage GPOs |

### Default containers

In Active Directory Users and Computers, expand `ad.southerncross.test`. Common default containers include:

- **Builtin**
- **Computers**
- **Domain Controllers**
- **ForeignSecurityPrincipals**
- **Managed Service Accounts**
- **Users**

The default `Computers` and `Users` objects are containers, not OUs. GPOs can be linked to sites, domains and OUs, but not directly to those default containers.

---

## 10. Create an OU, user and security group

### Suggested OU structure

Create a simple structure for the lab:

```text
ad.southerncross.test
|
+-- SOUTHERNCROSS_USERS
+-- SOUTHERNCROSS_COMPUTERS
+-- SOUTHERNCROSS_GROUPS
+-- SOUTHERNCROSS_SERVERS
```

### Create the OUs

For each OU:

1. Open **Active Directory Users and Computers** (`dsa.msc`).
2. Right-click the domain `ad.southerncross.test`.
3. Select **New > Organizational Unit**.
4. Enter the OU name.
5. Keep **Protect container from accidental deletion** selected.
6. Select **OK**.

![Create organisational unit](screenshots/ou.png)

### Create the domain user

1. Right-click `SOUTHERNCROSS_USERS`.
2. Select **New > User**.
3. Enter the user's first and last name.
4. Set the user logon name to `pshrestha`.
5. Set a strong lab password.
6. Select **User must change password at next logon** where appropriate.
7. Finish the wizard.

<img src="screenshots/22-new-user.png" alt="Create domain user" width="500">
The account can sign in using either:

```text
SOUTHERNCROSS\pshrestha
```

or:

```text
pshrestha@ad.southerncross.test
```

### Review user properties

Open the user's properties and explore:

- **General:** contact details.
- **Account:** logon name, password and account status.
- **Organization:** department, job title and manager.
- **Member Of:** security group memberships.

Enable **View > Advanced Features** in ADUC to access additional options such as the Attribute Editor.

![Attribute Editor](screenshots/24-attribute-editor.png)

### Security groups and least privilege

Use security groups to assign access to resources rather than assigning permissions to individual users wherever practical.

For example, create a group such as `SG-Finance-Users` and add the appropriate users. Do not add ordinary users to **Domain Admins**. Domain Admins is a highly privileged group intended for domain administration.

---

## 11. Configure and join the Windows 11 client

Before joining the domain, the Windows 11 VM must be able to communicate with `DC01` and use its DNS service.

> Windows 11 Home cannot join a traditional AD DS domain. Use Windows 11 Pro, Enterprise or Education.

### 11.1 Check the client's network

Sign in to `WIN11-PC001`, open Command Prompt and run:

```cmd
ipconfig /all
```

Check the IPv4 address, subnet mask and gateway. The client and DC must be on the same reachable network.

### 11.2 Set the client's DNS server

1. Press `Win + R`.
2. Enter `ncpa.cpl`.
3. Right-click the active Ethernet adapter and select **Properties**.
4. Open **Internet Protocol Version 4 (TCP/IPv4)**.
5. Keep **Obtain an IP address automatically** selected if using DHCP.
6. Select **Use the following DNS server addresses**.
7. Set Preferred DNS to `192.168.1.100`.
8. Leave Alternate DNS blank.

<img src="screenshots/26-client-dns.png" alt="Windows 11 client DNS settings" width="500">
<br>Do not configure a public DNS server as the client's alternate DNS server. The client must use the AD DNS server to find domain-specific records.

### 11.3 Test connectivity and DNS

Open Command Prompt on the client:

```cmd
ping 192.168.1.100
nslookup ad.southerncross.test
```

A ping failure does not always mean the domain will fail; ICMP can be blocked by a firewall. DNS resolution is essential for locating the domain controller.

<img src="screenshots/ping.png" alt="Client connectivity tests" width="600">

### 11.4 Join the domain

1. Press `Win + R`.
2. Enter `sysdm.cpl`.
3. Open the **Computer Name** tab and select **Change**.
4. Set the computer name to `WIN11-PC001`.
5. Under **Member of**, select **Domain**.
6. Enter:

```text
ad.southerncross.test
```

7. When prompted, enter an account authorised to join computers to the domain.
8. After the welcome message, restart the client.

![Windows 11 domain join](screenshots/28-domain-join.png)


### 11.5 Sign in using the domain user

At the Windows sign-in screen, choose **Other user** and sign in as:

```text
SOUTHERNCROSS\pshrestha
```

or:

```text
pshrestha@ad.southerncross.test
```

![Domain user sign-in](screenshots/29-user-signin.png)

---

## 12. Verify the domain environment

### On the Windows 11 client

Open Command Prompt and run:

```cmd
hostname
whoami
whoami /groups
nltest /dsgetdc:ad.southerncross.test
gpresult /r
```
![Verify Domain Env](screenshots/verify_domain.png)
![Verify Domain Env2](screenshots/verify_domain1.png)
Check that:

- The computer name is `WIN11-PC001`.
- `whoami` shows the domain user.
- The domain controller discovery command returns `DC01`.
- The expected domain policies are listed in `gpresult /r`.

### On DC01

Open **Active Directory Users and Computers** and expand the domain.

- Confirm that the user account exists in `SOUTHERNCROSS_USERS`.
- Confirm that the computer account for `WIN11-PC001` exists.
- Move the computer object into `SOUTHERNCROSS_COMPUTERS` if required.

![Computer object in Active Directory](screenshots/30-computer-object.png)



### Group Policy

Group Policy allows administrators to apply settings centrally to users and computers.

For a basic test, use Group Policy Management (`gpmc.msc`) to create a simple GPO, link it to the appropriate OU, and configure a low-risk setting. On the client, run:

```cmd
gpupdate /force
gpresult /r
```

Confirm that the policy is applied.

![Group Policy result](screenshots/31-gpo-result.png)

---

## 13. Common IT support scenarios

These exercises simulate common service desk requests. Use test accounts only. In a real workplace, verify the caller's identity, follow the organisation's approval process and record the work in the ticketing system.

### Scenario 1: Unlock a user account

**Issue:** A user reports that their account is locked.

1. Open ADUC (`dsa.msc`).
2. Find and open the user's account.
3. Select the **Account** tab.
4. Select **Unlock account** if the option is available.
5. Apply the change and ask the user to try signing in.

![Unlock account](screenshots/32-unlock-account.png)

### Scenario 2: Reset a password

**Issue:** A user has forgotten their password.

1. Verify the user's identity.
2. In ADUC, right-click the user.
3. Select **Reset Password**.
4. Set a temporary password.
5. Select **User must change password at next logon** where appropriate.
6. Deliver the temporary password through an approved channel.

![Password reset](screenshots/33-password-reset.png)


### Scenario 3: Disable an account

**Issue:** An employee is leaving the organisation.

1. Confirm the authorised offboarding request and effective date.
2. Find the user in ADUC.
3. Right-click the account and select **Disable Account**.
4. Confirm the account is disabled.

![Disabled account](screenshots/34-disable-account.png)

### Scenario 4: Re-enable an account

**Issue:** An employee is returning from leave.

1. Confirm the approval to restore access.
2. Open the account in ADUC.
3. Right-click and select **Enable Account**.
4. Check account expiry, password status and group membership.

![Enabled account](screenshots/35-enable-account.png)

### Scenario 5: Update department and job title

**Issue:** An employee changes role.

1. Open the user properties in ADUC.
2. Select the **Organization** tab.
3. Update Department, Job Title and other approved fields.
4. Apply the changes.

<img src="screenshots/36-organisation.png" alt="Organisation details" width="500">

### Scenario 6: Restrict logon hours

**Issue:** A user should only be allowed to sign in during approved hours.

1. Open the user properties.
2. Select the **Account** tab.
3. Select **Logon Hours**.
4. Configure the permitted schedule according to the approved request.
5. Apply the change and test with the lab account.

<img src="screenshots/37-logon-hours.png" alt="Logon hours" width="700">
### Scenario 7: Restrict logon to a specific workstation

**Issue:** A user should be permitted to sign in only to an approved computer.

1. Open the user properties.
2. Select the **Account** tab.
3. Select **Log On To**.
4. Choose **The following computers**.
5. Add `WIN11-PC001` and apply the change.

<img src="screenshots/38-logon-workstations.png" alt="Log On To restriction" width="700">
Remove temporary restrictions after testing.

### Scenario 8: Diagnose a DNS issue

**Issue:** The client cannot locate the domain.

1. Check the client's DNS server with `ipconfig /all`.
2. Confirm the preferred DNS server is `192.168.1.100`.
3. Run `nslookup ad.southerncross.test`.
4. Check that the DNS Server service is running on `DC01`.
5. Correct the client DNS configuration and test again.

![DNS troubleshooting](screenshots/39-dns-fault.png)

Windows usually prefers the IPv6 one. Your router knows nothing about ad.southerncross.test, so it answers "not found", and Windows accepts that answer without trying the DC.

#### 1. Confirm it
```
nslookup ad.southerncross.test 192.168.1.100
```
If this returns `192.168.1.100`, your DC's DNS is working and you only need to fix the client.

On the Windows 11 client

#### Fix DNS

1. Press **Win + R**, type `ncpa.cpl` and press Enter.
2. Right-click **Ethernet0** and select **Properties**.
3. Untick **Internet Protocol** Version 6 (TCP/IPv6).
4. Double-click **Internet Protocol Version 4 (TCP/IPv4)**.
5. Leave the IP address on automatic. Select Use the following DNS server addresses, enter `192.168.1.100` as Preferred, and leave Alternate blank.
6. Click **OK**, then **Close**.
7. Right-click **Ethernet0**, **Disable**, then **Enable** it again. This refreshes the connection.

To test, open **Command Prompt** and run ping `ad.southerncross.test`. There's no simple GUI equivalent for this.

#### On the **domain controller** (only if the ping still fails)

- **Static IP:** in ncpa.cpl, check the adapter's IPv4 properties show `192.168.1.100`.
- **Domain name:** open **Server Manager → Local Server** and check Domain reads `ad.southerncross.test`.
- **DNS service:** run `services.msc` and check DNS Server is Running.
- **DNS zone:** run `dnsmgmt.msc`, expand your server, then **Forward - Lookup Zones**. You should see `ad.southerncross.test`, with a **Host (A) record** pointing to `192.168.1.100`.

#### Join the domain (on the client)

1. Press **Win + R**, type `sysdm.cpl` and press **Enter**.
2. On the **Computer Name** tab, click `Change`.
3. Select **Domain**, enter `ad.southerncross.test` and click **OK**.
4. Enter the domain admin **username** and **password**, for example `Administrator@ad.southerncross.test`.
5. After the welcome message, click **OK** and `restart`.

**Verify:** on the DC, run `dsa.msc` and open the Computers container. `WIN11-PC001` should be listed (press F5 if it isn't).

### Scenario 9: Troubleshoot a domain join failure

**Issue:** Windows reports that the domain cannot be found or contacted.

Check in this order:

1. Both VMs are connected to the same reachable VMware network.
2. The client can reach the DC's IP address.
3. The client uses the DC for DNS.
4. `nslookup ad.southerncross.test` resolves correctly.
5. The domain name is entered correctly.
6. The join account has permission to join the computer.
7. The DC's date and time are correct.

<img src="screenshots/40-join-failure.png" alt="Domain join failure" width="700">

### Scenario 10: Check whether a workstation is domain joined

On the client, run:

```cmd
whoami
systeminfo
```

You can also open **Settings > System > About** and review the domain or workgroup information.

![Domain status](screenshots/41-domain-status.png)


---

## 14. Troubleshooting

| Problem | What to check | Typical resolution |
|---|---|---|
| VMs cannot communicate | VMware network adapter settings and `ipconfig` | Connect both VMs to the same virtual network or configure routing. |
| Client has an address in a different subnet | IPv4 address and subnet mask on both VMs | Correct the VMware network or IP configuration. |
| Client cannot find the domain | Client DNS settings | Set preferred DNS to `192.168.1.100`. |
| Domain name does not resolve | `nslookup ad.southerncross.test` | Check DNS service, zone and client DNS configuration. |
| Ping fails | Network path and firewall rules | Check connectivity; ICMP may be blocked even when AD services work. |
| Domain join fails | DNS, connectivity, domain spelling and credentials | Resolve DNS and network issues before retrying. |
| User cannot sign in | Account enabled/locked, password, logon restrictions and DC connectivity | Correct the specific account or connectivity issue. |
| Group Policy does not apply | OU location, GPO link and security filtering | Move the object to the correct OU and check the GPO link. |
| `nslookup` shows `Server: Unknown` | Reverse DNS/PTR record | The DNS server may not have a reverse lookup record; this alone does not prove DNS is broken. |
| Time/Kerberos error | Date, time and time zone on client and DC | Correct time synchronisation and retry. |

### Important DNS reminder

Domain-joined Windows clients must use DNS that can resolve the AD domain and its service records. Do not set a public DNS server such as `8.8.8.8` as an alternate DNS server on the client or domain controller network adapter. Configure DNS forwarders on the DNS server if external name resolution is required.

---

## 15. Useful commands

These are the everyday commands used most often during this lab.

| Command | Run on | Purpose |
|---|---|---|
| `ipconfig` | Server or client | View basic IP configuration |
| `ipconfig /all` | Server or client | View detailed IP, DNS and DHCP settings |
| `hostname` | Server or client | Display the computer name |
| `ping 192.168.1.100` | Client | Test basic reachability to the DC |
| `nslookup ad.southerncross.test` | Client | Test DNS resolution |
| `whoami` | Client | Display the signed-in account |
| `whoami /groups` | Client | Display the user's security groups |
| `nltest /dsgetdc:ad.southerncross.test` | Client | Find a domain controller |
| `gpupdate /force` | Client | Refresh Group Policy |
| `gpresult /r` | Client | View applied Group Policy |

Use Command Prompt for the commands above. Most account and computer management in this walkthrough is performed through the Windows graphical tools.

---

## 16. Lab completion checklist

- [ ] Both VMs are installed and connected to the same reachable VMware network.
- [ ] `DC01` has the intended static IP configuration.
- [ ] The server is named `DC01`.
- [ ] AD DS and DNS roles are installed.
- [ ] `DC01` has been promoted to a domain controller.
- [ ] The AD domain is `ad.southerncross.test`.
- [ ] The NetBIOS domain name is `SOUTHERNCROSS`.
- [ ] The domain user `pshrestha` has been created.
- [ ] The client uses `192.168.1.100` as its preferred DNS server.
- [ ] `WIN11-PC001` has joined the domain.
- [ ] The domain user can sign in to the client.
- [ ] The client can locate the domain controller.
- [ ] The computer object is visible in ADUC.
- [ ] Basic Group Policy processing has been tested.
- [ ] Account support scenarios have been practised.
- [ ] Screenshots contain no passwords or sensitive information.

---

## 17. Lab versus production

| Home lab | Production environment |
|---|---|
| One domain controller | Usually multiple domain controllers with tested recovery procedures |
| Small number of test users | Role-based account lifecycle and access processes |
| Manual client configuration | Managed DHCP and DNS configuration |
| Lab credentials | Individual accounts, least privilege and privileged-access controls |
| Manual testing | Change management, monitoring, documentation and ticketing |
| VM snapshots | Proper, tested and AD-aware backup and recovery |

A lab is for learning and experimentation. Do not copy its simplified security or availability choices directly into a production environment.

---


## References

- [Microsoft Learn – Active Directory Domain Services](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft Learn – Install Active Directory Domain Services](https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft Learn – DNS and AD DS](https://learn.microsoft.com/windows-server/networking/dns/dns-top)
- [Microsoft Learn – Group Policy](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Microsoft Evaluation Center – Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)

---

*This project is a personal hands-on lab created to practise Windows Server administration, Active Directory, DNS, domain join and entry-level IT support tasks.*
