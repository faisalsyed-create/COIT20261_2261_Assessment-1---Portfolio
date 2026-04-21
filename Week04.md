**WEEK 04 – Portfolio Entry**

**Aim**

To understand routing tables and dynamic routing using OSPF.

**Activities Performed**

*   Created multi-subnet network
*   Configured router and hosts
*   Enabled IP forwarding
*   Viewed routing tables

**Commands Used**

ip route show  
sysctl net.ipv4.ip\_forward

Enable forwarding:

sysctl net.ipv4.ip\_forward=1

Ping:

ping <192.168.0.2>

OSPF commands:

show ip ospf neighbor  
show ip ospf route  
show ip route

Traceroute:

traceroute <192.168.0.1>

**Testing Results**

*   Routing tables correctly displayed
*   Successful ping across subnets
*   Traceroute showed path
*   After link failure → path changed automatically

**Reflection**

This week introduced routing concepts and how routers forward packets between networks. I learned how to interpret routing tables and understood how OSPF dynamically adapts to network changes. This is a critical concept in real-world networking, especially for large-scale systems.