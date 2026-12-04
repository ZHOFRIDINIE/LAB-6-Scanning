
# LAB 6: SCANNING - INDIVIDUAL

## Student Information

| Details | Information |
|---|---|
| Name | MUHAMMAD ZHOFRI DINIE BIN JAFNI |
| Student ID | 52215226011 |
| Class | L01-B03 |
| Subject | Vulnerability Analysis |
| University | Universiti Kuala Lumpur (UniKL MIIT) |
| Lab Title | Lab 6: Scanning |
| Date | 4 December 2026 |

---

## 1.0 Introduction

This laboratory focuses on network scanning, port scanning, packet analysis and vulnerability identification. The purpose of this lab is to understand how cybersecurity tools can identify active hosts, open ports, running services and potential security vulnerabilities.

In this laboratory, I used Nmap and Metasploit to perform network scanning. I also used Wireshark to analyse packet capture files and examined a Nessus report to identify the Ghostcat vulnerability.

All practical activities were conducted using Kali Linux, authorised scanning targets and the files provided for this laboratory.

---

## 2.0 Objectives

- To perform network scanning using Nmap.
- To identify open ports and running services.
- To perform port scanning using Metasploit.
- To analyse network packets using Wireshark.
- To discover hidden information inside network traffic.
- To identify possible operating systems using TTL values.
- To analyse vulnerabilities from a Nessus report.

---

## 3.0 Tools and Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Main operating system |
| VMware Workstation | Virtual machine environment |
| Nmap | Network and port scanning |
| Metasploit | SYN and TCP port scanning |
| Python 3 | Creating a local HTTP server |
| Wireshark | Network packet analysis |
| Curl | HTTP connection and URL analysis |
| Nessus Report | Vulnerability analysis |
| dCode | Cipher decryption |

---

# LAB A: NMAP

## A.1 Verifying Nmap Installation

### Command

```bash
nmap --version
```

### Evidence

![Figure 1](01-nmap-version.png)

*Figure 1: Verification of Nmap installation.*

### Findings and Analysis

The output shows that Nmap version 7.991 was successfully installed on Kali Linux. This confirmed that Nmap was ready to be used for network scanning.

---

## A.2 Creating a Local HTTP Server

I created a simple HTTP server to provide a controlled target for the scanning activities.

### Commands

