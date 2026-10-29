Over my braincells

notes:

login: ssh bandit0@bandit.labs.overthewire.org -p 2220

passwd | right click to paste |

---

bandit1: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR (used cat -A ./- ) | system mistakes - for a flag/option  |

---

bandit2: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB (used cat -A "./--spaces in this filename--")

---
 
bandit3: 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME (used du -a; cat ./...Hiding-From-You)

---

bandit4: xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq  (used file ./file* | cat ./file07)

---
bandit5: 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG (used find -size 1033c; cd mybehere07 | ls -al | cat .file2)

---
bandit6: pXa26xhMWaC2SvDotA4r9EgZkulOeSBW (used ls -al |file ./*; find -size 33c -group bandit6 -user bandit7 | cat ./var/lib/dpkg/info/bandit7.password )

---
bandit7: Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3 (used grep -e "millionth"; strings -d)

---
bandit8: VR1ljMayciFxbnUokuQmJFw6QC9VKtub (used sort data.txt | uniq -u)

---
bandit9: EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl (used strings data.txt | grep "=")

---
bandit10: B0s2khmbT9u0geKuOoVGW3JZKhndE3BG (used base64 -d data.txt)

---
bandit11: pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro (used  echo "Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA" | tr 'A-Za-z' 'N-ZA-Mn-za-m')

---
bandit12: GROozWPO8QyN0mGrjUkID0WCYkZiQxrN (used cp data.txt /tmp/e1 | xxd -r data.txt data2.txt | file data2.txt | mv data2.txt data2.bin.gz | 
gunzip data2.bin.gz | mv data2.bin data2.bin.bz2 | bunzip2 data2.bin.bz2 | mv data4.bin data5.bin.tar | tar -xf data5.bin.tar )

---
bandit13: qQYQiHOBPR8zR61qxYqX45quvihF2uzk (used | chmod 600 sshkey.private | scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private ./tmp/e2 | )
 
                                                 chmod 600 /tmp/e2  | ssh -i /tmp/e2 bandit14@bandit.labs.overthewire.org -p 2220 | cat /etc/bandit_pass bandit14
    
---
bandit14: aaWecNkG4FhxJQxz07uiwzVP6bJiYS65  (used ssh -i /tmp/e2 bandit14@bandit.labs.overthewire.org -p 2220 | cat /etc/bandit_pass/bandit14 | nc localhost 30000)

---
bandit15: pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7 (used cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet)

---
bandit16: kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V (used nmap -sV -p 31000-32000 localhost | cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet | nano bandit17.key |chmod 600 bandit17.key |ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220 | cat /etc/bandit_pass/bandit17)

---
bandit17:  pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2 (used diff --normal passwords.old passwords.new)

---
bandit18: OQxXZjELndr90zuhOTDYBEomI0SZITXI (used ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme)

---
bandit19: KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI (used ls -l | ./bandit20-do cat /etc/bandit_pass/bandit20)

---
bandit20: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA (used cat /etc/bandit_pass/bandit20 | nc -l -p 41234 | ./suconnect 3333)

---
bandit21: bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY