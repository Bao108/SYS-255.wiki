Start-Process powershell -Credential (Get-Credential)


netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

Configure-SMremoting.exe -Enable


<img width="679" height="560" alt="image" src="https://github.com/user-attachments/assets/64d53708-7f84-4403-832f-9b2b447c6461" />


<img width="654" height="428" alt="image" src="https://github.com/user-attachments/assets/93381c0d-44cc-45ad-b03e-b8ff7b1e201f" />

<img width="544" height="363" alt="image" src="https://github.com/user-attachments/assets/dba4e289-f096-48fe-b2a5-41be3c1435a9" />



----

# GPO portion

<img width="631" height="584" alt="image" src="https://github.com/user-attachments/assets/08a3a326-a57a-4222-a4cc-318943be8eb8" />


<img width="481" height="221" alt="image" src="https://github.com/user-attachments/assets/e9b9692c-1d23-4cab-89d5-0c3d4cfcfafb" />

<img width="800" height="107" alt="image" src="https://github.com/user-attachments/assets/8662a202-623e-40b4-bc24-840488f5ff01" />



<img width="479" height="352" alt="image" src="https://github.com/user-attachments/assets/544ccccc-824f-4f12-b93a-b6a96287ea6c" />

```text
gpresult /scope user
```

