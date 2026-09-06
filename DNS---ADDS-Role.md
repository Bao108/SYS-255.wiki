### ad01 Configuration
<img width="503" height="354" alt="image" src="https://github.com/user-attachments/assets/15c6c996-28c8-4dfa-bf25-a953abc79381" />
<img width="496" height="355" alt="image" src="https://github.com/user-attachments/assets/6c80c5f9-a9fa-41cb-be69-3a61f480ba20" />


```text
Select Active Directory Domain Services
```

---
### Post Deployment Configuration

<img width="484" height="363" alt="image" src="https://github.com/user-attachments/assets/be796142-d6cf-4aae-8023-465f5777e5eb" />

<img width="480" height="321" alt="image" src="https://github.com/user-attachments/assets/2db7d0f0-8c00-45e2-b47a-b25a96a8d35e" />


---
### DNS Manager 

<img width="792" height="410" alt="image" src="https://github.com/user-attachments/assets/6a3e13d6-933c-4518-a09e-dc4b08237f7e" />

```text 
Navigate to Properties (right click on your domain) -> Forwarders -> verify IP address of DNS and FQDN Server
---
note. the DNS server address will change to a loop-back address

```


---
### Foward Lookup Zone
<img width="359" height="340" alt="image" src="https://github.com/user-attachments/assets/503cdf25-2a68-4135-84f1-2b1a91fc4904" />

<img width="339" height="350" alt="image" src="https://github.com/user-attachments/assets/3a6a66bb-c2cd-41c0-bd8b-1a92bf0d9363" />

<img width="751" height="265" alt="image" src="https://github.com/user-attachments/assets/ddfd396f-4a43-4ee6-901f-e5c1378f86e9" />


```text
adding New Host (A or AAAA)
```
---

### Reverse Lookup Zones
<img width="260" height="45" alt="image" src="https://github.com/user-attachments/assets/36874e5d-7b59-4d32-9b08-dda794237891" />

<img width="493" height="389" alt="image" src="https://github.com/user-attachments/assets/c2fd9b6f-f395-4eee-8590-604af877fab6" />

<img width="492" height="390" alt="image" src="https://github.com/user-attachments/assets/6c122f0b-7814-4858-be14-158c5a43b96c" />

<img width="491" height="385" alt="image" src="https://github.com/user-attachments/assets/bd46dc6b-4581-4b3b-989d-21e79c8b8db3" />

<img width="743" height="100" alt="image" src="https://github.com/user-attachments/assets/98ab6827-33bf-45a0-ac8a-02a6dfab518e" />

```text
DNS Server IP Address: 10.0.5.5
Default Gateway: 10.0.5.2
```

-----

### Joining Domains

```text
IMPORTANT: Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.
```

<img width="366" height="427" alt="image" src="https://github.com/user-attachments/assets/cc871370-b8b3-46ff-80d3-65e361e90714" />

```text
Set wks01's DNS to 10.0.5.5 (ad01's address) gives you internet as well, since our DNS has those 2 new A and PTR records created 
```

### Computer Name/Domain Changes

```text
Settings -> Change Workgroup Name -> Change
```

<img width="874" height="649" alt="image" src="https://github.com/user-attachments/assets/cadbcd8d-746d-4529-a9f5-73823aabed4c" />


### Verify Computer added to Domain

```text
Active Directory Users and Computers -> domain -> Computers
```
<img width="539" height="190" alt="image" src="https://github.com/user-attachments/assets/d0eeea5c-e441-4c28-9778-e2eaa81a568b" />

