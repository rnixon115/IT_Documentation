# DHCP
DHCP removes redundant work for sysadmin or network administrator by allocating IP addresses to clients on a network. On a network, a client needs a logial address to be able to view the web, ultilize some application, and services. There is four steps to ensuring that clients can obtain an IP address from a DHCP server. 

### Step 1: DHCP Discover
**DHCP DISCOVER:** When a computer requests for an IPv4 address by broadcasting out a message on a network, hoping DHCP server will respond.

### Step 2: DHCP Offer
**DHCP Offer:** The DHCP server uses the MAC address of the client (The MAC address name is resolve by ARP) and sends back an IPv4 address, subnet, and gateway to the client. 