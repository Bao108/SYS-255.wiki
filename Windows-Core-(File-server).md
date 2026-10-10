
## Setup

```text
Add a user (adm) to Windows Core, Static Network Configs, Change PC name, Join Domain 

Make sure Date & Time on all systems are the same
```
<img width="767" height="496" alt="image" src="https://github.com/user-attachments/assets/a264bd72-ab63-45a5-abb5-9ea837c0d436" />

---


```text
Add the FS IP address PTR (Pointers) to the Reverse and Forward DNS lookup zones before continuing | DNS | on Active Directory
```

```powershell
Configure-SMremoting.exe -Enable
```

---

### Add Roles & Features

```text
Add Feature For FS
```

<img width="550" height="481" alt="image" src="https://github.com/user-attachments/assets/6bf5a9a5-a7fb-45e8-a681-9ef005d36560" />

<img width="492" height="258" alt="image" src="https://github.com/user-attachments/assets/fa9d5630-7d46-4b8f-9f5d-c78f13751ee9" />

---
## Create OUs

<img width="544" height="394" alt="image" src="https://github.com/user-attachments/assets/6b35b0c6-2bc9-47cb-84e2-1c6a39ab92b8" />

---

```text
Add Roles to FS from All Servers
```

<img width="684" height="402" alt="image" src="https://github.com/user-attachments/assets/1e25e834-7995-42ed-92df-c15f430685c6" />


<img width="541" height="509" alt="image" src="https://github.com/user-attachments/assets/92df2f06-d488-496d-a35d-1cc0423c7fc1" />


----

## Windows Core Firewall

```powershell
netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
```


<img width="792" height="137" alt="image" src="https://github.com/user-attachments/assets/deec1bd3-32e0-4a3c-8e3a-42ed49a8e766" />


----

## Server Manager File & Storage Services
<img width="614" height="260" alt="image" src="https://github.com/user-attachments/assets/236b9fe6-4efa-48e8-8394-a50198323a59" />

<img width="617" height="351" alt="image" src="https://github.com/user-attachments/assets/01498be3-a5a0-4750-962c-d5635f6182fa" />

---

## Server Manager New Share
<img width="826" height="422" alt="image" src="https://github.com/user-attachments/assets/39d54cd6-de23-4691-bbd4-4272d32244f7" />

<img width="654" height="428" alt="image" src="https://github.com/user-attachments/assets/93381c0d-44cc-45ad-b03e-b8ff7b1e201f" />


<img width="679" height="560" alt="image" src="https://github.com/user-attachments/assets/64d53708-7f84-4403-832f-9b2b447c6461" />

<img width="544" height="363" alt="image" src="https://github.com/user-attachments/assets/dba4e289-f096-48fe-b2a5-41be3c1435a9" />

<img width="678" height="282" alt="image" src="https://github.com/user-attachments/assets/e422b2e1-e316-43a2-ae3d-66a6f2a30b18" />

---

## GPO Map a specific letter to a drive

<img width="631" height="584" alt="image" src="https://github.com/user-attachments/assets/08a3a326-a57a-4222-a4cc-318943be8eb8" />


<img width="800" height="107" alt="image" src="https://github.com/user-attachments/assets/8662a202-623e-40b4-bc24-840488f5ff01" />


----

### Verify on Wks

```text
gpresult /scope user
```

<img width="479" height="352" alt="image" src="https://github.com/user-attachments/assets/544ccccc-824f-4f12-b93a-b6a96287ea6c" />

<img width="481" height="221" alt="image" src="https://github.com/user-attachments/assets/e9b9692c-1d23-4cab-89d5-0c3d4cfcfafb" />

```text
note. Use echo "[text]" > \\netshare server name\directory\file in dir

This test permissions
```