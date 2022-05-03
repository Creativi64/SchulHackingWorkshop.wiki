Welcome to the SchulHackingWorkshop wiki!

Nach [c't](https://www.heise.de/select/ct/2022/2/2132311063039540370)

VM [Mr. Robo VM](https://www.vulnhub.com/entry/mr-robot-1,151/)

c't Informationen [hier](https://www.heise.de/select/ct/2022/2/softlinks/ym6g?wt_mc=pred.red.ct.ct022022.148.softlink.softlink)

Kali Linux VM [hier](https://www.kali.org/get-kali/#kali-virtual-machines) 

VMs in VirtualBox importieren 

Netzwert Nutzung auf intern für beide VMs setzen

DHCP Server von Vbox für internes netz aktivieren

```powershell
cmd C:\Program Files\Oracle\VirtualBox\VBoxManage.exe dhcpserver add --network=intnet --server-ip=10.10.1.1 --lower-ip=10.10.1.2 --upper-ip=10.10.1.20 --netmask=255.255.255.0 --enable
```

mit `ip address` ip vergabe kontrollieren

Tastatur Layout auf DE ändern

Sprache auf deutsch ändern

`sudo localectl set-locale LANG=de_DE.UTF-8`


