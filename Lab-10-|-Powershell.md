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

##