```bash
mkdir -p ~/lab
cd ~/lab
mkdir -p http-server
cd http-server
pwd
```

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
cat index.html
```

```bash
python3 -m http.server 8000
```

### Evidence

![Figure 2](02-http-server.png)

*Figure 2: Creating a local HTTP server using Python.*

### Findings and Analysis

The Python HTTP server was successfully started on port 8000. The server provided a local target for testing different scanning techniques.

---

## A.3 Basic Port Scanning

### Command

```bash
nmap -p 8000 localhost
```

### Evidence

![Figure 3](03-nmap-port-scan.png)

*Figure 3: Basic Nmap port scanning.*

### Result

| Port | State | Service |
|---|---|---|
| 8000/tcp | Open | http-alt |

### Findings and Analysis

Nmap successfully detected port 8000 as open. This confirmed that the local HTTP server was running and accepting connections.

---

## A.4 Service Version Detection

### Command

```bash
nmap -sV -p 8000 localhost
```

### Evidence

![Figure 4](04-nmap-service-version.png)

*Figure 4: Service version detection using Nmap.*

### Results

| Parameter | Result |
|---|---|
| Port | 8000/tcp |
| State | Open |
| Service | HTTP |
| Software | SimpleHTTPServer 0.6 |
| Python Version | 3.14.7 |

### Findings and Analysis

The service version scan provided more detailed information about the HTTP server. Identifying software versions is important because outdated services may contain security vulnerabilities.

---

## A.5 Verbose Scanning

### Command

```bash
nmap -v -p 8000 localhost
```

### Evidence

![Figure 5](05-nmap-verbose-scan.png)

*Figure 5: Verbose scanning using Nmap.*

### Findings and Analysis

The verbose option displayed additional information about the scanning process, including DNS resolution, scanning progress, packet statistics and scan duration.

Port 8000 was successfully identified as open.

---

## A.6 TCP Connect Scanning

### Command

```bash
nmap -sT -p 8000 localhost
```

### Evidence

![Figure 6](06-nmap-tcp-connect.png)

*Figure 6: TCP Connect scanning.*

### Findings and Analysis

The TCP Connect scan successfully identified port 8000 as open. This technique establishes a complete TCP connection to determine whether a port is accepting connections.

---

## A.7 Scanning the First 100 Ports

### Command

```bash
nmap -p 1-100 scanme.nmap.org
```

### Evidence

![Figure 7](07-nmap-first-100-ports.png.png)

*Figure 7: Scanning the first 100 TCP ports.*

### Results

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 37/tcp | Closed | Time |
| 75/tcp | Closed | Priv-dial |
| 80/tcp | Open | HTTP |

### Findings and Analysis

The scan identified two open ports, two closed ports and 96 filtered ports.

Port 22 was associated with SSH, while port 80 was associated with HTTP. The filtered ports may indicate the presence of a firewall or another network filtering mechanism.

---

## A.8 Scanning the First 1000 Ports

### Command

```bash
nmap -v --stats-every 10s -p 1-1000 scanme.nmap.org
```

### Evidence

![Figure 8](08-nmap-first-1000-ports.png)

*Figure 8: Scanning the first 1000 TCP ports.*

### Results

| Port State | Total |
|---|---:|
| Open | 2 |
| Closed | 227 |
| Filtered | 771 |
| Total | 1000 |

| Open Port | Service |
|---|---|
| 22/tcp | SSH |
| 80/tcp | HTTP |

### Findings and Analysis

The completed scan took approximately 47.68 seconds. The scanning process took longer because more ports were tested and several probes did not receive responses.

Only ports 22 and 80 were identified as open within the selected port range.

---

## A.9 Host Discovery

### Command

```bash
nmap -sn localhost
```

### Evidence

![Figure 9](09-nmap-host-discovery.png.png)

*Figure 9: Host discovery using Nmap.*

### Findings and Analysis

The result confirmed that localhost was active. The `-sn` option performs host discovery without scanning individual ports.

---

## A.10 Comparison of Nmap Techniques

| Option | Function |
|---|---|
| `-p` | Scan selected ports |
| `-sV` | Detect service versions |
| `-v` | Display detailed scanning information |
| `-sT` | Perform TCP Connect scanning |
| `-sn` | Discover active hosts |

### Discussion

Different Nmap scanning techniques provide different types of information. Basic port scanning identifies open ports, while service version detection identifies the software running on those ports.

---

# LAB B: METASPLOIT - PORT SCANNING

## B.1 Starting Metasploit Framework

### Command

```bash
msfconsole
```

### Evidence

![Figure 10](10-metasploit-console.png.png)

*Figure 10: Starting Metasploit Framework.*

### Findings and Analysis

Metasploit Framework version 6.5.3-dev was successfully launched. The framework provides several auxiliary modules for network scanning and security testing.

---

## B.2 Searching for Port Scanning Modules

### Command

```text
search portscan
```

### Evidence

![Figure 11](11-metasploit-portscan-search.png.png)

*Figure 11: Searching for available port scanning modules.*

### Findings and Analysis

Several scanning modules were available, including TCP, SYN, ACK and XMAS scanners. I selected the SYN scanner for this laboratory activity.

---

## B.3 Selecting the SYN Scanner

### Commands

```text
use 6
show options
```

### Evidence

![Figure 12](12-metasploit-syn-options.png)

*Figure 12: SYN scanner configuration options.*

### Findings and Analysis

The module displayed several configuration options, including the target IP address, port number, network interface, timeout and number of threads.

---

## B.4 Configuring the SYN Scanner

### Commands

```text
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
show options
```

### Evidence

![Figure 13](13-metasploit-configuration.png)

*Figure 13: SYN scanner configuration and permission error.*

### Findings and Analysis

The initial SYN scan encountered a permission error because the scanner required raw packet capture privileges.

To solve this problem, I restarted Metasploit with administrative privileges.

```bash
sudo msfconsole
```

---

## B.5 Verifying the HTTP Server

### Commands

```bash
ip -br addr
ss -lnt | grep 8000
curl http://192.168.159.129:8000
```

### Evidence

![Figure 14](14-http-server-verification.png)

*Figure 14: Verification of the local HTTP server.*

### Findings and Analysis

The output confirmed that port 8000 was listening on all IPv4 interfaces. The HTTP server was also accessible through the Kali Linux IP address, 192.168.159.129.

---

## B.6 Running the SYN Port Scanner

### Commands

```text
use auxiliary/scanner/portscan/syn
set RHOSTS 192.168.159.129
set PORTS 8000
set THREADS 20
set INTERFACE lo
set TIMEOUT 2000
show options
run
```

### Evidence

![Figure 15](15-metasploit-syn-result.png.png)

*Figure 15: Metasploit SYN port scanning result.*

### Findings and Analysis

The SYN scanner completed its execution and scanned one host. However, the output did not explicitly report port 8000 as open.

This may be related to the network interface or how the SYN scanner handles local network traffic.

---

## B.7 TCP Port Scanning

### Commands

```text
use auxiliary/scanner/portscan/tcp
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

