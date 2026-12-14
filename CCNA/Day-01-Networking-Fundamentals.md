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
10. Which command sends 10 ping requests in Windows?## 6. What is IDS?

**Full Form:** Intrusion Detection System.

**Definition:** IDS is a security system that monitors and analyzes network traffic or system activities to detect suspicious or malicious activities.

**Functions:**
1. Monitors network traffic.
2. Detects suspicious activities.
3. Generates security alerts.
4. Helps identify potential attacks.

**Important:** IDS detects and alerts, whereas IPS can detect and block threats.

## 7. What is a Switch?

**Definition:** A switch is a networking device used to connect multiple end devices within a Local Area Network (LAN).

**Functions:**
1. Connects computers, printers and servers.
2. Forwards frames using MAC addresses.
3. Reduces unnecessary traffic using MAC address learning.

## 8. What is a Layer 3 Switch?

**Definition:** A Layer 3 switch is a network device that performs both switching (Layer 2) and routing (Layer 3).

**Functions:**
1. Performs VLAN switching.
2. Supports inter-VLAN routing.
3. Routes traffic between different IP networks.

**Note:** NAT support depends on the switch model and platform. It is not a standard capability of every Layer 3 switch.

## 9. What is a Virtual Machine (VM)?

**Definition:** A Virtual Machine is a software-based computer that runs an operating system and applications using virtualized hardware resources.

**Example:** One physical server can run multiple virtual machines.

## 10. What is WLC?

**Full Form:** Wireless LAN Controller.

**Definition:** A WLC is a networking device that centrally manages and controls multiple wireless access points (APs).

**Functions:**
1. Manages multiple access points.
2. Controls wireless network settings.
3. Helps manage SSIDs and security policies.
4. Provides centralized wireless management.

**Examples of wireless networking vendors:**
- Cisco
- Aruba
- Meraki
- Ruckus

## 11. What is Network Topology?

**Definition:** Network topology is the physical or logical arrangement of network devices and their connections.

**Types:**
1. Bus Topology
2. Star Topology
3. Ring Topology
4. Mesh Topology
5. Hybrid Topology

## 12. What is Bandwidth?

**Definition:** Bandwidth is the maximum data-carrying capacity of a network connection per unit of time.

**Unit:** bps (bits per second).

Examples:
- Kbps – Kilobits per second
- Mbps – Megabits per second
- Gbps – Gigabits per second

## 13. What is Bitrate?

**Definition:** Bitrate is the actual number of bits transmitted per second.

**Unit:** bps (bits per second).

**Remember:**
- Bandwidth = Maximum capacity.
- Bitrate = Actual bits transmitted per second.

## 14. What is Availability?

**Definition:** Availability refers to the amount of time a network or system remains operational and accessible.

**Example:** A network that is available 99.9% of the time has high availability.

## 15. What is Redundancy?

**Definition:** Redundancy means having backup network devices or connections to maintain network operations if the primary device or connection fails.

**Example:** Two routers connected with a backup link.

## 16. What is Reliability?

**Definition:** Reliability is the ability of a network or device to operate correctly and consistently without failure.

**Example:** A network that works continuously without frequent downtime has high reliability.
