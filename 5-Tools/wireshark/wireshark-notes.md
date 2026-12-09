# Wireshark – Network Packet Analysis

## Objective
To capture, inspect, and analyse network packets using Wireshark.

## Introduction
Wireshark is a network protocol analyser used to capture and examine network traffic. It helps identify communication patterns, troubleshoot network issues, and understand protocols.

## Practical Steps
1. Open Wireshark.
2. Select the active network interface.
3. Start packet capture.
4. Generate network traffic using commands such as `ping` or by opening a website.
5. Stop the capture and inspect the packets.

## Useful Display Filters

| Filter | Purpose |
|---|---|
| `icmp` | Display ICMP packets |
| `dns` | Display DNS traffic |
| `tcp` | Display TCP packets |
| `http` | Display HTTP traffic |
| `ip.addr == <target-IP>` | Filter traffic involving the target IP |
| `tcp.port == 80` | Display traffic on TCP port 80 |

## Packet Analysis
Important packet fields include:
- Source IP address
- Destination IP address
- Source and destination ports
- Protocol
- Packet length
- TCP flags

## Saving Evidence
Save the captured traffic using **File → Save As** in `.pcapng` format. Store relevant captures in `6-Evidences/pcap/`.

## Conclusion
Wireshark provides practical experience in packet capture, protocol analysis, and network troubleshooting.