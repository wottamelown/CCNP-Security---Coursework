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

<img width="1010" height="1716" alt="image" src="https://github.com/user-attachments/assets/b877c113-5869-4ef4-b547-e5bbab15bad4" />

-- First we will 

