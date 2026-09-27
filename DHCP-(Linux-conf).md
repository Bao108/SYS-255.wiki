### Installing DHCP on Linux

```text
sudo dnf upgrade


sudo dnf update (before installing DHCP server)
```
<img width="219" height="27" alt="image" src="https://github.com/user-attachments/assets/6d217c09-da46-43d3-a821-4660f1569610" />

---

### DHCP file backup

<img width="459" height="25" alt="image" src="https://github.com/user-attachments/assets/e69e766e-2b9e-40f3-af64-f7e3ebac7d0b" />

---

#### DHCP.conf file + lease-time conf
<img width="335" height="162" alt="image" src="https://github.com/user-attachments/assets/4e9109c6-1186-414c-859b-c5f47bded20f" />

```bash
note. Verify lease-time configs: cat /var/lib/dhcpd/dhpcd.leases
```

---

### Enable dhcpd service

```bash
systemctl start dhcpd
```

```bash
systemctl status dhcpd
```

```bash
systemctl enable dhcpd
```

note. The DHCP server will not work until the [firewall](https://github.com/Bao108/SYS-255/wiki/Firewall-&-services) has added and enabled the service.
