# Windows Deployment Services (WDS) & PXE Boot Deployment

## Project Overview

This project demonstrates the implementation of **Windows Deployment Services (WDS)** in a Windows Server 2022 lab environment.

The main objective of this project was to configure a centralized Windows deployment environment that allows a client computer to boot from the network using **PXE (Preboot Execution Environment)** and connect to the WDS server.

The project was implemented using **Windows Server 2022** and **VMware Workstation** in a virtual lab environment.

The configuration includes:

- Installing the Windows Deployment Services (WDS) role
- Configuring Windows Deployment Services
- Adding a Windows boot image (`boot.wim`)
- Adding a Windows installation image (`install.wim`)
- Creating a client virtual machine for network deployment
- Configuring the client VM network
- Booting the client through PXE
- Connecting the client to the WDS server
- Reaching the Windows Deployment Services authentication stage

---

## Lab Environment

The lab environment consists of Windows Server and Windows client virtual machines running in VMware Workstation.

| Component | Purpose |
|---|---|
| Windows Server 2022 | Server operating system |
| SRV_01 | WDS / infrastructure server |
| CL_02 | PXE deployment client |
| Active Directory Domain | `vtc.local` |
| WDS Server FQDN | `SRV_01.vtc.local` |
| VMware Workstation | Virtualization platform |
| VTC_Lan | Virtual lab network |
| Windows Installation Media | Source for WIM deployment images |

> The screenshots in this repository were captured from my practical Windows Server lab environment.

---

# Implementation

## 1. Install Windows Deployment Services Role

The first step was to install the **Windows Deployment Services** server role through Server Manager.

Windows Deployment Services provides the functionality required to deploy Windows operating systems to computers over a network.

During the role installation, the required WDS management tools were also selected.

![Install Windows Deployment Services](screenshots/01-install-wds-role.png)

---

## 2. Add the WDS Boot Image

After configuring Windows Deployment Services, a Windows boot image was added to the WDS server.

The boot image was selected from:

```text
D:\sources\boot.wim
```

The `boot.wim` file provides the Windows Preinstallation Environment used to start the deployment process on a PXE client.

![Add WDS Boot Image](screenshots/02-add-wds-boot-image.png)

---

## 3. Add the Windows Installation Image

The Windows installation image was then added to Windows Deployment Services.

The installation image was selected from:

```text
D:\sources\install.wim
```

This WIM file contains the Windows operating system installation image that can be used during network-based deployment.

![Add WDS Install Image](screenshots/03-add-wds-install-image.png)

---

## 4. Create a PXE Client Virtual Machine

A separate virtual machine was created in **VMware Workstation** to test the Windows Deployment Services environment.

The client virtual machine was configured as:

```text
CL_02
```

This VM acts as the target computer that connects to the deployment server through the network.

![Create PXE Client VM](screenshots/04-create-pxe-client-vm.png)

---

## 5. Configure the Client Network

The network adapter of the client virtual machine was configured to use the same virtual lab network as the Windows Server infrastructure.

The VMware network configuration used:

```text
LAN segment: VTC_Lan
```

Having the client and server in the appropriate network environment allows the PXE client to discover and communicate with the WDS infrastructure.

![Configure Client Network](screenshots/05-configure-client-network.png)

---

## 6. PXE Network Boot

The client virtual machine was then started using network boot.

The WDS Boot Manager successfully detected the deployment infrastructure.

The client received:

```text
Client IP: 192.168.100.23
Server IP: 192.168.100.254
Server Name: SRV_01.vtc.local
```

The following message confirmed that the PXE client successfully reached the network boot service:

```text
Press ENTER for network boot service.
```

This demonstrates successful communication between the client and the Windows Deployment Services infrastructure.

![PXE Network Boot](screenshots/06-pxe-network-boot.png)

---

## 7. Windows Deployment Services Authentication

After the PXE boot process, the client successfully loaded **Windows Setup through Windows Deployment Services**.

