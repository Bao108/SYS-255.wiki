## Linux File Permissions 

### Users & Groups
Symbol | Meaning
-- | --
u | User / Owner
g | Group
o | Others
a | All

---
### Permission commands

Command | Purpose
--  | --
 chown | Change Owner
chmod |  Change Permissions (rwx): read, write, execute
chgrp   |  Change Group Ownership 
setfacl  | Give specific access (User or Group)
getfacl   | Verify access (User or Group)

---

# chown 

### User

```bash
sudo chown [username] [file]
```

### Group

```bash
sudo chown :[groupname] [file]
```

### User + Group Owner
```bash
sudo chown [username]:[group] [file]
```

---


# chmod 

Permission Number Chart
Number | Permissions | Symbol
-- | -- | --
0 | None | ---
1 | Execute | --x
2 | Write | -w-
3 | Write + Execute | -wx
4 | Read | r--
5 | Read + Execute | r-x
6 | Read + Write | rw-
7 | Read + Write + Execute | rwx

```text
chmod 640 [file]
      │││
      ││└── Others 
      │└─── Group 
      └──── User / Owner 
```

---

# chgrp 

```bash
sudo chgrp [group] [file]
```

---

# setfacl

### User & Group

```bash
setfacl -m u:[username]:--- [file]
```

```bash
setfacl -m g:[group]:--- [file]
```


symbols | permissions
-- | --
---  | none
r  |Read
w  | Write
x  | Execute
rw | Read + Write
rx | Read + Execute
rwx | Read + Write + Execute

---

# Remove ACL

### User & Group

```bash
setfacl -x u:[username] [file]
```

```bash
setfacl -x g:[group] [file]
```

---

# getfacl 

```bash
getfacl [file]
```

---
[Creating Users & Groups](https://github.com/Bao108/SYS-255/wiki/User-&-Group-setup)