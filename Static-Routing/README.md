
# Static Routing Lab

## Overview

This lab demonstrates the configuration of a small network using Cisco Packet Tracer. Three routers and two PCs were configured with IPv4 addressing and static routes to enable communication between different networks.

## Network Topology

- 3 Cisco 2911 Routers (R1, R2, R3)
- 2 Cisco 2960 Switches
- 2 PCs (PC1 and PC2)

## Configurations Performed

- Configured router hostnames.
- Assigned IPv4 addresses to router interfaces.
- Configured IP address, subnet mask, and default gateway on both PCs.
- Configured static routes on all required routers.
- Verified interface status using `show ip interface brief`.
- Verified routing table using `show ip route`.
- Tested end-to-end connectivity using `ping`.

## Verification

- PC1 successfully communicated with PC2.
- Static routes were installed correctly in the routing table.
- All required router interfaces were in the up/up state.

## Skills Practiced

- IPv4 Addressing
- Router Interface Configuration
- Static Routing
- Cisco IOS CLI
- Network Troubleshooting