### Evidence

![Figure 16](16-metasploit-tcp-result.png.png)

*Figure 16: Metasploit TCP port scanning result.*

### Findings and Analysis

The TCP scanner was used as an alternative method to investigate the local HTTP server. Unlike the SYN scanner, the TCP scanner attempts to establish a normal TCP connection.

The availability of port 8000 was independently confirmed using Nmap and Curl.

---

## B.8 Comparison Between Nmap and Metasploit

| Parameter | Nmap | Metasploit SYN |
|---|---|---|
| Target | Local HTTP server | Local HTTP server |
| Port | 8000 | 8000 |
| Scan Execution | Completed | Completed |
| Open Port Detection | Confirmed | Not explicitly reported |
| Service Version | Available | Not displayed |

### Question: Is the result the same as Nmap?

The results were not completely the same. Nmap successfully identified port 8000 as open, while the Metasploit SYN scanner completed its execution without explicitly reporting the open port.

This shows that scanning results can be affected by network interfaces, permissions and scanning techniques.

---

# LAB C: FILE ANALYSIS - SCANNING RESULT

## Question 1: Analyse packet1.pcap and Find the Flag

### C.1.1 Verifying Wireshark

### Command

```bash
wireshark --version
```

### Evidence

![Figure 17](17-wireshark-version.png.png)

*Figure 17: Verification of Wireshark installation.*

### Findings

Wireshark version 4.6.6 was successfully installed on Kali Linux and was ready for packet analysis.

---

### C.1.2 Opening packet1.pcap

### Command

```bash
wireshark ~/Desktop/packet1.pcap
```

### Display Filter

```text
icmp
```

### Evidence

![Figure 18](18-packet1-overview.png.png)

*Figure 18: Network traffic overview of packet1.pcap.*

### Results

| Parameter | Result |
|---|---|
| Source IP | 172.24.20.31 |
| Destination IP | 171.64.20.62 |
| Protocol | ICMP |
| Total Packets | 41 |

### Findings and Analysis

The packet capture contained 41 packets. Most of the packets were normal ICMP Echo Requests and Echo Replies between two devices.

---

### C.1.3 Identifying the Suspicious Packet

### Display Filter

```text
frame.number == 37
```

### Evidence

![Figure 19](19-packet1-encoded-flag.png.png)

*Figure 19: Encoded data discovered inside packet number 37.*

### Results

| Parameter | Result |
|---|---|
| Packet Number | 37 |
| Protocol | ICMP |
| Packet Length | 70 bytes |
| ICMP Type | Echo Reply |
| Data Length | 28 bytes |
| Encoding | Base64 |

### Findings and Analysis

Packet number 37 was different from the normal ICMP packets because it contained an unusual payload. After examining the data section, I identified a Base64-encoded message.

---

### C.1.4 Decoding the Hidden Flag

### Command

```bash
echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d
echo
```

### Evidence

![Figure 20](20-packet1-decoded-flag.png.png)

*Figure 20: Decoding the Base64 message.*

### Answer

```text
SUCTF2023{ai_is_cool}
```

### Findings and Analysis

The hidden flag was successfully recovered by decoding the Base64 message. This demonstrates that ICMP packets can contain hidden information besides normal ping messages.

---

## Question 2: Analyse packet2.pcap and Find the Flag

### C.2.1 Opening packet2.pcap

### Command

```bash
wireshark ~/Desktop/packet2.pcap
```

### Evidence

![Figure 21](21-packet2-overview.png.png)

*Figure 21: Network traffic overview of packet2.pcap.*

### Findings and Analysis

The second packet capture contained both ICMP and TCP traffic. A TCP connection using destination port 4444 was identified for further investigation.

---

### C.2.2 Analysing TCP Stream 0

### Display Filter

```text
tcp.port == 4444
```

I selected packet number 22 and used the Follow TCP Stream feature.

### Evidence

![Figure 22](22-packet2-tcp-stream.png.png)

*Figure 22: Analysis of TCP Stream 0.*

### Result

```text
Hello
How are you?
Are you a robot?
```

### Findings and Analysis

