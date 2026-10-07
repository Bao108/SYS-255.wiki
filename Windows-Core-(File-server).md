Start-Process powershell -Credential (Get-Credential)


netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

Configure-SMremoting.exe -Enable