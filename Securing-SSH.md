### SSH file

```bash
sudo nano /etc/ssh/sshd_config
```

### Disabling root SSH access

```bash
Uncomment what you want to change, and always make a backup file
```
<img width="663" height="399" alt="image" src="https://github.com/user-attachments/assets/017560b5-cbd8-49ee-b268-b9658161546c" />


---

### Check for Root override file
<img width="465" height="37" alt="image" src="https://github.com/user-attachments/assets/c296cbd5-9822-4b3f-ae2d-2059063f01f8" />


remove the override file (_**01-permitrootlogin.conf**_)
```bash
sudo rm -f /etc/ssh/sshd_config.d/01-permitrootlogin.conf
```

```bash
sudo systemctl restart sshd
```
note. Restarting the sshd service will apply the changes made



---

### Verify
<img width="264" height="153" alt="image" src="https://github.com/user-attachments/assets/e787b373-55d8-4d67-ba1b-c8c4536c2e5b" />

```text
If you get access denied with the correct passwd then the root will not be able to SSH (this can also be done through PowerShell)
```

```bash
To view specifically SSH logs, use 'journalctl -u sshd' to query the service
```