The TCP stream contained a short conversation between two devices. The conversation provided a possible clue related to robots and artificial intelligence.

---

### C.2.3 Analysing TCP Stream 1

### Display Filter

```text
tcp.stream eq 1
```

### Evidence

![Figure 23](23-packet2-ftp-stream.png.png)

*Figure 23: Analysis of FTP communication.*

### Results

| Parameter | Result |
|---|---|
| Protocol | FTP |
| Username | anonymous |
| Login Status | Successful |
| File Name | global_thermonuclear_war.gamerules.txt |
| File Size | 29 bytes |
| Transfer Status | Transfer complete |

### Findings and Analysis

The FTP stream showed that an anonymous user successfully logged in and downloaded a text file. I investigated the transferred file to identify its contents.

---

### C.2.4 Analysing TCP Stream 2

### Display Filter

```text
tcp.stream eq 2
```

### Evidence

![Figure 24](24-packet2-ftp-data.png.png)

*Figure 24: Hidden URL discovered inside FTP data.*

### Result

```text
https://tinyurl.com/yr5zprz4
```

### Findings and Analysis

The transferred file contained a shortened URL instead of a direct flag. This URL provided another clue for the investigation.

---

### C.2.5 Investigating the Hidden URL

### Command

```bash
curl -I https://tinyurl.com/yr5zprz4
```

### Evidence

![Figure 25](25-packet2-url-analysis.png.png)

*Figure 25: HTTP redirect analysis using Curl.*

### Results

| Parameter | Result |
|---|---|
| HTTP Status | 301 Moved Permanently |
| Destination Domain | docs.google.com |
| Destination Type | Google Docs |

### Findings and Analysis

The HTTP response showed that the shortened URL redirected to a Google Docs document.

---

### C.2.6 Investigating Google Docs

### Evidence

![Figure 26](26-packet2-google-docs.png.png)

*Figure 26: Encoded symbols discovered inside Google Docs.*

### Findings and Analysis

The Google Docs document was titled Club Tux. It contained several geometric symbols with circles and crosses. These symbols were identified as a Tic-Tac-Toe cipher.

---

### C.2.7 Decoding the Tic-Tac-Toe Cipher

I used the dCode website to decode the symbols.

Website:

https://www.dcode.fr/tic-tac-toe-cipher

### Evidence

![Figure 27](27-packet2-decoded-flag.png.png)

*Figure 27: Decoding the Tic-Tac-Toe cipher.*

### Answer

```text
EXMACHINAAVA
```

### Findings and Analysis

The decoded message refers to the movie Ex Machina and its artificial intelligence character, Ava. This is consistent with the earlier TCP conversation asking whether the other device was a robot.

The decoded message was successfully recovered.

---

## Question 3: Interpret an Nmap Output

### Given Nmap Results

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 2.3.4 |
| 22/tcp | Open | SSH | OpenSSH 5.3p1 |
| 80/tcp | Open | HTTP | Apache 2.2.8 |
| 139/tcp | Open | NetBIOS | Not specified |
| 445/tcp | Open | Microsoft-DS | Windows 7 Professional SP1 |

### 3.1 What can an attacker do with each port?

| Port | Potential Attacker Activity |
|---|---|
| 21 | Access exposed FTP files or attempt unauthorised authentication. |
| 22 | Attempt unauthorised remote login. |
| 80 | Investigate vulnerabilities in the web server. |
| 139 | Enumerate network information and shared resources. |
| 445 | Investigate vulnerable SMB services and file-sharing configurations. |

---

### 3.2 What vulnerabilities are likely present based on the version?

| Service | Potential Vulnerability |
|---|---|
| vsftpd 2.3.4 | Potential backdoored distribution, CVE-2011-2523. |
| OpenSSH 5.3p1 | Outdated software and potential security weaknesses. |
| Apache 2.2.8 | Outdated web server with known vulnerabilities. |
| NetBIOS | Information disclosure and insecure file sharing. |
| Windows 7 SMB | Potential EternalBlue vulnerability, CVE-2017-0144, if unpatched. |

Further verification is required because software versions alone cannot confirm that a vulnerability is exploitable.

---

### 3.3 Which one is the highest risk and why?

In my opinion, port 445 presents the highest potential risk because an unpatched Windows 7 system may be vulnerable to EternalBlue.

This vulnerability can allow remote code execution and potentially cause serious system compromise.

---


### 3.4 What attack path can be built from this?

