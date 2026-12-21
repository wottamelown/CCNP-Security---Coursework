# CCNP-Security---Coursework

-- Firewall device --

<img width="1938" height="658" alt="image" src="https://github.com/user-attachments/assets/1ea451db-c95a-47d2-a915-741d132e2e0f" />

- A firewall's responsibility is to isolate the trusted network from the untrusted one.
- DMZ is demilitirized zone which has east-west traffic. means internal and external all users access it.
- 1st gen Cisco ASAs used to do packet filtering and was stateless: which means they were did not understood the network patterns. Like UDP they used to work. It did not care whether the packet was being received or not They were mostly L3/L4.
- 2nd gen Cisco ASAs were application aware. They used to properly maintain the sequence number for the packets. SRC DST IPs. etc etc.

- The stateless firewall, were unidirectional. Which means if we have configured an ACL " permit tcp 8.8.8.8 255.255.255.0 deny any 443 " which means any returning traffic we would have to manually give additional ACL for that. `

- Stateful firewall checks for existing connection, so it is automatically allowed. So there is less throughput on the firewall.

- Then we got the application layer firewall NGFW. Using these we could differentiate the Zoom traffic or Google meet traffic. So it used to work on L7 as well.

- Cisco ASA (Adaptive Security Appliance ) Stateful appliance However nowadays we dont use ASA much because it is still L4.

-- Deployment Steps -- 

<img width="600" height="800" alt="image" src="https://github.com/user-attachments/assets/b877c113-5869-4ef4-b547-e5bbab15bad4" />

-- First we will access the CLI and the use the following commands 

enable
configure terminal
hostname HQ-FW-P

! --- WAN toward HQ-EDGE ---
interface GigabitEthernet0/0
 nameif WAN
 security-level 0
 ip address 10.123.0.1 255.255.255.0
 no shutdown
exit

! --- DMZ ---
interface GigabitEthernet0/2
 nameif DMZ
 security-level 50
 ip address 10.200.200.1 255.255.255.0
 no shutdown
exit

! --- LAN trunk physical interface ---
interface GigabitEthernet0/3
 no shutdown
exit

! --- LAN subinterface VLAN 100 (CXO) ---
interface GigabitEthernet0/3.100
 vlan 100
 nameif LAN100
 security-level 100
 ip address 10.100.100.1 255.255.255.0
exit

! --- LAN subinterface VLAN 60 (IT) ---
interface GigabitEthernet0/3.60
 vlan 60
 nameif LAN60
 security-level 100
 ip address 10.60.60.1 255.255.255.0
exit

<img width="1598" height="788" alt="image" src="https://github.com/user-attachments/assets/141a22e8-d120-417f-bde5-c4747d1e3d1b" />

<img width="799" height="394" alt="image" src="https://github.com/user-attachments/assets/4ec10235-854e-4aea-b805-888af5b2adda" />

<img width="1248" height="754" alt="image" src="https://github.com/user-attachments/assets/b17f153e-466d-4627-8aec-36cbec6767a4" />

<img width="1436" height="754" alt="image" src="https://github.com/user-attachments/assets/c2f02205-1c03-4a41-8629-7f329719482c" />

-- Here the command to check the interface IP is " show int ip br " reversed to routers/switches. 

Now Here we will test the internet connectivity by conifguring Default DNS

<img width="1436" height="754" alt="image" src="https://github.com/user-attachments/assets/46c8de6a-88a1-4a2c-a872-e682b7cf8ed2" />

-- For the management-only interfaces, they can be used to manage the management interfaces only, not by data traffic. 

<img width="1436" height="754" alt="image" src="https://github.com/user-attachments/assets/2d713c7e-1af8-4fb8-a71d-6fc13d04dfa5" />







