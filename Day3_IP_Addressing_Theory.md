Day 3: Introduction to IP Addressing

1. What is IP Addressing?

IP stands for Internet Protocol.

An IP address is a unique logical address assigned to a device on a network. It helps devices identify and communicate with each other.

Examples:

- Computers
- Smartphones
- Printers
- Servers

2. IPv4 (Internet Protocol Version 4)

IPv4 is the fourth version of the Internet Protocol. It uses a 32-bit address divided into four parts called octets.

Example: 192.168.1.10

Features of IPv4:

1. Uses 32-bit addressing.
2. Written in decimal format.
3. Contains four octets separated by dots.
4. Supports approximately 4.3 billion unique addresses.
5. Commonly used in computer networks.

3. IPv6 (Internet Protocol Version 6)

IPv6 is the newer version of the Internet Protocol. It was developed to provide a much larger address space.

Example: 2001:db8::1

Features of IPv6:

1. Uses 128-bit addressing.
2. Written in hexadecimal format.
3. Contains eight groups separated by colons.
4. Provides a very large number of IP addresses.
5. Supports automatic address configuration.

4. Difference Between IPv4 and IPv6

IPv4| IPv6
Uses 32-bit addresses.| Uses 128-bit addresses.
Written in decimal format.| Written in hexadecimal format.
Uses dots as separators.| Uses colons as separators.
Example: 192.168.1.1| Example: 2001:db8::1
Smaller address space.| Much larger address space.
Supports broadcast.| Does not use broadcast.
NAT is commonly used.| Designed to support end-to-end addressing.

5. What is Subnetting?

Subnetting is the process of dividing a large network into smaller networks called subnets.

Benefits of Subnetting:

1. Improves network management.
2. Reduces network traffic.
3. Improves network organization.
4. Helps use IP addresses efficiently.
5. Provides better network security through segmentation.

6. What is a Subnet Mask?

A subnet mask is used to identify the network portion and host portion of an IPv4 address.

Example: 255.255.255.0

In this example:

- Network portion: First three octets.
- Host portion: Last octet.

7. What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR is a method of representing IP addresses and their network prefixes.

It uses a slash followed by a number to show the network prefix length.

Example: 192.168.1.0/24

Here:

- IP Address: 192.168.1.0
- Prefix Length: 24
- Subnet Mask: 255.255.255.0

8. Important Subnetting Formulas

Number of Host Bits:

Host bits = 32 − Prefix Length

Usable Hosts:

Usable Hosts = 2^(Host Bits) − 2

For a /24 network:

- Host bits = 32 − 24 = 8
- Total addresses = 2^8 = 256
- Usable hosts = 256 − 2 = 254

9. Importance of IP Addressing

1. Identifies devices on a network.
2. Allows communication between devices.
3. Helps routers forward data.
4. Supports network management.
5. Helps organize large networks into smaller subnets.

10. Conclusion

IP addressing is an important part of computer networking. IPv4 and IPv6 help identify devices and allow communication. Subnetting, CIDR, and subnet masks help divide and manage networks efficiently.
