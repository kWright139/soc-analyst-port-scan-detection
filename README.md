# SOC Analyst Simulation: Port Scan Detection

## Overview

This project demonstrates network traffic analysis using Wireshark in a controlled lab environment. A TCP SYN scan was performed using Nmap, and the resulting traffic was captured and analyzed to identify reconnaissance behavior at the packet level.

## Tools Used
- Kali Linux
- Wireshark
- Nmap
- VMware Workstation Pro

## Lab Environment
- Platform: VMware Workstation Pro
- System: Kali Linux VM
- Network Mode: NAT

## Scenario Summary
A TCP SYN scan was initiated using Nmap against an external host (`scanme.nmap.org`). Wireshark was used to capture network traffic and apply filters to isolate SYN packets associated with scanning activity.

## Skills Demonstrated
- Packet capture and analysis
- TCP flag inspection
- Identification of reconnaissance activity
- Wireshark filtering techniques
- Network behavior analysis
- Security-focused documentation

## Key Findings

- Source IP: 192.168.239.128
- Destination IP: 45.33.32.156 (scanme.nmap.org)
- Activity: TCP SYN scan (reconnaissance)
- Protocols Observed: TCP, ARP
- Detection Method: Wireshark packet capture and filtering
- Conclusion: Traffic indicates active port scanning behavior consistent with reconnaissance techniques

## Analysis

### TCP SYN Scan Detection
A SYN scan was performed using Nmap to identify open ports on a target system. Using the Wireshark filter:

tcp.flags.syn == 1 && tcp.flags.ack == 0

multiple outbound SYN packets were observed without completing the TCP handshake. This behavior is consistent with reconnaissance scanning, where the attacker probes ports without establishing full connections.

### Packet Inspection
Detailed packet analysis revealed:
- Ethernet frame structure
- IPv4 addressing (source and destination)
- TCP header fields including SYN flags

This confirms that the traffic originates from the attacker system and is targeting external services.

### ARP Traffic
ARP packets were observed in the capture, showing broadcast communication used for MAC address resolution within the local network. These packets are normal but provide context for baseline network behavior.

## Project Structure
soc-analyst-port-scan-detection/
├── README.md
├── scenario/
├── investigation/
├── evidence/
│ └── screenshots/
├── detection/
└── lessons-learned.md

## Screenshots

### SYN Scan Detection
![SYN Scan](evidence/screenshots/syn-scan.png)

### Packet Details
![Packet Details](evidence/screenshots/packet-details.png)

### Mixed Traffic
![Mixed Traffic](evidence/screenshots/mixed-traffic.png)

### ARP Traffic
![ARP Traffic](evidence/screenshots/arp-traffic.png)

## Conclusion
The observed traffic demonstrates classic reconnaissance behavior through a TCP SYN scan. This type of activity is commonly used by attackers to identify open ports before exploitation. Early detection of such patterns is critical in a SOC environment to prevent further stages of an attack.

---