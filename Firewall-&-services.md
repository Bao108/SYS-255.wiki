# Allowing Services 


<img width="793" height="405" alt="image" src="https://github.com/user-attachments/assets/76ef57d0-8c46-4719-8b26-45f2338dc112" />

### Add dhcp service

```bash
firewall-cmd --add-service=dhcp --permanent 
---

note. Adding the --permanent flag allows the change to be enabled even when the system is rebooted
```

---

### Apply Changes

```bash
firewall-cmd --reload
```



---

```bash
firewall-cmd --list-all
```
<img width="327" height="197" alt="image" src="https://github.com/user-attachments/assets/83e91748-ad1e-4f6d-9f1e-0efa1ab36f0d" />

```text
note. If there is a network issue, check the nmtui GUI or the dhcpd.conf file


sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

sudo pkill dhcpd

sudo systemctl start dhcpd
```
[ntmui GUI](https://github.com/Bao108/SYS-255/wiki/Rocky-%E2%80%90-Network-configs-(nmtui))


[dhcp.conf](https://github.com/Bao108/SYS-255/wiki/DHCP-(Linux-conf))