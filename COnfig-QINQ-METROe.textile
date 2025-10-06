GPON00-3#sho running-config interface gpon-onu_1/4/7:1
Building configuration…
interface gpon-onu_1/4/7:1
tcont 3 name METro profile UP-20M
gemport 3 name METRO tcont 3
gemport 3 traffic-limit downstream DOWN-20M
service-port 3 vport 3 other-all tls-vlan 2735

GPON00#sho onu running config gpon-onu_1/4/7:1
pon-onu-mng gpon-onu_1/4/7:1
service METRO gemport 3
vlan port eth_0/3 mode transparent

