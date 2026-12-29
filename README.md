# Company network designs

Two company networks I designed and built in Cisco Packet Tracer.

## 1. Three-floor network

![Three-floor network diagram](diagrams/three-floor-network.png)

- Eight departments and a server room, planned for 176 devices
- One switch and one router per floor, with a VLAN for each department
- OSPF between the three routers, so routes update by themselves if the network changes
- Web and email servers in the server room

VLSM was used to match each subnet to the size of its department:

| Department | Devices | Subnet |
|---|---|---|
| Marketing | 15 | 192.168.40.0/27 |
| Software development | 21 | 192.168.40.32/27 |
| Admin | 9 | 192.168.40.64/28 |
| Research | 27 | 192.168.40.80/27 |
| HR | 12 | 192.168.40.112/28 |
| Cyber security | 55 | 192.168.40.128/26 |
| Finance | 20 | 192.168.40.192/27 |
| IT | 10 | 192.168.40.224/28 |
| Server room | 7 | 192.168.40.240/28 |

## 2. Three-department network with access control

![Three-department network diagram](diagrams/three-department-network.png)

Open `three-department-network.pkt` in Cisco Packet Tracer to try it.

- One router handles routing between VLANs
- A DHCP server gives addresses to the three departments
- Access control lists (ACLs) limit which departments can start connections to each other

| From | Blocked from reaching |
|---|---|
| Consulting | Software and IT |
| Software | IT |
| IT | Nothing |

I tested each rule by pinging between departments, checking that blocked traffic failed and allowed traffic got through. I also used simulation mode to follow a TCP handshake and an email sent over SMTP.

The passwords in the file are only for this simulated network.
