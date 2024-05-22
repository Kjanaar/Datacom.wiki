Op de switch:

int gig1/0/1

no switchport

ip add 10.10.10.1 255.255.255.252

no shutdown

exit

router ospf 1

network 192.168.10.0 0.0.0.255 area 1

network 192.168.20.0 0.0.0.255 area 1

network 192.168.30.0 0.0.0.255 area 1

network 192.168.40.0 0.0.0.255 area 1

network 192.168.50.0 0.0.0.255 area 1

Op de router:

int gig0/0/1

ip add 10.10.10.2 255.255.255.252

no shutdown

Op de switch:

router ospf 1

network 10.10.10.0 0.0.0.3 area 1

Op de router:

router ospf 1

network 10.10.10.0 0.0.0.3 area 1