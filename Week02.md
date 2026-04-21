**WEEK 02 – Portfolio Entry**

**Aim**

To configure static IP addresses using multiple methods and test network connectivity using ping.

**Activities Performed**

*   Created LAN with 4 hosts + switch
*   Used three IP configuration methods:
    1.  GNS3 GUI
    2.  /etc/network/interfaces
    3.  ip command

**Commands Used**

Static IP via file:

nano /etc/network/interfaces

ifdown eth0

ifup eth0

**Temporary IP:**

ip address add 10.1.1.4/24 dev eth0

**Check IP:**

ip address show

**Ping tests:**

ping 10.1.1.2

ping -c 5 10.1.1.3

ping -c 3 -s 80 10.1.1.4

**Testing Results**

*   All hosts assigned IPs successfully
*   Ping between hosts successful
*   Incorrect IP ping showed packet loss

**Reflection**

This week improved my understanding of IP configuration methods and their differences. I learned that the /etc/network/interfaces method is persistent, while the ip command is temporary. The ping tool helped me understand RTT, packet loss, and connectivity testing. This is essential for diagnosing real-world network issues.