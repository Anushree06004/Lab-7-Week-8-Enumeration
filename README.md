# Lab-7-Week-8-Enumeration
# Lab-7-Week-8-Enumeration

# Lab-7-Week-8-Enumeration

# IKB21403 – Vulnerability Analysis

# Kali Linux | Windows Command Prompt | Metasploitable 2**

## 1. Project Overview

The purpose of this lab is to explore and perform different enumeration techniques against a vulnerable virtual machine. Enumeration is an important phase of vulnerability assessment because it helps identify active services, open ports, system information, network configurations, usernames, and other information that may expose potential security weaknesses.

The practical exercises are divided into three sections:

- **Section A:** Basic Enumeration
- **Section B:** Intermediate Enumeration
- **Section C:** Advanced Enumeration

## 2. Lab Environment

| Component | Description |
|---|---|
| Attacker Machine | Windows 11 / Kali Linux |
| Victim Machine | Metasploitable 2 |
| Virtualisation | Oracle VirtualBox |
| Target IP Address | `192.168.56.105` |
| Network | VirtualBox Host-Only Network |
| Main Tools | Nmap, Zenmap, Enum4linux, Netcat, Dig, SNMPwalk, RPCinfo |


# 3. Section A – Basic Enumeration

Basic enumeration focuses on collecting initial information about the target machine, including its hostname, network services, DNS records and operating system characteristics.

Challenge 1 – NetBIOS Enumeration
<img width="1128" height="675" alt="image" src="https://github.com/user-attachments/assets/ce367e85-1df2-4971-bcd8-125abd6105c6" />

Objective: To identify the NetBIOS name table of the target machine and obtain information about its hostname, domain or workgroup.

Methodology: NetBIOS enumeration was performed to retrieve information about the target through its NetBIOS name service. The nbtstat utility was used to communicate with the target and display its registered NetBIOS names.

Findings:The enumeration revealed the following information:

- Target IP address: 192.168.56.105
- NetBIOS computer name: METASPLOITABLE
- Workgroup name: WORKGROUP
- Registered NetBIOS name entries.

Challenge 2 – Fast Nmap Scan
<img width="889" height="718" alt="image" src="https://github.com/user-attachments/assets/5068d3f7-5a4b-42b6-bbcb-d36597b45a42" />

Objective: To quickly identify open ports and discover which network services are accessible on the target machine.

Methodology: Nmap was used with a fast scan option to examine commonly used ports. This technique provides an initial overview of the target's exposed services without performing a full port scan.

Findings:The scan identified multiple open ports, including:
- Port 21 – FTP
- Port 22 – SSH
- Port 23 – Telnet
- Port 25 – SMTP
- Port 53 – DNS
- Port 80 – HTTP
- Port 139 – NetBIOS-SSN
- Port 445 – Microsoft-DS
- Port 3306 – MySQL
- Port 5432 – PostgreSQL
  The results indicate that the target machine is running several network services that can be investigated further.



Challenge 4 – SNMPwalk
<img width="894" height="631" alt="image" src="https://github.com/user-attachments/assets/18d4cb9a-4a2e-4231-8582-15fd4b4ba3c2" />

Objective: To retrieve system and network information from the target through the Simple Network Management Protocol (SNMP).

Methodology: SNMP enumeration was conducted using SNMPwalk to query the target's SNMP service. SNMP is commonly used by network administrators to monitor and manage network devices.

The enumeration examined available management information, including system descriptions and other exposed SNMP objects.

Findings: The SNMP enumeration was performed to investigate whether the target exposed information through its SNMP service.

Information obtainable through this technique may include:



Challenge 5 – TTL OS Fingerprinting
<img width="886" height="444" alt="image" src="https://github.com/user-attachments/assets/35e0ddf3-7517-40a7-91a4-122389d00a68" />

Objective: To estimate the target operating system by examining the Time To Live (TTL) value in network packets.

Methodology: The target was tested using ICMP ping requests. The TTL value returned in the response was examined to estimate the operating system.

Findings: The target returned a TTL value of 64 in its ping responses.

Based on the TTL reference values, this suggests that the target is running a Linux-based operating system.

TTL fingerprinting provides an initial operating system estimate, although it is not always conclusive because TTL values can be modified by network devices.



Challenge 7 – SMTP VRFY / EXPN
<img width="729" height="309" alt="image" src="https://github.com/user-attachments/assets/7315dac5-f7c9-4a6b-960e-a71b7f5e0656" />

