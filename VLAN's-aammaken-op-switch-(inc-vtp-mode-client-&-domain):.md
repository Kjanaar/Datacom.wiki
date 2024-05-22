vlan 10

int range fa0/1-4

switchport mode access

switchport access vlan 10

exit

vlan 20

int range fa0/5-9

switchport mode access

switchport access vlan 20

exit

vlan 30

int range fa0/10-14

switchport mode access

switchport access vlan 30

exit

vlan 40

int range fa0/15-19

switchport mode access

switchport access vlan 40

exit

vlan 50

int range fa0/20-24

switchport mode access

switchport access vlan 50

exit

vtp mode client

vtp domain Geslaagd
