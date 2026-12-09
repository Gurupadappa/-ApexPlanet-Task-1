# Netcat – Network Communication

## Objective
To understand basic TCP communication and test network connectivity using Netcat.

## Introduction
Netcat (`nc`) is a networking utility used to establish TCP or UDP connections, test open ports, and exchange data between systems.

## Useful Commands

| Command | Purpose |
|---|---|
| `nc -h` | Display help information |
| `nc -vz <target-IP> 80` | Test connectivity to TCP port 80 |
| `nc -lvnp 4444` | Start a TCP listener on port 4444 |
| `nc <Kali-IP> 4444` | Connect to the listener |
| `nc -zv <target-IP> 1-100` | Check a range of TCP ports |

## Practical Lab – TCP Communication

**On the listener system:**

```bash
nc -lvnp 4444
```

**On the client system:**

```bash
nc <Kali-IP> 4444
```

Replace `<Kali-IP>` with the listener system's IP address. Type a message on either side and observe the communication.

Press `Ctrl + C` to stop the listener.

## Observations
Record:
- Listener IP address
- Client IP address
- Port number
- Connection status
- Messages exchanged

## Security Note
Perform connectivity tests only within the authorised lab environment.

## Conclusion
Netcat helps understand TCP connections, port availability, and basic client-server communication.