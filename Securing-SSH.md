### SSH file access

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


remove the override file
```bash
sudo rm -f /etc/ssh/sshd_config.d/01-permitrootlogin.conf
```

```bash
sudo systemctl restart sshd
```
note. Restarting the sshd service will apply the changes made



---

### Verify
