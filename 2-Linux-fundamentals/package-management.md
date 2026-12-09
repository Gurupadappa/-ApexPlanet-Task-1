# Linux Package Management

## Objective
To understand package installation, updating, removal, and package information management in Kali Linux.

## 1. APT Commands

| Command | Description |
|---|---|
| `sudo apt update` | Updates the package repository information. |
| `sudo apt upgrade` | Upgrades installed packages. |
| `sudo apt install nmap` | Installs the Nmap package. |
| `sudo apt remove nmap` | Removes an installed package. |
| `sudo apt search wireshark` | Searches for a package. |
| `sudo apt autoremove` | Removes unnecessary dependencies. |

## 2. DPKG Commands

| Command | Description |
|---|---|
| `dpkg -l` | Lists installed packages. |
| `dpkg -s nmap` | Displays package information. |
| `dpkg -i package.deb` | Installs a local Debian package. |
| `dpkg -r package-name` | Removes an installed package. |

## 3. Practical Exercise

```bash
sudo apt update
apt search nmap
sudo apt install nmap
nmap --version
dpkg -s nmap
```

## Observation
APT is used to manage packages through configured repositories, while DPKG manages individual Debian package files and package information.

## Conclusion
Package management helps maintain Linux systems by installing software, updating applications, and managing dependencies.