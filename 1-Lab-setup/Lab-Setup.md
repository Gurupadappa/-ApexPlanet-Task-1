# Virtual Cybersecurity Lab Setup

## Objective
To establish an isolated virtual environment for performing cybersecurity experiments and learning security testing techniques.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Network | Host-Only Network |

## Lab Architecture

The lab consists of two virtual machines:

- **Kali Linux:** Used as the attacker machine for network scanning, packet analysis, and security testing.
- **Metasploitable 2:** An intentionally vulnerable Linux machine used as the target for authorized security experiments.

## Network Configuration

- Kali Linux: NAT and Host-Only adapters.
- Metasploitable 2: Host-Only adapter.
- Host-Only networking enables communication between the virtual machines within an isolated environment.

## Network Verification Commands

| Command | Description |
|---|---|
| `ip -br addr` | Displays network interfaces and IP addresses. |
| `ip route` | Displays routing information. |
| `ifconfig` | Displays network interface configuration. |
| `ping <target-IP>` | Tests connectivity between virtual machines. |

## Security Considerations

- Keep Metasploitable 2 isolated from public networks.
- Perform security testing only within the authorized lab.
- Do not use real credentials or sensitive information.

## Conclusion

A virtual cybersecurity laboratory was configured using VirtualBox, Kali Linux, and Metasploitable 2 to support practical learning in networking and cybersecurity.