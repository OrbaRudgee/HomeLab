\# Phase 1: Firewall (OPNsense)



\## Goal

Create a firewall/router that separates the lab network from the internet.



\## VM settings

\- 1GB RAM, 1 CPU, 20GB disk

\- Adapter 1: NAT (WAN)

\- Adapter 2: Internal Network "LabLAN" (LAN)



\## Steps

1\. Installed OPNsense (UFS) from the DVD ISO

2\. Assigned em0 = WAN, em1 = LAN

3\. Set LAN to 10.10.10.1/24 with a temporary DHCP range .100–.200

4\. Tested internet access by pinging 8.8.8.8



!\[Network adapters](../screenshots/01-opnsense-network-adapters.png)



\## Problems and fixes

\- (write anything that went wrong and how you fixed it)



\## What I learned

\- (2–3 points, for example what WAN vs LAN means and why the lab is isolated)

