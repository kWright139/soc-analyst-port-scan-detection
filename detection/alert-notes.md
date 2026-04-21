# Detection Notes

## Tool Used
Wireshark

## Detection Method
Traffic was captured live and filtered to isolate SYN packets associated with a TCP SYN scan.

## Filter Strategy
The display filter used for review will focus on SYN packets associated with new connection attempts.

## Analyst Insight
A burst of SYN packets across multiple ports is a strong indicator of reconnaissance activity and is commonly associated with Nmap scanning.