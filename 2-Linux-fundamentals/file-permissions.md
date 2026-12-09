# Linux File Permissions

## Objective
To understand Linux file permissions and manage access to files and directories using chmod and chown.

## 1. Permission Types

| Permission | Symbol | Numeric Value | Description |
|---|---|---:|---|
| Read | r | 4 | Allows reading a file. |
| Write | w | 2 | Allows modifying a file. |
| Execute | x | 1 | Allows executing a file. |

## 2. Permission Categories

- User (u): Owner of the file.
- Group (g): Users belonging to the file's group.
- Others (o): All other users.

## 3. Permission Commands

| Command | Description |
|---|---|
| `ls -l` | Displays file permissions. |
| `chmod 755 file.sh` | Gives owner full permissions and others read and execute permissions. |
| `chmod 644 file.txt` | Gives owner read/write and others read permission. |
| `chmod 600 file.txt` | Gives owner read/write permission only. |
| `chmod +x script.sh` | Adds execute permission. |
| `chown user file.txt` | Changes file ownership. |
| `chmod u+w file.txt` | Adds write permission for the owner. |

## 4. Practical Exercise

```bash
mkdir permission_lab
cd permission_lab
touch test.txt
ls -l
chmod 644 test.txt
ls -l
chmod 600 test.txt
ls -l
```

## Observation
The ls -l command displays file permissions. Changing permissions using chmod modifies the access rights assigned to the file owner, group, and others.

## Conclusion
Linux file permissions help control access to system resources and improve system security.