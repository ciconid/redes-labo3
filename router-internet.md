root@router-internet:/etc/systemd/network# cat eth0.network
[Match]
Name=eth0

[Network]
Address=172.17.0.2/30

[Route]
Destination=172.0.0.0/8
Gateway=172.17.0.1

[RoutingPolicyRule]
IncomingInterface=eth0
Table=101
Priority=100

[Route]
Table=101
Destination=0.0.0.0/0
Gateway=172.17.0.1

---

root@router-internet:/etc/systemd/network# cat eth1.network
[Match]
Name=eth1

[Network]
Address=172.18.0.2/30

[Route]
Destination=172.0.0.0/8
Gateway=172.18.0.1

[RoutingPolicyRule]
IncomingInterface=eth1  --------> From=172.18.0.2  
Table=102
Priority=100

[Route]
Table=102
Destination=0.0.0.0/0
Gateway=172.18.0.1

---

root@router-internet:/etc/systemd/network# cat eth2.network
[Match]
Name=eth2

[Network]
DHCP=true

[DHCPv4]
UseDomains=true
UseMTU=true

[DHCP]
ClientIdentifier=mac