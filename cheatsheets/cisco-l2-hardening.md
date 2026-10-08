# Cisco Layer 2 hardening

| Attack | Control |
| --- | --- |
| MAC flooding / CAM exhaustion | Port security (max MACs) |
| MAC spoofing | Port security (sticky or static MACs) |
| ARP poisoning | Dynamic ARP Inspection (needs DHCP snooping bindings) |
| Rogue DHCP server | DHCP snooping (trust only the real server port) |
| DHCP starvation | DHCP snooping rate limit + port security |
| IP spoofing on access port | IP Source Guard |
| Rogue switch / STP attack | BPDU Guard on edge ports |

## Config
```
! Port security
interface Gi1/0/10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky

! DHCP snooping + DAI + IP Source Guard
ip dhcp snooping
ip dhcp snooping vlan 20
ip arp inspection vlan 20
interface Gi1/0/1
 ip dhcp snooping trust
 ip arp inspection trust
interface Gi1/0/10
 ip dhcp snooping limit rate 15
 ip verify source

! BPDU Guard on edge ports
interface Gi1/0/10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## Verify
```
show port-security interface Gi1/0/10
show ip dhcp snooping binding
show ip arp inspection statistics vlan 20
show ip verify source
show interfaces status err-disabled
```
A configured command shows intent. Counters, logs and a test show it works.
