<img width="780" height="652" alt="Screenshot 2026-08-27 181901" src="https://github.com/user-attachments/assets/6bfcff4c-dc5d-4d54-948c-3a53ae27026e" />

```bash
System Wizard: General Information
Hostname: fw1-[name]
Domain: [name].local
Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
```

### Troubleshooting DNS with Pfsense
<img width="1078" height="395" alt="Screenshot 2026-08-27 183011" src="https://github.com/user-attachments/assets/acd0aefd-9c20-4c43-8979-b0da703a2f76" />

```test
Naivgate to `status` -> `services`
Reload DNS cache with 'DNS resolver'
```