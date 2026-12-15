\# Phase 2: Domain Controller (DC01)



\## Goal

Build the central server for the company network: Active Directory for users and computers, DNS for name resolution, and DHCP for automatic IP addressing.



\## VM settings

\- Windows Server 2025 Standard Evaluation (Desktop Experience)

\- 2.5GB RAM, 2 CPUs, 60GB disk

\- Network: Internal Network "LabLAN" (behind the OPNsense firewall)



\## Network configuration

| Setting | Value |

|---|---|

| Hostname | DC01 |

| IP address | 10.10.10.10/24 (static) |

| Gateway | 10.10.10.1 (OPNsense) |

| DNS | 10.10.10.1 (later changed to itself, 10.10.10.10) |



!\[Ping tests](../screenshots/02-dc01-pings.png)



\## Steps

1\. Installed Windows Server with Desktop Experience

2\. Renamed the computer to DC01

3\. Set a static IP and tested gateway, internet and DNS

4\. Opened the OPNsense web dashboard from DC01 and set the firewall hostname (fw01), domain (lab.local) and time zone

5\. Set DC01's time zone to Australia/Melbourne (Active Directory relies on accurate time)

6\. Installed the Active Directory Domain Services and DHCP Server roles with PowerShell:

&#x20;  `Install-WindowsFeature AD-Domain-Services, DHCP -IncludeManagementTools`

!\[Roles installed](../screenshots/02-install-roles.png)

7\. ...



\## Problems and fixes

\- \*\*Server Core installed instead of Desktop Experience:\*\* VirtualBox's unattended install picked the edition. Reinstalled with unattended install disabled.

\- \*\*"Destination host unreachable" to the gateway:\*\* both VMs' network adapters were set to NAT. Moved them to the shared internal network "LabLAN".

\- \*\*No internet from DC01:\*\* the firewall's WAN connection hadn't refreshed after adapter changes. Fixed by restarting OPNsense.



\## What I learned

\- Servers need static IPs so other devices can always find them

\- Troubleshooting connectivity layer by layer: gateway → internet → DNS

\- Windows Server features are added as "roles", and they can be installed from PowerShell as well as the GUI

\- ...

