-  nmcli connection reload

<img width="525" height="82" alt="image" src="https://github.com/user-attachments/assets/3f329323-57d3-4ec2-a928-802afaac63f7" />


<img width="804" height="289" alt="image" src="https://github.com/user-attachments/assets/9c0cb174-2ad6-4964-8183-8dc9f78e0445" />

- sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
-realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL



firewall-cmd --add-port=80/tcp --permanent


firewall-cmd --add-port=443/tcp --permanent


firewall-cmd --reload