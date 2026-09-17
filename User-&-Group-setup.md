## Adding Users (Linux)

```bash
sudo useradd [user]
```

### Sequential Command Chaining (;) for Adding Users
```bash
sudo useradd -m [username]; sudo useradd -m [username]; sudo useradd -m [username]
```

### Passwd for user

```bash
sudo passwd [user]
```

### Creating Groups
```bash
sudo groupadd group_name
```

### Adding user to Groups

```bash
sudo usermod -aG [group-name] [user]

```
note. sudo users (admin) on rocky linux are called **wheel**


### Verify User in Group
```bash
id [user]

```

### SU (switch user)

```bash
sudo -i -u [user]
```

### View User accounts

```bash
sudo cat /etc/passwd
```
note. All user accounts are listed in the /etc/passwd directory


[Users & Groups File permissions](https://github.com/Bao108/SYS-255/wiki/Linux-File-Permissions)