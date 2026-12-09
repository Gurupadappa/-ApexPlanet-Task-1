# IP Addressing and Subnetting

## 1. Objective
To understand IPv4 addressing, subnet masks, CIDR notation, and basic subnet calculations.

## 2. IPv4 Address Structure

An IPv4 address consists of 32 bits divided into four octets.

Example:

192.168.1.10

Each octet contains 8 bits.

## 3. Subnet Mask

A subnet mask separates the network portion from the host portion of an IP address.

Example:

- IP Address: 192.168.1.10
- Subnet Mask: 255.255.255.0
- CIDR: /24
- Network Address: 192.168.1.0
- Broadcast Address: 192.168.1.255
- Usable Host Range: 192.168.1.1 – 192.168.1.254
- Usable Hosts: 254

## 4. Common CIDR Values

| CIDR | Subnet Mask | Usable Hosts |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |

## 5. Subnetting Example

Given:

- Network: 192.168.1.0/26
- Subnet Mask: 255.255.255.192
- Total Addresses: 64
- Network Address: 192.168.1.0
- First Usable Address: 192.168.1.1
- Last Usable Address: 192.168.1.62
- Broadcast Address: 192.168.1.63
- Usable Hosts: 62

## 6. Subnetting Formula

For a conventional IPv4 subnet:

Total addresses = 2^(number of host bits)

Usable hosts = Total addresses - 2

The two reserved addresses are the network address and broadcast address, except for special cases such as /31 and /32.

## 7. Conclusion

Subnetting divides networks into smaller logical networks, improves address management, and supports efficient network design and administration.