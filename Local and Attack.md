# How to Local Reconnaissance and Attack Surface Map

arp-scan -l --localnet 
Interface: eth0, type: EN10MB, MAC: 00:0c:29:61:4c:ee, IPv4: 192.168.230.169
Starting arp-scan 1.10.0 with 256 hosts (https://github.com/royhills/arp-scan)
192.168.230.1	00:50:56:c0:00:08	VMware, Inc.
192.168.230.2	00:50:56:f5:64:58	VMware, Inc.
192.168.230.167	00:0c:29:ac:da:b5	VMware, Inc.
192.168.230.254	00:50:56:ed:1c:83	VMware, Inc.

4 packets received by filter, 0 packets dropped by kernel
Ending arp-scan 1.10.0: 256 hosts scanned in 4.798 seconds (53.36 hosts/sec). 4 responded

arp-scan 192.168.230.0/24 
Interface: eth0, type: EN10MB, MAC: 00:0c:29:61:4c:ee, IPv4: 192.168.230.169
Starting arp-scan 1.10.0 with 256 hosts (https://github.com/royhills/arp-scan)
192.168.230.1	00:50:56:c0:00:08	VMware, Inc.
192.168.230.2	00:50:56:f5:64:58	VMware, Inc.
192.168.230.167	00:0c:29:ac:da:b5	VMware, Inc.
192.168.230.254	00:50:56:ed:1c:83	VMware, Inc.

19 packets received by filter, 0 packets dropped by kernel
Ending arp-scan 1.10.0: 256 hosts scanned in 2.036 seconds (125.74 hosts/sec). 4 responded

netdiscover -r 192.168.230.0/24 -p
Currently scanning: (passive)   |   Screen View: Unique Hosts                                                                                                         
                                                                                                                                                                       
 170 Captured ARP Req/Rep packets, from 4 hosts.   Total size: 10200                                                                                                   
 _____________________________________________________________________________
   IP            At MAC Address     Count     Len  MAC Vendor / Hostname      
 -----------------------------------------------------------------------------
 192.168.230.2   00:50:56:f5:64:58     11     660  VMware, Inc.                                                                                                        
 192.168.230.1   00:50:56:c0:00:08    147    8820  VMware, Inc.                                                                                                        
 192.168.230.167 00:0c:29:ac:da:b5      9     540  VMware, Inc.                                                                                                        
 192.168.230.254 00:50:56:ed:1c:83      3     180  VMware, Inc.                                                                                                        

mkdir -p recon
sudo nmap -sn -PR -PE -PS22,80,443,445,3389 192.168.230.0/24 -oA recon/alive
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 16:08 +0530
Nmap scan report for 192.168.230.1
Host is up (0.00024s latency).
MAC Address: 00:50:56:C0:00:08 (VMware)
Nmap scan report for 192.168.230.2
Host is up (0.00022s latency).
MAC Address: 00:50:56:F5:64:58 (VMware)
Nmap scan report for 192.168.230.167
Host is up (0.00025s latency).
MAC Address: 00:0C:29:AC:DA:B5 (VMware)
Nmap scan report for 192.168.230.254
Host is up (0.00040s latency).
MAC Address: 00:50:56:ED:1C:83 (VMware)
Nmap scan report for 192.168.230.169
Host is up.
Nmap done: 256 IP addresses (5 hosts up) scanned in 3.04 seconds

nmap -sV -sC -p- --open 192.168.230.167 -oA recon/nmap_full
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 16:13 +0530
Nmap scan report for 192.168.230.167
Host is up (0.00063s latency).
Not shown: 65511 filtered tcp ports (no-response)
Some closed ports may be reported as filtered due to --defeat-rst-ratelimit
PORT      STATE SERVICE       VERSION
21/tcp    open  ftp           Microsoft ftpd
| ftp-syst: 
|_  SYST: Windows_NT
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
53/tcp    open  domain        Simple DNS Plus
80/tcp    open  http          Microsoft IIS httpd 10.0
|_http-title: Social Media - Sign In / Register
|_http-server-header: Microsoft-IIS/10.0
88/tcp    open  kerberos-sec  Microsoft Windows Kerberos (server time: 2026-12-28 10:44:38Z)
135/tcp   open  msrpc?
139/tcp   open  netbios-ssn?
389/tcp   open  ldap          Microsoft Windows Active Directory LDAP (Domain: jaimik.com, Site: Default-First-Site-Name)
445/tcp   open  microsoft-ds?
464/tcp   open  kpasswd5?
593/tcp   open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
636/tcp   open  tcpwrapped
3268/tcp  open  ldap          Microsoft Windows Active Directory LDAP (Domain: jaimik.com, Site: Default-First-Site-Name)
3269/tcp  open  tcpwrapped
5985/tcp  open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
9389/tcp  open  mc-nmf        .NET Message Framing
49664/tcp open  unknown
49667/tcp open  unknown
49669/tcp open  ncacn_http    Microsoft Windows RPC over HTTP 1.0
58713/tcp open  unknown
58716/tcp open  unknown
58729/tcp open  unknown
58730/tcp open  unknown
58738/tcp open  unknown
58755/tcp open  unknown
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port139-TCP:V=7.991%I=7%D=12/28%Time=6B323DD1%P=x86_64-pc-linux-gnu%r(G
SF:etRequest,5,"\x83\0\0\x01\x8f");
MAC Address: 00:0C:29:AC:DA:B5 (VMware)
Service Info: Host: WIN-PVFRVNP2Q9J; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: -59s
|_nbstat: NetBIOS name: WIN-PVFRVNP2Q9J, NetBIOS user: <unknown>, NetBIOS MAC: 00:0c:29:ac:da:b5 (VMware)
| smb2-time: 
|   date: 2026-12-28T10:44:44
|_  start_date: N/A
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 246.39 seconds

nmap -sU --top-ports 200 192.168.230.167 -oA recon/nmap_udp 

Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 16:18 +0530
Nmap scan report for 192.168.230.167
Host is up (0.00077s latency).
Not shown: 195 open|filtered udp ports (no-response)
PORT    STATE SERVICE
53/udp  open  domain
88/udp  open  kerberos-sec
123/udp open  ntp
137/udp open  netbios-ns
389/udp open  ldap
MAC Address: 00:0C:29:AC:DA:B5 (VMware)

Nmap done: 1 IP address (1 host up) scanned in 2.79 seconds

nmap --script vuln -p 445,139,3389,80,443 192.168.230.167 -oA recon/nmap_vuln
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 16:19 +0530
Nmap scan report for 192.168.230.167
Host is up (0.00059s latency).

PORT     STATE    SERVICE
80/tcp   open     http
|_http-stored-xss: Couldn't find any stored XSS vulnerabilities.
|_http-csrf: Couldn't find any CSRF vulnerabilities.
|_http-dombased-xss: Couldn't find any DOM based XSS.
| http-fileupload-exploiter: 
|   
|     Couldn't find a file-type field.
|   
|     Couldn't find a file-type field.
|   
|_    Couldn't find a file-type field.
139/tcp  open     netbios-ssn
443/tcp  filtered https
445/tcp  open     microsoft-ds
3389/tcp filtered ms-wbt-server
MAC Address: 00:0C:29:AC:DA:B5 (VMware)

Host script results:
|_smb-vuln-ms10-061: Could not negotiate a connection:SMB: Failed to receive bytes: ERROR
|_smb-vuln-ms10-054: false
|_samba-vuln-cve-2012-1182: Could not negotiate a connection:SMB: Failed to receive bytes: ERROR

Nmap done: 1 IP address (1 host up) scanned in 147.73 seconds

nmap -p 139,445 --script "smb-vuln-*" 192.168.230.167
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-28 16:25 +0530
Nmap scan report for 192.168.230.167
Host is up (0.00061s latency).

PORT    STATE SERVICE
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds
MAC Address: 00:0C:29:AC:DA:B5 (VMware)

Host script results:
|_smb-vuln-ms10-061: Could not negotiate a connection:SMB: Failed to receive bytes: ERROR
|_smb-vuln-ms10-054: false

Nmap done: 1 IP address (1 host up) scanned in 5.73 seconds

apt install enum4linux-ng  
The following packages were automatically installed and are no longer required:
  chromium-sandbox  firmware-marvell-prestera  iucode-tool  libpython3.13-dev  python3.13-dev  python3.13-tk  rpcsvc-proto
Use 'apt autoremove' to remove them.

Installing:
  enum4linux-ng

Summary:
  Upgrading: 0, Installing: 1, Removing: 0, Not Upgrading: 2369
  Download size: 35.8 kB
  Space needed: 198 kB / 80.7 GB available

Get:1 http://mirrors.esto.network/kali kali-rolling/main amd64 enum4linux-ng all 1.3.10-0kali1 [35.8 kB]
Fetched 35.8 kB in 7s (5,270 B/s)                                                                                                                                      
Selecting previously unselected package enum4linux-ng.
(Reading database… 623773 files and directories currently installed.)
Preparing to unpack …/enum4linux-ng_1.3.10-0kali1_all.deb…
Unpacking enum4linux-ng (1.3.10-0kali1)…
Setting up enum4linux-ng (1.3.10-0kali1)…
Processing triggers for kali-menu (2026.2.6)…

enum4linux-ng -A 192.168.230.167
ENUM4LINUX - next generation (v1.3.10)

 ==========================
|    Target Information    |
 ==========================
[*] Target ........... 192.168.230.167
[*] Username ......... ''
[*] Random Username .. 'mqaujhko'
[*] Password ......... ''
[*] Timeout .......... 10 second(s)

 ========================================
|    Listener Scan on 192.168.230.167    |
 ========================================
[*] Checking LDAP
[+] LDAP is accessible on 389/tcp
[*] Checking LDAPS
[+] LDAPS is accessible on 636/tcp
[*] Checking SMB
[+] SMB is accessible on 445/tcp
[*] Checking SMB over NetBIOS
[+] SMB over NetBIOS is accessible on 139/tcp

 =======================================================
|    Domain Information via LDAP for 192.168.230.167    |
 =======================================================
[*] Trying LDAP
[+] Appears to be root/parent DC
[+] Long domain name is: jaimik.com

 ==============================================================
|    NetBIOS Names and Workgroup/Domain for 192.168.230.167    |
 ==============================================================
[+] Got domain/workgroup name: JAIMIK
[+] Full NetBIOS names information:
- JAIMIK          <1c> - <GROUP> M <ACTIVE>  Domain Controllers
- WIN-PVFRVNP2Q9J <00> -         M <ACTIVE>  Workstation Service
- JAIMIK          <00> - <GROUP> M <ACTIVE>  Domain/Workgroup Name
- WIN-PVFRVNP2Q9J <20> -         M <ACTIVE>  File Server Service
- JAIMIK          <1b> -         M <ACTIVE>  Domain Master Browser
- MAC Address = 00-0C-29-AC-DA-B5

 ============================================
|    SMB Dialect Check on 192.168.230.167    |
 ============================================
[*] Trying on 445/tcp
[+] Supported dialects and settings:
Supported dialects:
  SMB 1.0: false
  SMB 2.0.2: true
  SMB 2.1: true
  SMB 3.0: true
  SMB 3.1.1: true
Preferred dialect: SMB 3.0
SMB1 only: false
SMB signing required: true

 ==============================================================
|    Domain Information via SMB session for 192.168.230.167    |
 ==============================================================
[*] Enumerating via unauthenticated SMB session on 445/tcp
[+] Found domain information via SMB
NetBIOS computer name: WIN-PVFRVNP2Q9J
NetBIOS domain name: JAIMIK
DNS domain: jaimik.com
FQDN: WIN-PVFRVNP2Q9J.jaimik.com
Derived membership: domain member
Derived domain: JAIMIK

 ============================================
|    RPC Session Check on 192.168.230.167    |
 ============================================
[*] Check for anonymous access (null session)
[+] Server allows authentication via username '' and password ''
[*] Check for guest access
[-] Could not establish guest session: STATUS_LOGON_FAILURE

 ======================================================
|    Domain Information via RPC for 192.168.230.167    |
 ======================================================
[+] Domain: JAIMIK
[+] Domain SID: S-1-5-21-319479891-3869185368-3689560589
[+] Membership: domain member

 ==================================================
|    OS Information via RPC for 192.168.230.167    |
 ==================================================
[*] Enumerating via unauthenticated SMB session on 445/tcp
[+] Found OS information via SMB
[*] Enumerating via 'srvinfo'
[-] Could not get OS info via 'srvinfo': STATUS_ACCESS_DENIED
[+] After merging OS information we have the following result:
OS: Windows 10, Windows Server 2019, Windows Server 2016
OS version: '10.0'
OS release: ''
OS build: '20348'
Native OS: not supported
Native LAN manager: not supported
Platform id: null
Server type: null
Server type string: null

 ========================================
|    Users via RPC on 192.168.230.167    |
 ========================================
[*] Enumerating users via 'querydispinfo'
[-] Could not find users via 'querydispinfo': STATUS_ACCESS_DENIED
[*] Enumerating users via 'enumdomusers'
[-] Could not find users via 'enumdomusers': STATUS_ACCESS_DENIED

 =========================================
|    Groups via RPC on 192.168.230.167    |
 =========================================
[*] Enumerating local groups
[-] Could not get groups via 'enumalsgroups domain': STATUS_ACCESS_DENIED
[*] Enumerating builtin groups
[-] Could not get groups via 'enumalsgroups builtin': STATUS_ACCESS_DENIED
[*] Enumerating domain groups
[-] Could not get groups via 'enumdomgroups': STATUS_ACCESS_DENIED

 =========================================
|    Shares via RPC on 192.168.230.167    |
 =========================================
[*] Enumerating shares
[+] Found 0 share(s) for user '' with password '', try a different user

 ============================================
|    Policies via RPC for 192.168.230.167    |
 ============================================
[*] Trying port 445/tcp
[-] SMB connection error on port 445/tcp: STATUS_ACCESS_DENIED
[*] Trying port 139/tcp
[-] SMB connection error on port 139/tcp: session failed

 ============================================
|    Printers via RPC for 192.168.230.167    |
 ============================================
[-] Could not get printer info via 'enumprinters': STATUS_ACCESS_DENIED

Completed after 0.85 seconds

smbmap -H 192.168.230.167 -u administrator -p Jai@123   

    ________  ___      ___  _______   ___      ___       __         _______
   /"       )|"  \    /"  ||   _  "\ |"  \    /"  |     /""\       |   __ "\
  (:   \___/  \   \  //   |(. |_)  :) \   \  //   |    /    \      (. |__) :)
   \___  \    /\  \/.    ||:     \/   /\   \/.    |   /' /\  \     |:  ____/
    __/  \   |: \.        |(|  _  \  |: \.        |  //  __'  \    (|  /
   /" \   :) |.  \    /:  ||: |_)  :)|.  \    /:  | /   /  \   \  /|__/ \
  (_______/  |___|\__/|___|(_______/ |___|\__/|___|(___/    \___)(_______)
-----------------------------------------------------------------------------
SMBMap - Samba Share Enumerator v1.10.7 | Shawn Evans - ShawnDEvans@gmail.com
                     https://github.com/ShawnDEvans/smbmap

[*] Detected 1 hosts serving SMB                                                                                                  
[*] Established 1 SMB connections(s) and 1 authenticated session(s)                                                          
[!] Unable to remove test file at \\192.168.230.167\SYSVOL\QGJECIZMHW.txt, please remove manually                            
                                                                                                                             
[+] IP: 192.168.230.167:445	Name: 192.168.230.167     	Status: ADMIN!!!   	
	Disk                                                  	Permissions	Comment
	----                                                  	-----------	-------
	ADMIN$                                            	READ, WRITE	Remote Admin
	C$                                                	READ, WRITE	Default share
	IPC$                                              	READ ONLY	Remote IPC
	NETLOGON                                          	READ, WRITE	Logon server share 
	SYSVOL                                            	READ, WRITE	Logon server share 
	wwwroot                                           	READ, WRITE	
[*] Closed 1 connections                                                                                                     
