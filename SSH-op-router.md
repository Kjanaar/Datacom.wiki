hostname myRouter

ip domain name admin

crypto key generate rsa

	1024

enable password admin

username admin password admin

ip ssh version 2

line vty 0  15

transport input ssh

login local