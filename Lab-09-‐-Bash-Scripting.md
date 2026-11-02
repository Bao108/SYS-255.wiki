# [BASH](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)


The [Path Environment Variable](https://linuxconfig.org/linux-path-environment-variable) is very important.  It tells your Bash interpreter which directories to scan for applications that match your command.

<img width="514" height="110" alt="image" src="https://github.com/user-attachments/assets/04216683-ba33-41b4-9fc1-d60e3e250348" />

---

## Environment Variables (env)

System-wide key-value pairs inherited by child processes and applications to determine their configuration settings. Stay for any background scripts, programs, or commands you launch from that terminal

<img width="310" height="697" alt="image" src="https://github.com/user-attachments/assets/38ad18d6-4c9e-4435-bd87-c5792e1bd070" />

---
## AWK

Command-line tool used for processing and analyzing text files, organized primarily by rows and columns.

| Variable | Description |
|----------|-------------|
| `$0` | Represents the entire line. |
| `$1` | Represents the first column. |
| `$2` | Represents the second column (and so on). |
| `NR` | The current line number (Number of Records). |
| `NF` | The total number of columns in the current line (Number of Fields). |

```text
ex. 
```

The UGparse.sh script displays the specific content in the /etc/passwd directory using $1, $3, $4, $6, $7 because of the formatting of the information given in /etc/passwd is in a specific order and I’m only taking certain sections to be outputted.

<img width="796" height="230" alt="image" src="https://github.com/user-attachments/assets/3621269f-5fdf-4b5d-a4f8-1ce0e0b28fb8" />

```text
ex.2
```

Changed the Psweeper.sh script to have $1 as a placeholder for the network's CIDR (network address), and the $p is used for the variable changing in range of the sequence from 1 to 10 when pinged. 


<img width="789" height="328" alt="image" src="https://github.com/user-attachments/assets/8e9a2690-e9bb-458d-9960-1b7525eea757" />



---

## Brace expansion

```bash
sudo dnf install tree
```

or

```bash
sudo yum install <package_name>
```

<img width="791" height="244" alt="image" src="https://github.com/user-attachments/assets/cedbdd3f-6e79-44ad-bac8-b771ad761963" />

---


## Network ICMP script

Network script (Psweeper) will only display packets that are being received (grep “1 received. This condition (for loop)is set to ping the host on the 192.168.4.0/24 network only to find successful packets.

<img width="683" height="447" alt="image" src="https://github.com/user-attachments/assets/9e3a4c4f-cae1-4098-ac9d-de8c64dd07cb" />

---

## DNS script (nsookup)

nslookup script a condition using a sequence with a range from 1 to 254 for a specific network 10.0.5.0/24 using the hostname of the computers with the command dig +short -x to provide less information on an reverse dns lookup. If statement confirms if its true (-n acts as a boolean) then if true it formats by pointing IP address to hostname within ethan.local

<img width="580" height="437" alt="image" src="https://github.com/user-attachments/assets/8b0ddcfc-94ae-4b69-8267-b31734bbee5f" />

---
## Interactive script (nmap)

[Read](https://linuxize.com/post/bash-read/)



[Additional 'Read' resource](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_08_02.html)

Nmap user interactive script named netmap prompts the user to enter any flag of their choosing and then prompts for the IP address to scan. Shows the user, once the options are input, that the scan has processed the options and outputs the information from the quick scan using “nmap -F 10.0.5.0/24”

<img width="800" height="286" alt="image" src="https://github.com/user-attachments/assets/2de20ddf-4a68-490c-bea6-8aa03d443658" />

<img width="802" height="443" alt="image" src="https://github.com/user-attachments/assets/e083a9de-360d-4e2e-95c1-46b2fcaadd93" />




