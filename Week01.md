**WEEK 01 – Portfolio Entry**

**Aim**

To understand the unit requirements, set up necessary tools, and perform basic configuration using GNS3.

**Activities Performed**

*   Reviewed unit profile and assessment requirements
*   Installed:
    *   VirtualBox
    *   GNS3
*   Created GitHub repository:  
    studentID-COIT20261-2026T1
*   Created first Markdown portfolio file

**GNS3 Task**

*   Created project: GNS3-Intro-<12317046 >
*   Added Linux host
*   Configured static IP

**Commands Used**

nano /etc/network/interfaces

Configured:

auto eth0

iface eth0 inet static

address 10.10.1.1

netmask 255.255.255.0

up sysctl net.ipv4.ip\_forward=0

Check IP:

ip address show

**Testing Results**

*   Node started successfully
*   IP address correctly assigned
*   Console output verified configuration

**Reflection**

This week helped me understand the basic setup of networking tools and GitHub workflow. I learned how to configure static IP addresses manually in Linux and understood the importance of disabling IP forwarding for hosts. I also gained initial exposure to GNS3 interface and project creation. This forms a strong foundation for future networking tasks.