Objective: To investigate whether the SMTP service reveals valid email accounts through the VRFY and EXPN commands.

Methodology: A connection was established to the SMTP service on port 25 using Netcat.

The VRFY command was used to test whether the server could verify a particular username, while EXPN was intended to investigate mailing list expansion.

Findings: The SMTP server responded with:
500 5.5.2 Error: bad syntax

This response indicates that the submitted SMTP commands were not accepted in the tested format.
The enumeration did not successfully confirm valid usernames. However, the SMTP service was identified as accessible.


Challenge 8 – NTP Enumeration
<img width="852" height="295" alt="image" src="https://github.com/user-attachments/assets/83ec3107-65f2-4d68-a6be-fc3b5b21c77d" />

Objective: To identify Network Time Protocol (NTP) peers and investigate the time synchronisation configuration of the target.

Methodology: NTP enumeration was performed using the ntpq utility to retrieve information about the server's time peers.

The peer information can reveal:
- Remote NTP servers.
- Reference identifiers.
- Stratum levels.
- Polling intervals.
- Time synchronisation status.

Findings: The NTP peer information was retrieved and displayed, providing details about the available time sources and their associated synchronisation information.

This information helps understand the target's time infrastructure and identify potentially exposed NTP information.



Challenge 9 – FTP Banner




Objective: To identify the FTP service running on the target and determine its software version through banner grabbing.

Methodology: A connection was established to port 21 using Netcat. The FTP server's initial response was examined to identify its service banner.

Findings: The server returned the following banner:

220 (vsFTPd 2.3.4)

This identifies the FTP service as vsFTPd version 2.3.4.
Identifying the service version is important because outdated software may contain known vulnerabilities that require further investigation.


Challenge 10 – Anonymous FTP Login








Objective:

To determine whether the FTP server permits users to access files without providing a legitimate account.

Methodology:

An FTP connection was established to the target, and anonymous authentication was attempted.

After successfully logging in, directory listing commands were used to examine the accessible files and folders.

Findings:

Anonymous FTP authentication was successful.

The directory listing was examined to identify accessible files and directories.

Allowing anonymous access can expose files to unauthorised users if sensitive information is stored in publicly accessible directories.

Evidence:



4. Section B – Intermediate Enumeration

Intermediate enumeration focuses on collecting more detailed information about network services, user accounts, system configurations and service versions.

Challenge 11 – SMB NSE Enumeration

Objective:

To identify SMB-related information, including the target's operating system, computer name, domain and available user accounts.

Methodology:

Nmap's SMB NSE scripts were used to investigate the SMB service running on port 445.

The SMB OS discovery script was used to identify system information, while the SMB user enumeration script was used to retrieve available user accounts.

Findings:

The enumeration revealed:

Computer name: METASPLOITABLE

Domain/workgroup: WORKGROUP

Samba version information.

Multiple local user accounts.

Usernames and their associated Relative Identifiers (RIDs).

The discovered user accounts provide useful information about the target's account structure and may assist in further security assessments.

Evidence:



Challenge 12 – Enum4linux

Objective:

To perform more detailed SMB enumeration and gather information about users, groups, shares and the target's network configuration.

Methodology:

Enum4linux was used to automate several SMB enumeration techniques.

The tool collected information from the target's SMB service and organised the results into readable sections.

Findings:

The enumeration revealed:

NetBIOS information.

Computer and workgroup details.

Multiple usernames.

User RIDs.

Account descriptions.

SMB-related system information.

The results demonstrated that the target exposed useful account and system information through its SMB service.

Evidence:



Challenge 13 – NFS Exports

Objective:

To identify Network File System (NFS) directories exported by the target and determine whether any shared directories are accessible over the network.

Methodology:

The showmount utility was used to query the target's NFS service and retrieve its export list.

NFS exports allow remote systems to access shared directories over a network.

Findings:

The command returned an export list for the target, but no exported directories were displayed.

This indicates that no NFS exports were listed by the query at the time of testing.

Evidence:



Challenge 14 – SNMP NSE

Objective:

To use Nmap's NSE scripts to investigate the SNMP service and identify system descriptions or information about running processes.

Methodology:

Nmap was used with SNMP-related scripts to investigate UDP port 161.

The scripts were intended to retrieve system descriptions and process information through SNMP.

Findings:

