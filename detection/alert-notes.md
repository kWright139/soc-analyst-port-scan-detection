# Detection Notes

## Tool Used
Wireshark

## Detection Method
Live packet capture with display filter targeting SYN packets:

tcp.flags.syn == 1 && tcp.flags.ack == 0

## Key Indicators
- Burst of SYN packets
- Multiple destination ports
- No full TCP handshake completion

## Analyst Insight
This pattern is a strong indicator of a TCP SYN scan. In a production SOC, this activity would likely trigger alerts in IDS/IPS systems such as Suricata.

## Recommendation
Monitor and correlate similar activity across multiple hosts to identify potential scanning campaigns.