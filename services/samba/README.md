# Samba — Network File Sharing

## Overview

Samba provides centralized network storage on my Ubuntu HomeLab server, allowing me to access and manage files directly from Windows over the local network.

| Parameter | Configuration |
|---|---|
| Version | Samba 4.23.6 |
| Deployment | Native Ubuntu service |
| Protocol | SMB2 / SMB3 |
| Port | TCP 445 |
| Storage | `/srv/samba/HomeLab` |
| Authentication | User-based |
| Firewall | UFW |
| Automatic startup | Enabled |

## Installation

Samba was installed through the Ubuntu package manager and configured to start automatically.

```bash
sudo apt install samba
```

![Samba Installation](../../assets/samba/images/01-samba-installation.png)

![Service Status](../../assets/samba/images/02-samba-service-status.png)

## Storage & Authentication

A dedicated shared directory was created with restricted filesystem permissions and password-based authentication.

![Storage Directory](../../assets/samba/images/03-samba-storage.png)

![User Authentication](../../assets/samba/images/04-samba-authentication.png)

The complete server configuration is available in [smb.conf](./smb.conf).

## Network & Security

Samba operates over TCP port 445, with SMB1, NetBIOS, guest access and printer sharing disabled. UFW is configured to restrict incoming SMB connections to my Windows PC.

![Network Configuration](../../assets/samba/images/05-samba-network.png)

![Firewall Configuration](../../assets/samba/images/06-samba-firewall.png)

## File Sharing & Verification

The shared storage is accessible directly through Windows File Explorer:

```
\\192.168.0.111\HomeLab
```

A test file was created on Windows and successfully verified on the Ubuntu server, confirming network connectivity and file-writing functionality.

![Windows File Sharing](../../assets/samba/images/07-samba-windows-test.png)

![Linux File Verification](../../assets/samba/images/08-samba-linux-verification.png)

Samba is operational. Reboot recovery and backup restoration will be tested as part of the wider HomeLab infrastructure.
