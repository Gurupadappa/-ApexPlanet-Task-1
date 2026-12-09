# Nmap – Network Scanning

## Objective
To identify active hosts, open ports, and running services in an authorised lab environment.

## Introduction
Nmap (Network Mapper) is a network discovery and security auditing tool used to examine hosts and services on a network.

## Useful Commands

| Command | Purpose |
|---|---|
| `nmap -sn <network-range>` | Discover active hosts |
| `nmap <target-IP>` | Scan common ports |
| `nmap -sV <target-IP>` | Identify service versions |
| `nmap -O <target-IP>` | Attempt operating system detection |
| `nmap -p 1-1000 <target-IP>` | Scan ports 1–1000 |
| `nmap -A <target-IP>` | Perform an aggressive scan |

## Practical Lab
Replace `<target-IP>` with the Metasploitable2 IP address.

```bash
ip -br addr
ping <target-IP>
nmap -sn <network-range>
nmap <target-IP>
nmap -sV <target-IP>
```

## Observations
Record the following from the scan:
- Target IP address
- Host availability
- Open ports
- Detected services
- Service versions

## Security Note
Perform scans only against systems you own or have explicit permission to test. These exercises are intended for the isolated Kali and Metasploitable2 lab.

## Conclusion
Nmap helps understand network discovery, port scanning, and service enumeration.