# Network Diagram 
---

Fix the diagram and add the upstream gateway: 10.0.17.2

<img width="964" height="642" alt="image" src="https://github.com/user-attachments/assets/9c6b3111-9fae-4116-94ec-c7bbd4d0a45b" />


---

## fw01 (Pfsense) 

```text
Purpose: Firewall
```


---


## wk01 (Win Client)

```text
Purpose: Just a client
```


### pfSense GUI 


```text
When setting up the pfSense wizard, scroll down to step 4 and for 
RFC1918 Networks: Uncheck "Block private networks from entering via WAN" and enter the WAN upstream gateway IP
```


```text
Navigate to Status -> Services -> DNS Resolver & Gateway Monitoring Daemon

Use the Refresh in Actions
```
<img width="1109" height="305" alt="image" src="https://github.com/user-attachments/assets/bd291537-a2ca-41aa-bb85-54fef227437c" />



---


## ad01 (Active Directory)

```text
Purpose: Deploying Domain Controller (AD DC)
```


---


## dhcp01 (Rocky Linux)


```text
Purpose: DHCP service 
```

---