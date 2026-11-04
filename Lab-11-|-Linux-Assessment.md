# Web server (Rocky Linux)

```text
Blog01-ethan
```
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

(Automated with Bash) 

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
## Nginx

```bash
server {
    listen 80;
    server_name YOUR_SERVER_IP;

    location / {
        proxy_pass http://127.0.0.1:2368;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```
sudo nginx -t
sudo systemctl reload nginx
---
## SQL Server

```bash
#!/bin/bash

```


This command opens the MySQL command-line interface and asks for the root password

```text
sudo mysql -u root -p 
```

fix script to hardcode username instead of using ghostuser as default


---
##  Nodejs

```bash
...
```


---
## CMS (content management software | Ghost |) 

### Installation

cd /var/www/ghost

ghost doctor (checks for errors)

ghost install

use microsft edge