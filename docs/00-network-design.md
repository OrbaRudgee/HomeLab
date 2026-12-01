\# Network Design



\## Overview

A virtual small-business network running in VirtualBox on a single laptop.



\## IP Plan (LabLAN: 10.10.10.0/24)



| Device      | Role                         | IP address        |

|-------------|------------------------------|-------------------|

| OPNsense    | Firewall / router (gateway)  | 10.10.10.1        |

| DC01        | Domain controller, DNS, DHCP | 10.10.10.10       |

| UBUNTU-SRV  | Linux web server             | 10.10.10.20       |

| CLIENT01    | Employee PC (Windows 11)     | DHCP (.100–.200)  |

| KALI        | Attacker (Phase 7 only)      | DHCP              |



\## Networks

\- \*\*WAN:\*\* VirtualBox NAT (gives the firewall internet access through the laptop)

\- \*\*LAN:\*\* VirtualBox internal network named `LabLAN` (isolated from my home network)



\## Domain

\- Domain name: `lab.local`

