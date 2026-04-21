**WEEK 05 – Portfolio Entry**

**Aim**

To configure VLANs on a switch and enable inter-VLAN communication using a router.

**Activities Performed**

*   Created VLAN network with 4 hosts
*   Configured OpenvSwitch
*   Assigned VLAN IDs
*   Configured trunk port
*   Created router sub-interfaces

**Commands Used**

View switch:

ovs-vsctl show

Assign VLANs:

ovs-vsctl set port eth1 tag=10  
ovs-vsctl set port eth2 tag=10  
ovs-vsctl set port eth3 tag=20  
ovs-vsctl set port eth4 tag=20

Trunk port:

ovs-vsctl set port eth0 trunks=10,20

Router VLAN interface:

ip link add link eth0 name eth0.10 type vlan id 10  
ip address add 192.168.1.1/24 dev eth0.10

**Testing Results**

*   Same VLAN hosts could communicate
*   Different VLANs initially isolated
*   Router enabled inter-VLAN communication

**Reflection**

This week helped me understand VLAN segmentation and network isolation. I learned how VLANs improve security and network management. The concept of trunk ports and router sub-interfaces was particularly useful for real-world enterprise networks.