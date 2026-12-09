# Linux Networking Commands

## Objective
To practice Linux commands used for network configuration, connectivity testing, and troubleshooting.

## 1. Network Interface Commands

| Command | Description |
|---|---|
| `ip addr` | Displays IP addresses and network interfaces. |
| `ip -br addr` | Displays a brief interface summary. |
| `ip link` | Displays network interface status. |
| `ip route` | Displays routing table information. |
| `ifconfig` | Displays interface configuration. |
| `hostname -I` | Displays assigned IP addresses. |

## 2. Connectivity Testing

| Command | Description |
|---|---|
| `ping -c 4 192.168.56.102` | Sends four ICMP packets to a target. |
| `traceroute example.com` | Displays the route to a destination. |
| `tracepath example.com` | Traces the network path. |

## 3. Network Connection Monitoring

| Command | Description |
|---|---|
| `ss -tuln` | Displays listening TCP and UDP ports. |
| `ss -ant` | Displays TCP socket information. |
| `netstat -tuln` | Displays listening network ports. |
| `ip neigh` | Displays the neighbor/ARP table. |

## 4. DNS Commands

| Command | Description |
|---|---|
| `nslookup example.com` | Queries DNS records. |
| `dig example.com` | Retrieves DNS information. |
| `host example.com` | Performs DNS lookup. |

## 5. Practical Exercises

### Check IP Configuration

```bash
ip -br addr
```

### Check Routing Information

```bash
ip route
```

### Test Connectivity

```bash
ping -c 4 127.0.0.1
```

### Check Listening Ports

```bash
ss -tuln
```

### Perform DNS Lookup

```bash
nslookup example.com
```

## Conclusion

Linux networking commands help administrators and security professionals inspect network configurations, test connectivity, and troubleshoot communication issues.