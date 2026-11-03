## Domain Joining Linux (realm)


<img width="804" height="289" alt="image" src="https://github.com/user-attachments/assets/9c0cb174-2ad6-4964-8183-8dc9f78e0445" />

**Make sure the necessary dependencies are installed to allow realm to work**


```text
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
```
---

(Joining AD)
```text 
sudo yum install -y realmd sssd adcli samba-common oddjob
```
---

```text
realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL
```
---

```text
realm list
```

(Verify the computer domain joined successfully)