```text
        Reconnaissance
              |
              v
         Port Scanning
              |
              v
      Service Enumeration
              |
              v
    Vulnerability Identification
              |
              v
    Potential System Compromise
```

An attacker could identify exposed services, investigate outdated software and potentially compromise the system if exploitable vulnerabilities are confirmed.

---

### 3.5 What should be the remediation?

| Port | Recommended Remediation |
|---|---|
| 21 | Replace insecure FTP with SFTP. |
| 22 | Update OpenSSH and use key-based authentication. |
| 80 | Upgrade Apache and implement HTTPS. |
| 139 | Disable unnecessary NetBIOS services. |
| 445 | Disable SMBv1, install patches and upgrade Windows 7. |

Regular vulnerability assessments and proper firewall configurations should also be implemented.

---

## Question 4: Identify the Operating System Using TTL

Time To Live (TTL) is a field in the IP header that limits the number of network hops a packet can travel. TTL values can provide an indication of the operating system used by a device.

### Image 1: Linux Operating System

### Command

```bash
ping -c 5 localhost
```

### Evidence

![Figure 30](30-ttl-linux.png.png)

*Figure 30: Linux operating system identification using TTL.*

### Answer

The TTL value of 64 is commonly associated with Linux and Unix-like operating systems. Therefore, the device is most likely running Linux.

---

### Image 2: Cisco Router

### Evidence

![Figure 31](31-ttl-cisco.png.png)

*Figure 31: Inspection of the IPv4 TTL field using Wireshark.*

### Answer

The lecturer's second example shows a TTL value of 255, which is commonly associated with Cisco routers and some Unix-based systems.

The device in the lecturer's example is likely a Cisco router. My additional Wireshark screenshot demonstrates TTL inspection but does not independently confirm a Cisco device.

---

### Image 3: Windows Operating System

### Command

```cmd
ping 127.0.0.1
```

### Evidence

![Figure 32](32-ttl-windows.png.png)

*Figure 32: Windows operating system identification using TTL.*

### Answer

The TTL value of 128 is commonly associated with Microsoft Windows. Therefore, the device is most likely running a Windows operating system.

---

### Summary of OS Fingerprinting

| Image | TTL Value | Probable Operating System |
|---|---:|---|
| Image 1 | 64 | Linux |
| Image 2 | 255 | Cisco Router |
| Image 3 | 128 | Windows |

### Findings and Analysis

TTL fingerprinting is a simple method for estimating an operating system. However, TTL values decrease when packets travel through routers. Therefore, TTL alone cannot confirm the exact operating system.

---

## Question 5: Analyse the Nessus File

### C.5.1 Searching for the Ghostcat Vulnerability

I analysed the existing Network_Scan.nessus report using the Kali Linux terminal.

### Commands

```bash
cd ~/Desktop
ls
grep -in "ghostcat" Network_Scan.nessus
```

### Evidence

![Figure 28](28-nessus-ghostcat-search.png.png)

*Figure 28: Searching for the Ghostcat vulnerability.*

### Findings and Analysis

The Nessus report identified a vulnerability named Apache Tomcat AJP Connector Request Injection, also known as Ghostcat.

The vulnerability was associated with TCP port 8009 and Nessus Plugin ID 134862.

---

### C.5.2 Extracting Vulnerability Details

### Command

```bash
grep -A 65 'pluginID="134862"' Network_Scan.nessus
```

### Evidence

![Figure 29](29-nessus-ghostcat-details.png.png)

*Figure 29: Detailed analysis of the Ghostcat vulnerability.*

### Vulnerability Summary

| Parameter | Result |
|---|---|
| Vulnerability Name | Apache Tomcat AJP Connector Request Injection |
| Common Name | Ghostcat |
| Affected Software | Apache Tomcat |
| Port | 8009/tcp |
| Service | AJP13 |
| Nessus Plugin ID | 134862 |
| Nessus Severity | High |
| CVSS v3 Base Score | 9.8 (Critical) |
| CVSS v2 Base Score | 7.5 (High) |
| VPR Score | 9.6 |
| CVE | CVE-2020-1938 |
| Plugin Type | Remote |

---

### 5.1 What is the affected port number?

The affected port number is TCP port 8009, which is commonly used by the Apache Tomcat AJP connector.

---

### 5.2 What is the affected protocol?

The affected protocol is Apache JServ Protocol version 1.3 (AJP13), which operates over TCP.

---

### 5.3 What is the CVSS score of the vulnerability found?

I used the following command to extract the CVSS scores from the Nessus report.

### Command

