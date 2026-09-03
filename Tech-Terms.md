### Source: https://www.cloudflare.com/learning/dns/dns-server-types/
---

DNS Resolver: Translates website names into IP addresses
```text
ex. nslookup [website]
Will give you Name and IP address 
```

DNS registrar: Allows you to buy or rent website addresses if available
```text
Purpose: Keeps records of registered domains
```

Root Name Server: Top of the DNS hierarchy that directs website traffic queries to the correct TLD
```text
Purpose: Reads website extension to give direction
ex. .com, .org, .gov, .edu, etc
```


TLD Name Server (Top-Level Domain Name Server): **Manages domain extensions** to help find the correct address by _pointing_ your network to the site's name server (Authoritative Name Server)


Authoritative Name Server: **Stores the original DNS records** for a specific domain name



<img width="776" height="587" alt="image" src="https://github.com/user-attachments/assets/c7cd5026-3236-4841-893e-c010139f826a" />
<img width="642" height="504" alt="image" src="https://github.com/user-attachments/assets/1d7a8a91-cc99-4fdf-a113-f331e248082b" />



<img width="1694" height="878" alt="image" src="https://github.com/user-attachments/assets/8ce47349-e08a-451e-87dd-4dc54dcd3926" />

### DNS - Record Types

A - Address Record used to **resolve** a **name** to an **IPv4 address** (most common record)

CNAME - Canonical Name Record to **alias** one name to another

AAAA - Address Record used to resolve a name to an IPv6 address 

PTR -  A pointer that uses reverse DNS lookup (maps IP address back to Domain name)

MX (Mail Exchange) - Records for used for emails

NS (Name Server) record - Provides the name of the Authoritative server within a domain

SRV - A resource record that specifies hostname and port number for specific services.

SOA (Start of Authority) - Records administrative information about DNS zones