The scan results showed that UDP port 161 was reported as closed during the documented tests.

Therefore, the SNMP NSE scripts did not provide confirmed system-description or process information.

This demonstrates the importance of verifying service availability before attempting deeper enumeration.

Evidence:



Challenge 15 – DNS Zone Transfer

Objective:

To determine whether the DNS server permits an unauthorised zone transfer that could reveal the complete collection of DNS records for a domain.

Methodology:

DNS zone transfer enumeration was attempted against the target domain using the AXFR query.

A successful zone transfer could reveal internal hostnames, IP addresses and other DNS records.

Findings:

The DNS query returned:

Transfer failed.

This indicates that the requested zone transfer was not successful.

The result suggests that the DNS server did not provide the requested zone information through the tested transfer.

Evidence:



Challenge 16 – Version Detection

Objective:

To identify the software versions of the services running on the target machine.

Methodology:

Nmap service version detection was performed to examine open ports and identify the applications and versions associated with them.

This is important because different software versions may have different vulnerabilities and security configurations.

Findings:

The scan identified several services and their reported versions, including:

Service

Detected Version

FTP

vsFTPd 2.3.4

SSH

OpenSSH 4.7p1

HTTP

Apache 2.2.8

SMB

Samba 3.x

MySQL

5.0.51a

PostgreSQL

8.3.0

These results provide a useful starting point for further vulnerability research and assessment.

Evidence:



Challenge 17 – OS Detection

Objective:

To identify the target machine's operating system using Nmap operating system detection.

Methodology:

Nmap OS detection was performed by analysing network responses and characteristics such as TCP/IP behaviour.

The scan compared the observed responses with known operating system fingerprints.

Findings:

The results indicated that the target was running a Linux-based operating system.

The scan also provided additional information about the operating system fingerprint and network services.

This finding is consistent with the TTL fingerprinting results from Challenge 5.

Evidence:



Challenge 18 – Finger Enumeration

Objective:

To determine whether the target's Finger service reveals information about logged-in users and system accounts.

Methodology:

The Finger protocol was tested by attempting to connect to the target's Finger service on port 79.

The protocol can potentially expose usernames and login-related information.

Findings:

The connection attempt returned:

Connection refused

This indicates that the target refused the connection to the Finger service.

No user information was successfully retrieved through this enumeration attempt.

Evidence:



Challenge 19 – RPC Info

Objective:

To identify Remote Procedure Call (RPC) services registered on the target machine.

Methodology:

The rpcinfo utility was used to query the target's RPC portmapper and retrieve information about registered RPC programs.

The results were examined to identify service names, protocol types and associated port numbers.

Findings:

The enumeration revealed several registered RPC services, including:

Portmapper.

NFS.

Mountd.

Status.

Locking-related services.

These findings indicate that the target provides multiple RPC-related services that support network file sharing and other remote operations.

Evidence:



Challenge 20 – DNSSEC Enumeration

Objective:

To investigate DNSSEC-related information and determine whether DNSSEC records expose additional information about the target's DNS infrastructure.

Methodology:

Nmap was used with the DNSSEC NSEC enumeration script to investigate DNSSEC-related information.

NSEC records can reveal information about domain names within a DNS zone.

Findings:

The DNSSEC enumeration scan was performed against the target domain.

However, the documented output did not clearly establish a successful NSEC chain discovery or reveal additional DNS records.

Therefore, the challenge's intended DNSSEC information disclosure could not be confirmed from the available evidence.

Evidence:



5. Section C – Advanced Enumeration

Advanced enumeration involves investigating additional network characteristics, DNS behaviour, IPv6 connectivity and time synchronisation.

Challenge 23 – DNS Cache Snooping

Objective:

To determine whether a DNS server has previously resolved a particular domain by examining its cached DNS responses.

Methodology:

A non-recursive DNS query was performed against the target DNS server.

The purpose of this technique is to examine whether the DNS server already has information about a requested domain stored in its cache.

Findings:

The query returned a DNS response containing authority information, including root name server records.

However, the documented output did not clearly demonstrate a cached answer for the queried domain.

Therefore, the presence of the requested domain in the DNS cache could not be confirmed.

Evidence:



Challenge 27 – IPv6 Discovery

Objective:

To investigate whether the target machine responds to IPv6-based network scanning and identify services accessible through IPv6.

Methodology:

Nmap was used with IPv6 scanning enabled to investigate the target's IPv6 network presence.

