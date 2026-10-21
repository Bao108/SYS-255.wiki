### nmtui

```text
In the terminal, type nmtui (it's a networking config GUI)
```
<img width="189" height="197" alt="image" src="https://github.com/user-attachments/assets/0791cd51-f193-44e2-a4fa-674264c23e04" />

<img width="620" height="198" alt="image" src="https://github.com/user-attachments/assets/b0ca71a3-bb92-43df-bb3b-58eb46375113" />

---
### Hostname config
<img width="492" height="292" alt="Screenshot 2026-09-07 201535" src="https://github.com/user-attachments/assets/6d7adbb0-2261-4b52-a3ef-d528ad6f740d" />


---
### IPv4 config + Domain Search
<img width="541" height="693" alt="Screenshot 2026-09-07 201136" src="https://github.com/user-attachments/assets/153638ba-5866-4fa3-ae04-bea62b731892" />


```text
Apply Changes:

sudo systemctl restart NetworkManager
```
or

```text
nmcli connection reload

```

This allows the connection to restart if you change the ip address and it doesn't show the change after ip addr command 