The Windows Setup environment connected to:

```text
SRV_01.vtc.local
```

The deployment environment then requested authorized domain credentials before continuing with the Windows installation process.

This demonstrates that the client successfully progressed from PXE network boot to the WDS deployment environment.

![WDS Client Authentication](screenshots/07-wds-client-authentication.png)

---

# Deployment Workflow

The practical workflow demonstrated in this project is:

```text
Windows Server 2022
        │
        ▼
Install WDS Role
        │
        ▼
Configure WDS
        │
        ├── Add boot.wim
        │
        └── Add install.wim
        │
        ▼
Create Client VM
        │
        ▼
Configure Virtual Network
        │
        ▼
Start PXE Network Boot
        │
        ▼
Client Discovers WDS Server
        │
        ▼
Load Windows Deployment Environment
        │
        ▼
WDS Authentication
```

---

# Key Technologies

This project provided practical experience with:

- Windows Server 2022
- Windows Deployment Services (WDS)
- PXE Network Boot
- Windows Imaging Format (WIM)
- `boot.wim`
- `install.wim`
- Windows Preinstallation Environment
- Active Directory domain environment
- VMware Workstation
- Virtual networking
- Windows client deployment

---

# Skills Demonstrated

Through this project, I practiced the following system administration skills:

### Windows Server Administration

Installation and configuration of a Windows Server role using Server Manager.

### Windows Deployment Services

Understanding how WDS can provide centralized Windows operating system deployment services.

### Windows Imaging

Working with Windows deployment image files including:

```text
boot.wim
install.wim
```

### PXE Boot

Configuring and testing a client machine capable of starting the Windows deployment process through the network.

### Virtualization

Creating and configuring Windows Server and client virtual machines using VMware Workstation.

### Network Configuration

Configuring virtual network connectivity between the deployment server and client machines.

### Troubleshooting

Verifying network communication and confirming that the PXE client could discover the WDS server and reach the Windows Deployment Services authentication stage.

---

# What I Learned

This project helped me understand how operating systems can be deployed through a centralized Windows Server environment instead of manually installing Windows on individual computers.

I gained practical understanding of:

- The purpose of Windows Deployment Services
- How PXE boot works in a Windows Server environment
- The difference between boot and installation WIM images
- How a client discovers a deployment server
- How VMware networking can be used to simulate an enterprise deployment environment
- How Windows Setup can be delivered through the network
- How Active Directory credentials can be used during the WDS deployment process

---

# Real-World Application

Windows Deployment Services can be useful in environments where administrators need to deploy Windows to multiple computers.

For example, an organization may have many new desktop computers that require Windows installation.

Instead of manually installing Windows from USB media on every computer, an administrator can maintain deployment images on a centralized WDS server.

Client computers can then start through PXE and access the Windows deployment environment through the network.

This can help system administrators standardize and simplify operating system deployment.

---

# Project Evidence

The repository contains screenshots documenting the implementation:

```text
screenshots/
│
├── 01-install-wds-role.png
├── 02-add-wds-boot-image.png
├── 03-add-wds-install-image.png
├── 04-create-pxe-client-vm.png
├── 05-configure-client-network.png
├── 06-pxe-network-boot.png
└── 07-wds-client-authentication.png
```

---

# Project Status

**Completed Lab Implementation**

Successfully demonstrated:

- WDS role installation
- Boot image configuration
- Installation image configuration
- PXE client VM preparation
- Virtual network configuration
- Successful PXE discovery
- WDS server communication
- Windows Deployment Services authentication stage

---

## Author

**Hasitha Ramesh**

BSc IT Undergraduate  
The Open University of Sri Lanka

Interested in:

- Network Administration
- System Administration
- Windows Server Administration
- Cybersecurity
- Cloud Technologies

---

## Portfolio Project

This project is part of my practical **Windows Server & Network Administration Portfolio**, documenting hands-on experience with enterprise infrastructure technologies.