# Lessons Learned

## What Went Well
- Successfully generated and captured SYN scan traffic
- Identified reconnaissance behavior using packet filtering
- Analyzed TCP flags to determine scan type

## Challenges
- Ensuring correct filter usage in Wireshark
- Distinguishing scanning behavior from normal traffic

## Improvements
- Introduce a dedicated target VM for more controlled testing
- Expand analysis to include response packets (SYN-ACK vs RST)
- Compare different Nmap scan types

## Takeaway
Understanding TCP flag behavior is critical for detecting reconnaissance activity. This project reinforced how packet-level analysis can reveal early-stage attack patterns.