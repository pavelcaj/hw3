#1 Задание 
```
┌──(kali㉿vbox)-[~]
└─$ ps aux --sort=-%cpu > processes.txt 2>/dev/null
                                                                                                
┌──(kali㉿vbox)-[~]
└─$ nano processes.txt

USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
kali        6415  300  0.0   9540  4528 pts/0    R+   14:28   0:00 ps aux --sort=-%cpu
kali        6251  8.8  0.2 957428 68792 ?        Sl   14:28   0:00 /usr/bin/qterminal
kali        6295  4.1  0.0  10376  6604 pts/0    Ss   14:28   0:00 /usr/bin/zsh
kali        6277  1.9  0.0 484984 21796 ?        Ssl  14:28   0:00 /usr/libexec/xdg-desktop-por>

┌──(kali㉿vbox)-[~]
└─$ pss aux --sort=-%cpu > processes.txt        
Команда «pss» не найдена, но есть 19 похожих.

```
#2 задание
```
┌──(kali㉿vbox)-[~]
└─$ ps -u $USER -o pid,comm,%cpu,%mem,time --sort=-%cpu | head -n 11 | tee top10.txt        
    PID COMMAND         %CPU %MEM     TIME
   9150 ps               200  0.0 00:00:00
   6251 qterminal        0.8  0.2 00:00:02
   6295 zsh              0.7  0.0 00:00:02
   1484 xfwm4            0.6  0.4 00:00:04
   1646 wrapper-2.0      0.4  0.0 00:00:03
   1644 wrapper-2.0      0.4  0.3 00:00:03
   1569 xfdesktop        0.3  0.1 00:00:02
   1574 wrapper-2.0      0.2  0.1 00:00:02
   2209 blueman-applet   0.2  0.1 00:00:01
   1552 xfce4-panel      0.2  0.1 00:00:01
                                                                                                
┌──(kali㉿vbox)-[~]
└─$ ps -u $USER -o pid,comm,%cpu --sort=-%cpu | head -n 11 | tee top10.txt
    PID COMMAND         %CPU
   6251 qterminal        0.7
   6295 zsh              0.6
   1484 xfwm4            0.6
   1646 wrapper-2.0      0.4
   1644 wrapper-2.0      0.4
   1569 xfdesktop        0.3
   1574 wrapper-2.0      0.2
   2209 blueman-applet   0.2
   1552 xfce4-panel      0.1
   1414 VBoxClient       0.1

```
#3 задание 
```
┌──(kali㉿vbox)-[~]
└─$ nmap -p 22,80,443 -sV -O scanme.nmap.org                                                   
Starting Nmap 7.98 ( https://nmap.org ) at 2026-04-02 14:43 +0300
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.088s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f

PORT    STATE    SERVICE VERSION
22/tcp  open     ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
80/tcp  open     http    Apache httpd 2.4.7 ((Ubuntu))
443/tcp filtered https
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: bridge|VoIP adapter|general purpose
Running (JUST GUESSING): Oracle Virtualbox (98%), Slirp (98%), AT&T embedded (95%), QEMU (94%)
OS CPE: cpe:/o:oracle:virtualbox cpe:/a:danny_gasparovski:slirp cpe:/a:qemu:qemu
Aggressive OS guesses: Oracle Virtualbox Slirp NAT bridge (98%), AT&T BGW210 voice gateway (95%), QEMU user mode network gateway (94%)
No exact OS matches for host (test conditions non-ideal).
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 18.14 seconds
┌──(kali㉿vbox)-[~]
└─$ nmap -p 1-1000 scanme.nmap.org        
Starting Nmap 7.98 ( https://nmap.org ) at 2026-04-02 14:45 +0300
Stats: 0:08:58 elapsed; 0 hosts completed (1 up), 1 undergoing SYN Stealth Scan
SYN Stealth Scan Timing: About 67.62% done; ETC: 14:58 (0:04:18 remaining)
┌──(kali㉿vbox)-[~]
└─$ nmap -p 1-100 scanme.nmap.org 
Starting Nmap 7.98 ( https://nmap.org ) at 2026-04-02 14:55 +0300
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.031s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 98 filtered tcp ports (no-response)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 3.04 seconds
┌──(kali㉿vbox)-[~]
└─$ nmap -p 21,22,80,443 scanme.nmap.org
Starting Nmap 7.98 ( https://nmap.org ) at 2026-04-02 14:56 +0300
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.041s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f

PORT    STATE    SERVICE
21/tcp  filtered ftp
22/tcp  open     ssh
80/tcp  open     http
443/tcp filtered https

Nmap done: 1 IP address (1 host up) scanned in 1.70 seconds
                                                                                                
┌──(kali㉿vbox)-[~]
└─$ nmap -p 1-100 -oG - scanme.nmap.org 
# Nmap 7.98 scan initiated Thu Apr  2 14:57:17 2026 as: /usr/lib/nmap/nmap --privileged -p 1-100 -oG - scanme.nmap.org
Host: 45.33.32.156 (scanme.nmap.org)    Status: Up
Host: 45.33.32.156 (scanme.nmap.org)    Ports: 22/open/tcp//ssh///, 80/open/tcp//http///       Ignored State: filtered (98)
# Nmap done at Thu Apr  2 14:57:20 2026 -- 1 IP address (1 host up) scanned in 2.93 seconds

```
