# Indicators of Compromise (IOCs)

## Network Indicators
- Source IP: 192.168.239.128
- Destination IP: 45.33.32.156
- Protocol: TCP
- TCP Flag Pattern: SYN packets without completed handshake

## Behavioral Indicators
- Rapid connection attempts
- Multiple destination ports targeted
- Incomplete TCP sessions
- Reconnaissance scanning pattern

## Assessment
The observed indicators strongly suggest port scanning activity. In a real-world environment, the source host should be investigated further for potential malicious intent.