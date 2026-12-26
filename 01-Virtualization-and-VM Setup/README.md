# Lab 1: VMware Workstation Pro Setup with Windows Server 2022 and Windows 10/11 Pro

This is the first lab in a Windows Server series. It installs VMware Workstation Pro and builds two virtual machines: a server and a user PC. In Lab 2, the server becomes a domain controller and the PC joins its domain.

| VM | Operating system | Future role |
|---|---|---|
| `DC01` | Windows Server 2022 Standard Evaluation (Desktop Experience) | Domain controller |
| Client PC | Windows 10 Pro (Windows 11 Pro also works) | User workstation |

> In the screenshots, the server VM is named `Windows Server 2022` and the client VM `Windows 11 x64`. The client VM uses the Windows 11 hardware profile with a Windows 10 ISO.

## Contents

1. [Prerequisites](#prerequisites)
2. [Install VMware Workstation Pro](#1-install-vmware-workstation-pro)
3. [Create the server VM](#2-create-the-server-vm)
4. [Install Windows Server 2022](#3-install-windows-server-2022)
5. [Install VMware Tools](#4-install-vmware-tools)
6. [Create the client VM](#5-create-the-client-vm)
7. [Install Windows 10 or 11 Pro](#6-install-windows-10-or-11-pro)
8. [Verify and snapshot](#7-verify-and-snapshot)
9. [Troubleshooting](#troubleshooting)

## Prerequisites

- A 64-bit Intel or AMD computer with virtualisation (VT-x or AMD-V) enabled in BIOS/UEFI.
- 16 GB of RAM recommended, and about 120 GB of free disk space.
- [Windows Server 2022 evaluation ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022) (180 days).
- A Windows 10 or 11 ISO from Microsoft.

**Windows 10 or 11?** The VM and installation steps are very similar. Windows 11 needs UEFI, Secure Boot capability and a virtual TPM. Windows 10 reached end of support on 14 October 2025 and only receives security updates through the Extended Security Updates programme, so prefer Windows 11 for new builds. Use Pro, not Home, because Home cannot join a domain.

## 1. Install VMware Workstation Pro

VMware Workstation Pro is a **Type 2 (hosted) hypervisor**: it runs as an application on your operating system. A **Type 1 (bare-metal) hypervisor**, such as VMware ESXi, runs directly on the hardware.

1. Create a free account on the Broadcom Support Portal.
2. Download VMware Workstation Pro for Windows from the free software downloads. No licence key is required.
3. Run the installer as administrator, accept the licence, keep the default options and finish.
4. Restart if prompted, then open VMware Workstation Pro.

This lab used version 26H1. Use the latest release available, as it includes security fixes.

## 2. Create the server VM

Select **File > New Virtual Machine**.

### 2.1 Configuration type

Choose **Custom (advanced)** to control the hardware.

<img src="screenshots/01-new-vm-custom.png" alt="Custom configuration" width="500">

Keep the default hardware compatibility, then select **I will install the operating system later**. This creates a blank disk and avoids VMware's automated Easy Install.

### 2.2 Guest operating system

Select **Microsoft Windows** and **Windows Server 2022**.

<img src="screenshots/02-server-guest-os.png" alt="Server guest operating system" width="500">


### 2.3 Name and location

Name the VM `DC01` and choose a folder with enough free space. The VM name is only a label in VMware; it does not rename Windows.

### 2.4 Firmware

Select **BIOS** for this lab. **UEFI** is the modern alternative and supports Secure Boot. Choose before installing Windows, because changing firmware afterwards can stop the VM booting.

### 2.5 Processors

Recommended: **2 processors with 2 cores each** (4 virtual cores).

The screenshot shows 4 processors with 2 cores (8 in total). This works on a host with enough capacity, but two 8-core VMs can slow a smaller PC.

<img src="screenshots/03-server-processors.png" alt="Processor configuration" width="500">


### 2.6 Memory

Set **4096 MB (4 GB)**.

<img src="screenshots/04-server-memory.png" alt="Memory" width="500">


### 2.7 Network type

This lab uses **bridged networking**.

| Type | How it works | When to use it |
|---|---|---|
| **Bridged** | The VM joins the physical network and normally gets its own IP from the router, like another PC | Other devices need to reach the VM |
| **NAT** | VMware puts VMs on a private subnet and shares the host's connection | Most home labs; isolated from the LAN with internet access |
| **Host-only** | A private network between the host and its VMs, with no internet by default | Offline testing |

**Why bridged here:** it is simple to understand, the VMs get addresses from the same network as the host, and both have internet access.

**Why NAT is also a good choice:** the subnet stays the same when you change Wi-Fi, and lab servers are not exposed to other devices. This is worth considering before Lab 2, where the server needs a static IP. Both VMs must use the same type. Never bridge a lab server onto a work or public network.

<img src="screenshots/05-network-type.png" alt="Network type" width="500">

### 2.8 I/O controller

Select **LSI Logic SAS**. An I/O controller is the virtual hardware that passes data between the operating system and storage. LSI Logic SAS emulates a Serial Attached SCSI controller, and Windows Server includes its driver. It applies to SCSI disks, so it has little effect on the NVMe disk chosen next.

### 2.9 Disk type

Select **NVMe**, a fast, low-overhead storage interface.

<img src="screenshots/06-disk-type.png" alt="Disk type" width="500">

### 2.10 Disk and capacity

Select **Create a new virtual disk**.

<img src="screenshots/07-select-disk.png" alt="New virtual disk" width="500">

Set **60 GB** and **Store virtual disk as a single file**. Leave **Allocate all disk space now** unticked, so the file grows as data is added.


<img src="screenshots/08-disk-capacity.png" alt="Disk capacity" width="500">

Select **Finish**. The VM summary appears.

<img src="screenshots/09-vm-summary.png" alt="VM summary" width="500">

### 2.11 Attach the ISO and check firmware

Open **Edit virtual machine settings > CD/DVD (SATA)**. Select **Use ISO image file**, browse to the Server 2022 ISO and tick **Connect at power on**.

![Server ISO](screenshots/10-server-attach-iso.png)

Then open **Options > Advanced** and confirm **BIOS**.

![Firmware type](screenshots/11-server-firmware-bios.png)

## 3. Install Windows Server 2022

1. Select **Power on this virtual machine**. If asked, press a key to boot from the DVD.
2. The display is small until VMware Tools is installed. Use **View > Stretch Guest > Keep Aspect Ratio Stretch**.

![Stretched guest display](screenshots/12-server-stretch-view.png)

3. Choose language and keyboard settings, then **Install now**.
4. Select **Windows Server 2022 Standard Evaluation (Desktop Experience)**. Without Desktop Experience you get Server Core, which has no full desktop.

![Server edition](screenshots/13-server-edition.png)

5. Accept the licence and choose **Custom: Install Microsoft Server Operating System only (advanced)**.
6. Select the **60 GB unallocated space** and continue.

![Server disk selection](screenshots/14-server-disk-selection.png)

7. Wait for installation (about 5 to 10 minutes, depending on the host).
8. Set a strong password for `Administrator`. Do not record it in this repository.
9. Send **Ctrl + Alt + Delete** to the VM by pressing **Ctrl + Alt + Insert**, then sign in.

![Server lock screen](screenshots/15-server-lock-screen.png)

## 4. Install VMware Tools

1. Select **VM > Install VMware Tools**.

![Install VMware Tools](screenshots/16-install-vmware-tools.png)

2. In the VM, open **This PC > DVD Drive (D:)** and run `setup.exe`. Choose **Typical**.

![VMware Tools wizard](screenshots/17-vmware-tools-wizard.png)

3. Select **Yes** to restart.

![Restart prompt](screenshots/18-vmware-tools-restart.png)

After restarting, the screen fits the window properly.

![Server Manager at full resolution](screenshots/19-server-full-screen.png)

VMware Tools also provides:

- Better graphics and automatic screen resizing.
- Smooth mouse movement between host and VM.
- Copy and paste, and drag and drop, between host and VM.
- Shared folders.
- Network and storage drivers.
- Clean shutdown and restart from VMware.
- Optional time synchronisation with the host (leave off for a domain controller).

Clipboard sharing and shared folders reduce isolation, so disable them if testing untrusted files.

## 5. Create the client VM

Repeat section 2 with these differences.

| Setting | Value used |
|---|---|
| Version | Windows 11 x64 |
| Encryption | Set a password (needed for the virtual TPM) |
| Firmware | UEFI |
| Memory | 4 GB |
| Disk | 64 GB, NVMe |
| Network | Bridged (same as the server) |

![Client guest operating system](screenshots/20-client-guest-os.png)

When asked, set an encryption password and store it in a password manager.

For this VM type, only UEFI is offered. Keep UEFI after installation.

<img src="screenshots/21-client-firmware-uefi.png" alt="UEFI firmware" width="500">

> If you are installing only Windows 10, you can select **Windows 10 x64** as the version. It does not require encryption or a virtual TPM.

Before powering on, attach the Windows ISO under **CD/DVD (SATA)**.

![Client ISO](screenshots/22-client-attach-iso.png)

## 6. Install Windows 10 or 11 Pro

1. Power on, press a key to boot from the DVD and select **Install now**.
2. Select **I don't have a product key**. Activate with a valid licence for ongoing use.

![Product key screen](screenshots/23-client-product-key.png)

3. Select **Windows 10 Pro** (or **Windows 11 Pro**).

![Client edition](screenshots/24-client-edition.png)

4. Accept the licence, choose **Custom** and select the unallocated disk.
5. During setup, choose the organisation or work/school option, then **Sign-in options > Domain join instead** to create a local account. Wording varies between releases. The PC does not join a domain yet.
6. Sign in, install VMware Tools as in section 4 and restart.

## 7. Verify and snapshot

In each VM, run Windows Update, then check:

```cmd
hostname
ipconfig
```

With bridged networking, both VMs should have an IPv4 address in the same subnet as the host.

## Troubleshooting

| Problem | What to check |
|---|---|
| VM will not start (VT-x or AMD-V error) | Enable virtualisation in BIOS/UEFI |
| Boots to a network or "no operating system" screen | ISO selected, **Connect at power on** ticked, press a key at the boot prompt |
| Mouse stuck in the VM | Press **Ctrl + Alt** |
| No network | Adapter connected; in Virtual Network Editor, bridge to the active physical adapter |
| VMware Tools installer does not open | Run `setup.exe` from the DVD drive |

## Next: Lab 2

Rename the server, set a static IP, install Active Directory Domain Services and DNS, promote it to a domain controller and join the client PC to the domain.
