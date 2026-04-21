# SOC Analyst Simulation: Port Scan Detection

## Overview
This project simulates a SOC analyst identifying and analyzing suspicious reconnaissance behavior in a controlled lab environment. An Nmap SYN scan was generated and captured in Wireshark, then reviewed to identify scanning patterns and suspicious packet behavior.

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
A TCP SYN scan was generated using Nmap. Wireshark was used to capture the traffic and isolate SYN packets associated with scanning behavior. The packet pattern was then reviewed to assess whether the behavior was consistent with reconnaissance activity.

## Skills Demonstrated
- Live packet capture
- Wireshark filtering
- TCP flag analysis
- Reconnaissance identification
- Packet-level investigation
- Security documentation

## Key Findings
- Activity observed: TCP SYN port scan
- Tool used: Nmap
- Detection method: Wireshark packet capture and TCP flag filtering
- Outcome: Traffic pattern was consistent with reconnaissance behavior

## Project Structure
```text
soc-analyst-port-scan-detection/
├── README.md
├── scenario/
├── investigation/
├── evidence/
│   └── screenshots/
├── detection/
└── lessons-learned.md


### `scenario/scenario-description.md`

```md
# Scenario Description

## Objective
Simulate suspicious reconnaissance activity and analyze it from a SOC analyst perspective using packet capture and protocol filtering.

## Environment
- Platform: VMware Workstation Pro
- Operating System: Kali Linux
- Tooling:
  - Wireshark
  - Nmap

## Activity Performed
A TCP SYN scan will be generated using Nmap and captured in Wireshark for analysis.

## Analyst Goal
- Capture suspicious traffic
- Filter SYN packets
- Identify scanning patterns
- Document evidence of reconnaissance behavior