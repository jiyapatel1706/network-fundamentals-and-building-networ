Day 3 – Switch and Router Configuration Basics

1. Introduction to VLANs

VLAN (Virtual Local Area Network) is a logical network created within a physical network. It divides a large network into smaller, separate networks.

VLANs help improve network security, performance, and management.

Types of VLAN Ports

* Access Port: Connects end devices such as computers and printers to a specific VLAN.
* Trunk Port: Carries traffic from multiple VLANs between network devices.

Advantages of VLANs

1. Improves network security.
2. Reduces unnecessary broadcast traffic.
3. Makes network management easier.
4. Separates different departments.
5. Improves network performance.

Example

In a hospital network:

* VLAN 10 – ODP Department
* VLAN 20 – Billing Department

Both departments can work on the same physical switch but remain logically separated.

2. Introduction to Static Routing

Static Routing is a routing method in which network routes are manually configured by a network administrator.

It tells a router how to forward data packets to reach a particular destination network.

How Static Routing Works

1. The administrator identifies the destination network.
2. A route is manually added to the router.
3. The router uses the configured route to forward packets.
4. Data reaches the destination through the specified path.

Advantages of Static Routing

1. Easy to configure in small networks.
2. Does not require routing protocols.
3. Provides control over network paths.
4. Uses fewer router resources.

Disadvantages of Static Routing

1. Routes must be configured manually.
2. Changes in network topology require manual updates.
3. Not suitable for large and complex networks.
4. Network administrators must maintain the routes.

3. VLAN vs Static Routing

VLAN	Static Routing
Divides a network into logical segments.	Connects different networks through manually configured routes.
Configured on switches.	Configured on routers.
Improves network segmentation.	Controls packet forwarding.

4. Conclusion

VLANs and Static Routing are important networking concepts. VLANs help divide a network into separate departments, while static routing allows routers to communicate between different networks using manually configured routes. Both are useful for building organized and manageable networks.
