# Indicators of Compromise (IOCs)

## Network Indicators
- Protocol: TCP
- Flag pattern: SYN packets without normal session establishment
- Behavior: Repeated probing across ports

## Behavioral Indicators
- Rapid connection attempts
- Reconnaissance pattern
- Port discovery behavior

## Assessment
The observed indicators are consistent with suspicious scanning activity. In a production setting, the source system and targeted ports should be reviewed further.