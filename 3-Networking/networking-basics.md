# Networking Fundamentals

## 1. Objective
To understand fundamental networking concepts, communication protocols, and network architecture used in cybersecurity.

## 2. OSI Model

The OSI model consists of seven layers:

| Layer | Name | Function |
|---|---|---|
| 7 | Application | Provides network services to applications. |
| 6 | Presentation | Handles data formatting and encryption. |
| 5 | Session | Establishes and manages communication sessions. |
| 4 | Transport | Provides end-to-end data delivery. |
| 3 | Network | Handles logical addressing and routing. |
| 2 | Data Link | Handles MAC addressing and frame delivery. |
| 1 | Physical | Transmits raw bits through physical media. |

## 3. TCP/IP Model

| Layer | Function |
|---|---|
| Application | Provides application-level network services. |
| Transport | Handles communication using TCP and UDP. |
| Internet | Handles IP addressing and routing. |
| Network Access | Handles physical transmission and local network communication. |

## 4. Common Network Protocols

| Protocol | Default Port | Description |
|---|---:|---|
| HTTP | 80 | Transfers web content. |
| HTTPS | 443 | Secures web communication using TLS. |
| FTP | 21 | Transfers files. |
| SSH | 22 | Provides secure remote access. |
| DNS | 53 | Resolves domain names into IP addresses. |
| SMTP | 25 | Transfers email between servers. |
| DHCP | 67/68 | Assigns IP configuration automatically. |
| Telnet | 23 | Provides unencrypted remote terminal access. |

## 5. IP Addressing

An IP address identifies a device on a network.

- IPv4: 32-bit addressing format.
- IPv6: 128-bit addressing format.
- Public IP: Used for communication over the internet.
- Private IP: Used within private networks.

### Private IPv4 Address Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

## 6. DNS

Domain Name System translates human-readable domain names into IP addresses.

Example: A DNS query resolves a domain such as example.com to its corresponding IP address.

## 7. HTTP and HTTPS

- HTTP transfers web data without transport encryption.
- HTTPS uses TLS to protect communication between clients and web servers.
- HTTPS provides confidentiality, integrity, and server authentication through certificates.

## 8. NAT

Network Address Translation allows private network devices to communicate with external networks using translated IP addresses.

Common types:
- Static NAT
- Dynamic NAT
- Port Address Translation (PAT)

## 9. Conclusion

Understanding networking fundamentals helps in identifying network traffic, analyzing communication protocols, and performing cybersecurity assessments.