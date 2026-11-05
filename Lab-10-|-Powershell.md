# Powershell Scripts


## Alias 

```text
Aliases let you name commands differently while still executing them.
The benefit of this is that it allows commands not to be easily guessable,
since it's not their default name.
```

<img width="402" height="287" alt="image" src="https://github.com/user-attachments/assets/fc431aed-bb39-4803-bf61-01c9bfcad9ec" />

```text
I made the command shorter by using d as short for directory, 
taking the place of the ls command (certain Linux commands are in PowerShell)
```

---

## Execute Scripts

```text
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned 
```

This command allows .ps1 scripts to be executed. 
<img width="753" height="109" alt="image" src="https://github.com/user-attachments/assets/459e4503-0435-4b27-a5cb-a699bafc33d9" />

---

## Ping Script

```text
Ping each server in the list one time (ping -n [number])
```

<img width="784" height="533" alt="image" src="https://github.com/user-attachments/assets/087b7526-caca-43ad-b749-f8f7705f3bf3" />

---

## DNS response Type script

```text
Two parameters: the DNS response Type and a file with a list of hosts.
```

<img width="824" height="537" alt="image" src="https://github.com/user-attachments/assets/8395907b-d6dc-4626-95c2-e3ae99e6e696" />

---

## PSSession

```
This acts like SSH almost
It allows me to remotely
use computers like the ones in my AD
```

<img width="578" height="325" alt="image" src="https://github.com/user-attachments/assets/f602c73a-e61a-4407-a31d-831a373e65f3" />

---

## Invoke command & Script Block

```text
Invoke

Used to run commands or scripts on local or remote computers. 
It allows you to execute tasks across multiple machines.
Remember to use it outside of remote PSSessions
```

```text
Script Block

A collection of statements or expressions that can be used as a single unit. The collection of statements can be enclosed in braces ({}) like a list (array).
```
<img width="642" height="96" alt="image" src="https://github.com/user-attachments/assets/2ff8d7ab-bea6-4add-b25f-07fc6971bec3" />

---

## User & Group Join Script

```
Read-Host: prompts the user

Write-Host: prints what's written

Get-[Command] prints details
```

---

## PS-Remoting & Firewall

```
Troubleshooting
```
- Use a startup script to allow admin access to use PowerShell as admin

- Everything is case-sensitive 

- Enable & Set Firewall rule (wks02)

<img width="636" height="27" alt="image" src="https://github.com/user-attachments/assets/9156e9b9-dedc-4693-8ffe-12f7ca5eb4f3" />

---

- WinRM runs on -p 5985 by default

- Test connection from Windows server to workstation


<img width="484" height="146" alt="image" src="https://github.com/user-attachments/assets/1ab49db9-8f4a-43e1-92a0-0bf8f3900d6e" />


<img width="502" height="24" alt="image" src="https://github.com/user-attachments/assets/0889ecaf-915a-4eff-a39a-aade6a5b280f" />