```bash
grep -A 65 'pluginID="134862"' ~/Desktop/Network_Scan.nessus | grep -i cvss
```

### Evidence

![Figure 33](33-nessus-ghostcat-cvss.png.png)

*Figure 33: CVSS score identification for the Ghostcat vulnerability.*

### Results

| Parameter | Score |
|---|---:|
| CVSS v3 Base Score | 9.8 |
| CVSS v3 Temporal Score | 8.8 |
| CVSS v2 Base Score | 7.5 |
| CVSS v2 Temporal Score | 5.9 |
| VPR Score | 9.6 |

### Answer

The Ghostcat vulnerability has a CVSS v3 base score of 9.8, which is classified as Critical. This indicates that the vulnerability presents a serious security risk and should be patched immediately.

The Nessus report itself classified the finding as High severity.

---

### 5.4 Can you find any exploit related to this vulnerability?

Yes. Public proof-of-concept exploits are available for the Ghostcat vulnerability.

The vulnerability may allow unauthorised reading of application files and, under certain conditions, remote code execution.

The Nessus report also stated that its plugin successfully verified the vulnerability.

No additional exploitation was performed during this laboratory.

---

### 5.5 Find the CVE for this vulnerability.

```text
CVE-2020-1938
```

This CVE is associated with the Apache Tomcat Ghostcat vulnerability affecting the AJP connector.

---

### C.5.3 Recommended Remediation

- Upgrade Apache Tomcat to a supported and patched version.
- Configure the AJP connector to require authentication.
- Disable the AJP connector if it is not required.
- Restrict access to TCP port 8009 using firewall rules.
- Perform regular vulnerability assessments.

The Nessus report recommends upgrading to Tomcat 7.0.100, 8.5.51, 9.0.31 or later. A currently supported and patched release is recommended.

---

## 4.0 Overall Findings

| Laboratory | Main Findings |
|---|---|
| Lab A | Successfully identified open ports and running services using Nmap. |
| Lab B | Performed Metasploit port scanning and troubleshooting. |
| Lab C - Q1 | Discovered a Base64-encoded flag inside ICMP traffic. |
| Lab C - Q2 | Recovered a hidden message using FTP analysis and cipher decoding. |
| Lab C - Q3 | Identified potential vulnerabilities from Nmap results. |
| Lab C - Q4 | Estimated operating systems using TTL values. |
| Lab C - Q5 | Identified the Ghostcat vulnerability with a CVSS v3 score of 9.8. |

---

## 5.0 Challenges and Troubleshooting

During this laboratory, I encountered several challenges. The Nmap scan against the first 1000 ports took longer than expected because some ports were filtered and did not respond to scanning probes.

The Metasploit SYN scanner also encountered a permission issue during the initial attempt. I restarted Metasploit with administrative privileges and checked the network interface settings.

Another challenge was identifying the correct cipher used in the Google Docs document. After investigating different cipher types, I identified the Tic-Tac-Toe cipher and successfully decoded the hidden message.

These challenges helped me improve my troubleshooting skills and understand the importance of verifying results using different cybersecurity tools.

---

## 6.0 Conclusion

In conclusion, this laboratory improved my understanding of network scanning, port scanning, packet analysis and vulnerability identification.

Nmap was used to identify open ports and running services, while Metasploit provided additional port scanning techniques. Wireshark helped me analyse network traffic and discover hidden information inside ICMP and FTP packets.

I also learned how TTL values can be used to estimate operating systems and how Nessus reports provide important information about security vulnerabilities such as Ghostcat.

Overall, this laboratory provided valuable practical experience in vulnerability analysis and improved my understanding of network security, accurate interpretation and vulnerability remediation.

---

## 7.0 References

1. Vulnerability Analysis - Week 7 Scanning Lecture Slides.
2. Lab 6 - File Analysis: Scanning Result.
3. Nmap Documentation: https://nmap.org/book/man.html
4. Metasploit Documentation: https://docs.metasploit.com/
5. Wireshark Documentation: https://www.wireshark.org/docs/
6. Tenable Ghostcat Plugin: https://www.tenable.com/plugins/nessus/134862
7. CVE-2020-1938: https://nvd.nist.gov/vuln/detail/CVE-2020-1938
8. dCode: https://www.dcode.fr/tic-tac-toe-cipher

---

**Prepared by:** MUHAMMAD ZHOFRI DINIE BIN JAFNI

**Student ID:** 52215226011

**Class:** L01-B03

**END OF LAB 6 REPORT**