The scan also included operating system detection to collect additional information about the target.

Findings:

The IPv6 scan was executed against the target's IPv6 address.

The results provided information about the target's IPv6 responsiveness and the services identified during the scan.

IPv6 discovery is important because systems may expose network services through IPv6 even when administrators primarily monitor IPv4 connectivity.

Evidence:



Challenge 28 – NTP Trace

Objective:

To investigate the NTP synchronisation hierarchy and determine the time source information reported by the NTP service.

Methodology:

The ntptrace utility was used to examine the NTP server and retrieve its reported stratum level, time offset and synchronisation distance.

These values help describe the server's relationship with an upstream time source.

Findings:

The command returned the following information:

Server: localhost

Stratum: 16

Offset: 0.000000

Synchronisation distance: 0.001665

A stratum value of 16 indicates that the server is not currently synchronised to a valid upstream NTP source.

This result provides information about the NTP configuration of the tested endpoint.

Evidence:



6. Overall Findings

The enumeration activities revealed several important characteristics of the Metasploitable 2 target.

6.1 Open Network Services

The target exposed multiple services, including FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, MySQL and PostgreSQL.

6.2 Information Disclosure

SMB and Enum4linux enumeration revealed computer information, workgroup details and multiple user accounts.

6.3 Anonymous Access

Anonymous FTP authentication was successful, demonstrating that the FTP server permitted access without a standard user account.

6.4 Outdated Software

Version detection identified several older service versions, which could be investigated further to determine whether known vulnerabilities affect the target.

6.5 Operating System Identification

Both TTL fingerprinting and Nmap OS detection provided evidence that the target was running a Linux-based operating system.

6.6 Network Configuration

Additional enumeration revealed information about RPC services, DNS responses, IPv6 connectivity and NTP configuration.

7. Tools and Technologies Used

Tool

Purpose

Nmap

Port scanning, service detection and OS fingerprinting

Zenmap

Graphical interface for Nmap

NetBIOS / nbtstat

NetBIOS name enumeration

Netcat

Service banner identification and SMTP testing

Dig

DNS queries and zone transfer testing

SNMPwalk

SNMP information gathering

Enum4linux

SMB user and system enumeration

Showmount

NFS export enumeration

RPCinfo

RPC service identification

NTPQ

NTP peer enumeration

NTPtrace

NTP synchronisation tracing

Finger

Finger service enumeration

8. Repository Structure

Vulnerability-Analysis-Enumeration/
│
├── README.md
│
├── Report/
│   ├── Enumeration-Report.pdf
│   └── Lab-Instructions.pdf
│
└── Evidence/
    │
    ├── Section-A-Basic/
    │   ├── challenge-01-netbios.png
    │   ├── challenge-02-nmap-fast.png
    │   ├── challenge-03-dns.png
    │   ├── challenge-04-snmpwalk.png
    │   ├── challenge-05-ttl.png
    │   ├── challenge-06-ldap.png
    │   ├── challenge-07-smtp.png
    │   ├── challenge-08-ntp.png
    │   ├── challenge-09-ftp-banner.png
    │   └── challenge-10-anonymous-ftp.png
    │
    ├── Section-B-Intermediate/
    │   ├── challenge-11-smb.png
    │   ├── challenge-12-enum4linux.png
    │   ├── challenge-13-nfs.png
    │   ├── challenge-14-snmp-nse.png
    │   ├── challenge-15-dns-axfr.png
    │   ├── challenge-16-version-detection.png
    │   ├── challenge-17-os-detection.png
    │   ├── challenge-18-finger.png
    │   ├── challenge-19-rpcinfo.png
    │   └── challenge-20-dnssec.png
    │
    └── Section-C-Advanced/
        ├── challenge-23-dns-cache.png
        ├── challenge-27-ipv6.png
        └── challenge-28-ntp-trace.png

9. Conclusion

This practical enumeration lab provided hands-on experience in identifying network services, gathering system information and investigating potential security weaknesses within a vulnerable virtual machine.

Through the three enumeration sections, different techniques were used to examine the target's network configuration, exposed services, user accounts, DNS infrastructure and operating system characteristics.

The results demonstrated that enumeration is an important stage of vulnerability assessment because it allows security testers to understand the target environment before conducting further vulnerability analysis.

Overall, this lab improved practical understanding of network reconnaissance, service identification, information gathering and technical reporting.
