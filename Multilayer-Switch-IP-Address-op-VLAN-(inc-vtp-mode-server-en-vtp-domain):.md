vlan 10

exit

int vlan 10

no shutdown

ip address 192.168.10.1 255.255.255.0

exit

vlan 20

exit

int vlan 20

no shutdown

ip address 192.168.20.1 255.255.255.0

exit

vlan 30

exit

int vlan 30

no shutdown

ip address 192.168.30.1 255.255.255.0

exit

vlan 40

exit

int vlan 40

no shutdown

ip address 192.168.40.1 255.255.255.0

exit

vlan 50

exit

int vlan 50

no shutdown

ip address 192.168.50.1 255.255.255.0

exit

vtp domain Geslaagd

vtp mode server