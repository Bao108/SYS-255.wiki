# Web server (Rocky Linux)

```text
Blog01-ethan
```

## Client URL 

**curl**

```text
used to transfer data to or from a network server
```

---

```text
Internet connection is required; also use chmod +x
with the files for execute permissions
```

---

Github syntax


```bash
curl -L -O https://raw.githubusercontent.com/Bao108/SYS-255/refs/heads/main/[file]
```
---

if the file is in a **folder** within github than the folder gets appended to the file path

```text
curl -L -O https://raw.githubusercontent.com/Bao108/SYS-255/refs/heads/main/[folder]/[filename]
```

---

## Creating User (Bash script)

```bash
#!/bin/bash

# creating user  and password

read -p "enter a username (user will be added to wheel group):  " NEWUSER
read -p "enter a passwd:  "   PASSWD
read -p "switch to user when done (Y)? " su

# command to create user

sudo useradd "$NEWUSER"


# group

sudo usermod -aG wheel "$NEWUSER"



# command to create passwd

echo "$NEWUSER:$PASSWD" | sudo chpasswd


echo "The account $NEWUSER and password has been made."


# Switch user

if [ "$su" = "Y" ]; then
        sudo -i -u "$NEWUSER"
fi
```

---
## Network Configs

**Physical** network
```text
Hardware -> add -> network device -> LAN (bridged)
```
---

**nmtui** (network config GUI)

[Script for nmtui](https://github.com/Bao108/SYS-255/blob/main/network.sh)

<img width="534" height="300" alt="image" src="https://github.com/user-attachments/assets/a90bed31-a93c-46d5-9036-acdcf985f2dd" />

```text
address: x.x.x.x/x  (ex. 10.0.5.10/24)
```

```text
Default Gateway: 10.0.5.2
```

```text
DNS Servers: 10.0.5.6
```

```text
Search Domains: ethan.local
```

```text
In the DNS Manager on the Windows server, configure the IP address in DNS lookup zones
```
[Forward Lookup Zones PTR](https://github.com/Bao108/SYS-255/wiki/Foward-Lookup-Zone)

[Reverse Lookup Zones PTR](https://github.com/Bao108/SYS-255/wiki/Reverse-Lookup-Zones)

---
## Domain Joining 

[domain](https://github.com/Bao108/SYS-255/blob/main/domain.sh) 

```bash

#!/bin/bash

# Install AD packages

sudo dnf clean all

sudo dnf makecache 

sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir adcli sssd  

# Start time synchronization
sudo systemctl enable --now chronyd

# Ask for domain information
read -p "Enter your domain: " DOMAIN
DOMAIN="${DOMAIN^^}"
read -p "Enter your AD username: " ADUSER

# Discover the domain 
sudo realm discover "$DOMAIN"

# Join the domain
sudo realm join --user="$ADUSER" "$DOMAIN"

# Check domain membership
realm list

echo "Domain join process completed!"
```

---
## CMS (content management software | Grav |) 

### Installation 

[Grav Script](https://github.com/Bao108/SYS-255/tree/main/CMD)

```text
Script includes firewall allow rules, HTTP, PHP, & Grav install
```

- logging in as admin http://[IP Address]/admin

- email to use ethan@ethan.local

**Note.** Any web browser can be used, but don't recommend Internet Explorer.