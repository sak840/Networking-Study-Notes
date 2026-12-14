# CCNA Day 1 - Networking Fundamentals

## 1. What is a Network?
When two or more devices are connected together to communicate and share information, it is called a network.

Example: Two computers connected through a switch.

## 2. What is Networking?
Networking is the process of connecting devices to share data, resources and information.

## 3. What is Ping?
Ping is a network troubleshooting utility used to check connectivity between two devices.

- Ping uses ICMP (Internet Control Message Protocol).
- It checks whether a destination is reachable.
- It helps identify packet loss and response time.

### Ping Commands (Windows)
- ping 192.168.1.1 - Check connectivity.
- ping -n 10 192.168.1.1 - Send 10 requests.
- ping -t 192.168.1.1 - Continuous ping.
- ping -a 192.168.1.1 - Resolve IP to hostname.

## 4. What is Firewall?
A firewall is a network security device that monitors and controls incoming and outgoing traffic based on predefined security policies.

Functions:
1. Blocks unauthorized traffic.
2. Allows authorized traffic.
3. Creates security policies.
4. Controls network traffic.

Examples: FortiGate, Palo Alto, Cisco ASA.

## 5. What is IPS?
IPS stands for Intrusion Prevention System.

IPS monitors network traffic, detects malicious activities and automatically blocks potential attacks.

Functions:
1. Detects malicious traffic.
2. Prevents network attacks.
3. Blocks suspicious connections.
4. Protects against known exploits.

## 6. Firewall vs IPS

| Firewall | IPS |
|---|---|
| Controls network traffic | Detects malicious activities |
| Uses security policies | Uses signatures and behavior analysis |
| Allows or denies traffic | Detects and prevents attacks |

## 7. Practical Commands
```cmd
ipconfig
ping 127.0.0.1
ping 8.8.8.8
ping -n 10 8.8.8.8
ping -t 8.8.8.8
tracert 8.8.8.8
```

## 8. Interview Questions
1. What is a network?
2. What is networking?
3. What is ping?
4. Which protocol does ping use?
5. What is ICMP?
6. What is a firewall?
7. What is IPS?
8. Difference between firewall and IPS?
9. What is continuous ping?
10. Which command sends 10 ping requests in Windows?
