Once changes are applied in nmtui

-  nmcli connection reload

```text
This allows the connection to restart if you change the ip address and it doesn't show the change after ip addr command 
```

---

## Apache Installation

- 

---
### Firewall rules

<img width="525" height="82" alt="image" src="https://github.com/user-attachments/assets/3f329323-57d3-4ec2-a928-802afaac63f7" />

```text
firewall-cmd --add-port=80/tcp --permanent
```

```text
firewall-cmd --add-port=443/tcp --permanent
```

```text
firewall-cmd --reload
```

These firewall rules allow for HTTP and HTTPS ports to be added and allowed --permanently so when the system reboots, it doesn't need to be applied again. Use systemctl to start, enable, and view the status of the service.

---
### Domain Joining Linux (realm)

<img width="804" height="289" alt="image" src="https://github.com/user-attachments/assets/9c0cb174-2ad6-4964-8183-8dc9f78e0445" />

```text
Make sure the necessary dependencies are installed to allow realm to work
```

- sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd

- realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL

- realm list (Verify the computer domain joined successfully)
