Day 4: Hands-on Subnetting Practical

1. Objective

The objective is to divide a network into four equal subnets and assign IP addresses to devices.

2. Network Details

- Original Network: 192.168.50.0/24
- Number of Subnets: 4
- New Prefix: /26
- Subnet Mask: 255.255.255.192
- Usable Hosts per Subnet: 62

3. Subnet Table

Site| Network Address| First Usable Host| Last Usable Host| Broadcast
Head Office| 192.168.50.0| 192.168.50.1| 192.168.50.62| 192.168.50.63
Branch 1| 192.168.50.64| 192.168.50.65| 192.168.50.126| 192.168.50.127
Branch 2| 192.168.50.128| 192.168.50.129| 192.168.50.190| 192.168.50.191
Branch 3| 192.168.50.192| 192.168.50.193| 192.168.50.254| 192.168.50.255

4. IP Address Assignment

- HO-PC1: 192.168.50.1
- HO-PC2: 192.168.50.62
- B1-PC1: 192.168.50.65
- B1-PC2: 192.168.50.126
- B2-PC1: 192.168.50.129
- B2-PC2: 192.168.50.190
- B3-PC1: 192.168.50.193
- B3-PC2: 192.168.50.254

Subnet Mask for all PCs: 255.255.255.192

Default Gateway: Leave blank.

5. Conclusion

Subnetting divides a large network into smaller networks. It helps improve network management, organization and security. Dividing the given network into four equal subnets provides 62 usable host addresses in each subnet.
