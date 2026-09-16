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


