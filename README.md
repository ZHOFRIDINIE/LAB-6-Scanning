
# LAB 6: SCANNING - INDIVIDUAL

## Student Information

| Details | Information |
|---|---|
| Name | MUHAMMAD ZHOFRI DINIE BIN JAFNI |
| Student ID | 52215226011 |
| Class | L01-B03 |
| Subject | Vulnerability Analysis |
| Subject Code | IKB21004 / IKB21403 |
| University | Universiti Kuala Lumpur (UniKL MIIT) |
| Lab Title | Lab 6 - Scanning |
| Date | 4 December 2026 |

---

## 1.0 Introduction

This laboratory focuses on network scanning, port scanning, packet analysis and vulnerability identification. The main purpose of this lab is to understand how cybersecurity tools can be used to identify active hosts, open ports, running services and potential security vulnerabilities.

In this lab, I used Nmap and Metasploit to perform network scanning. I also used Wireshark to analyse packet capture files and examined a Nessus report to identify the Ghostcat vulnerability.

All practical activities were conducted using my Kali Linux virtual machine, an authorised scanning target and the files provided for this laboratory.

---

## 2.0 Objectives

- To perform network and port scanning using Nmap.
- To identify open ports and running services.
- To perform port scanning using Metasploit Framework.
- To analyse network packets using Wireshark.
- To identify hidden information inside network traffic.
- To identify possible operating systems using TTL values.
- To analyse vulnerabilities from a Nessus scan report.

---

## 3.0 Tools and Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Main operating system for laboratory activities |
| VMware Workstation | Virtual machine environment |
| Nmap | Network and port scanning |
| Metasploit | TCP and SYN port scanning |
| Python 3 | Creating a local HTTP server |
| Wireshark | Network packet analysis |
| Curl | HTTP connection and URL analysis |
| Nessus Report | Vulnerability analysis |
| dCode | Cipher identification and decryption |

---

# LAB A: NMAP

## A.1 Updating and Verifying Nmap

Before starting the scanning activities, I updated the Kali Linux package information and verified that Nmap was installed.

### Commands

```bash
sudo apt update
nmap --version
```

### Evidence

![Figure 1](images/01-nmap-version.png)

*Figure 1: Verification of Nmap installation.*

### Findings and Analysis

The output shows that Nmap version 7.991 was installed successfully on Kali Linux. This confirmed that the tool was available for the scanning activities.

---

## A.2 Creating a Local HTTP Server

I created a directory named `lab` and another directory named `http-server` to store a simple HTML webpage.

### Commands

```bash
mkdir -p ~/lab
cd ~/lab
mkdir -p http-server
cd http-server
pwd
```

I created an HTML file using the following commands:

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
cat index.html
```

I started the Python HTTP server on port 8000.

```bash
python3 -m http.server 8000
```

### Evidence

![Figure 2](images/02-http-server.png)

*Figure 2: Creation of a local HTTP server using Python.*

### Findings and Analysis

The HTTP server was successfully started on port 8000. This provided a controlled target for testing different Nmap scanning techniques.

---

## A.3 Basic Port Scanning

I opened another terminal while keeping the HTTP server running.

### Command

```bash
nmap -p 8000 localhost
```

### Evidence

![Figure 3](images/03-nmap-port-scan.png)

*Figure 3: Basic Nmap port scanning on localhost.*

### Result

| Port | State | Service |
|---|---|---|
| 8000/tcp | Open | http-alt |

### Findings and Analysis

The result shows that TCP port 8000 was open. This confirmed that the Python HTTP server was running and accepting connections.

---

## A.4 Service Version Detection

The `-sV` option was used to identify the service and software version running on the open port.

### Command

```bash
nmap -sV -p 8000 localhost
```

### Evidence

![Figure 4](images/04-nmap-service-version.png)

*Figure 4: Service and version detection using Nmap.*

### Result

| Parameter | Result |
|---|---|
| Port | 8000/tcp |
| State | Open |
| Service | HTTP |
| Software | SimpleHTTPServer 0.6 |
| Python Version | 3.14.7 |

### Findings and Analysis

Unlike the basic port scan, service version detection provided additional information about the HTTP server and its software version. This information is useful when identifying potential vulnerabilities associated with a particular service.

---

## A.5 Verbose Scanning

The `-v` option was used to display more detailed information during the scanning process.

### Command

```bash
nmap -v -p 8000 localhost
```

### Evidence

![Figure 5](images/05-nmap-verbose-scan.png)

*Figure 5: Verbose scanning using Nmap.*

### Findings and Analysis

The verbose scan displayed additional information, including DNS resolution, scanning progress, scan duration and packet statistics. Port 8000 was still identified as open.

---

## A.6 TCP Connect Scanning

The TCP Connect scan was performed using the `-sT` option.

### Command

```bash
nmap -sT -p 8000 localhost
```

### Evidence

![Figure 6](images/06-nmap-tcp-connect.png)

*Figure 6: TCP Connect scan on port 8000.*

### Findings and Analysis

The TCP Connect scan successfully identified port 8000 as open. This scanning method establishes a complete TCP connection to determine whether a port is accepting connections.

---

## A.7 Scanning the First 100 Ports

I performed a port scan against `scanme.nmap.org`, which is a target provided by Nmap for authorised scanning practice.

### Command

```bash
nmap -p 1-100 scanme.nmap.org
```

### Evidence

![Figure 7](images/07-nmap-first-100-ports.png)

*Figure 7: Scanning the first 100 TCP ports.*

### Results

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 37/tcp | Closed | Time |
| 75/tcp | Closed | Priv-dial |
| 80/tcp | Open | HTTP |

### Findings and Analysis

The scan identified two open ports, which were port 22 for SSH and port 80 for HTTP. A total of 96 ports were filtered, while two ports were closed.

Filtered ports may indicate that a firewall or another network filtering mechanism is preventing Nmap from determining their actual state.

---

## A.8 Scanning the First 1000 Ports

I increased the scanning range to identify more available services.

### Command

```bash
nmap -p 1-1000 scanme.nmap.org
```

Verbose output and progress information were also used to monitor the scanning process.

### Evidence

![Figure 8](images/08-nmap-first-1000-ports.png)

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

The scan took approximately 47.68 seconds during the completed attempt. The scanning process was slower because more ports were tested and some probes did not receive responses.

Although the scanning range was increased, only ports 22 and 80 were identified as open within the selected range.

---

## A.9 Host Discovery

I tested another Nmap feature using the `-sn` option.

### Command

```bash
nmap -sn localhost
```

### Evidence

![Figure 9](images/09-nmap-host-discovery.png)

*Figure 9: Host discovery using Nmap.*

### Findings and Analysis

The result confirmed that localhost was active. The `-sn` option performs host discovery without conducting a port scan.

---

## A.10 Comparison of Nmap Scanning Techniques

| Command Option | Function | Result |
|---|---|---|
| `-p` | Scans selected ports | Identifies port states |
| `-sV` | Service version detection | Identifies software and version |
| `-v` | Verbose scanning | Displays detailed scanning information |
| `-sT` | TCP Connect scan | Establishes a full TCP connection |
| `-sn` | Host discovery | Identifies active hosts |

### Discussion

The different scanning options provided different levels of information. The basic scan identified open ports, while service version detection provided additional software details. Verbose scanning helped me understand the scanning process, and host discovery confirmed whether a target was active.

---

# LAB B: METASPLOIT - PORT SCANNING

## B.1 Starting Metasploit Framework

I opened Metasploit Framework using the Kali Linux terminal.

### Command

```bash
msfconsole
```

### Evidence

![Figure 10](images/10-metasploit-console.png)

*Figure 10: Starting Metasploit Framework.*

### Findings and Analysis

Metasploit Framework version 6.5.3-dev was successfully launched. The framework provides auxiliary modules that can be used for network scanning and security testing.

---

## B.2 Searching for Port Scanning Modules

I searched for available port scanning modules.

### Command

```text
search portscan
```

### Evidence

![Figure 11](images/11-metasploit-portscan-search.png)

*Figure 11: Searching for port scanning modules in Metasploit.*

### Findings and Analysis

Several port scanning modules were available, including TCP, SYN, ACK and XMAS scanners. I selected the SYN scanner as required by the laboratory instructions.

---

## B.3 Selecting the SYN Port Scanner

### Commands

```text
use auxiliary/scanner/portscan/syn
show options
```

### Evidence

![Figure 12](images/12-metasploit-syn-options.png)

*Figure 12: Configuration options for the SYN port scanner.*

### Findings and Analysis

The module displayed several configuration options, including the target IP address, port number, network interface, timeout and number of threads.

---

## B.4 Configuring the SYN Scanner

I configured the scanner using the same local HTTP server from Lab A.

### Commands

```text
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
show options
run
```

### Evidence

![Figure 13](images/13-metasploit-configuration.png)

*Figure 13: SYN scanner configuration and initial execution.*

### Findings and Analysis

The target was configured as localhost with port 8000 and 20 threads. However, the first scanning attempt encountered a permission error because the SYN scanner required raw packet capture privileges.

I restarted Metasploit with administrative privileges to continue troubleshooting.

```bash
sudo msfconsole
```

---

## B.5 Verifying the HTTP Server

Before continuing, I checked the network interface and confirmed that the HTTP server was still running.

### Commands

```bash
ip -br addr
ss -lnt | grep 8000
curl http://192.168.159.129:8000
```

### Evidence

![Figure 14](images/14-http-server-verification.png)

*Figure 14: Verification of the HTTP server and local network address.*

### Findings and Analysis

The output confirmed that port 8000 was listening on all IPv4 interfaces. The HTTP server was also accessible using the Kali Linux IP address, 192.168.159.129.

---

## B.6 Running the SYN Port Scan

I configured the SYN scanner again using the local IP address and loopback interface.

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

![Figure 15](images/15-metasploit-syn-result.png)

*Figure 15: SYN port scanning result using Metasploit.*

### Findings and Analysis

The SYN scanning module completed its execution and scanned one host. However, it did not display an explicit message confirming that port 8000 was open.

This result may be related to how the scanner handles raw packets on the local loopback interface. Therefore, the completed execution alone was not sufficient to confirm the port state.

---

## B.7 TCP Port Scanning

As an additional verification method, I used the Metasploit TCP port scanner.

### Commands

```text
use auxiliary/scanner/portscan/tcp
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

### Evidence

![Figure 16](images/16-metasploit-tcp-result.png)

*Figure 16: TCP port scanning using Metasploit.*

### Findings and Analysis

The TCP scanner was used as an alternative method to check the HTTP server. Unlike the SYN scanner, the TCP scanner attempts to establish a normal TCP connection.

The HTTP server's availability was independently confirmed using Nmap, Curl and the listening port information.

---

## B.8 Comparison Between Nmap and Metasploit

| Parameter | Nmap | Metasploit SYN Scanner |
|---|---|---|
| Target | Local HTTP server | Local HTTP server |
| Port | 8000 | 8000 |
| Scan execution | Completed | Completed |
| Open port detection | Confirmed | Not explicitly reported |
| Additional information | Service and version | Module configuration |

### Question: Is the result the same as Nmap?

The results were not completely the same. Nmap successfully identified port 8000 as open, while the Metasploit SYN scanner completed its execution without explicitly reporting the open port.

This demonstrates that scanning results can be affected by the scanning technique, network interface and operating system permissions.

---

# LAB C: FILE ANALYSIS - SCANNING RESULT

## Question 1: Analyse packet1.pcap and Find the Flag

### C.1.1 Verifying Wireshark

I checked the installed Wireshark version before analysing the packet capture files.

### Command

```bash
wireshark --version
```

### Evidence

![Figure 17](images/17-wireshark-version.png)

*Figure 17: Verification of Wireshark installation.*

### Findings

Wireshark version 4.6.6 was installed on Kali Linux and was available for packet analysis.

---

### C.1.2 Opening packet1.pcap

I opened the packet capture file provided for the laboratory.

### Command

```bash
wireshark ~/Desktop/packet1.pcap
```

### Display Filter

```text
icmp
```

### Evidence

![Figure 18](images/18-packet1-overview.png)

*Figure 18: Network traffic overview of packet1.pcap.*

### Findings and Analysis

The packet capture contained 41 packets. Most of the packets were ICMP Echo Requests and Echo Replies between two IP addresses.

| Parameter | Result |
|---|---|
| Source IP | 172.24.20.31 |
| Destination IP | 171.64.20.62 |
| Protocol | ICMP |
| Total Packets | 41 |

---

### C.1.3 Identifying the Suspicious Packet

During the analysis, I noticed that packet number 37 was different from the other ICMP packets.

### Display Filter

```text
frame.number == 37
```

I expanded the Internet Control Message Protocol section and examined the data payload.

### Evidence

![Figure 19](images/19-packet1-encoded-flag.png)

*Figure 19: Identification of encoded data inside packet number 37.*

### Findings

| Parameter | Result |
|---|---|
| Packet Number | 37 |
| Protocol | ICMP |
| Packet Length | 70 bytes |
| ICMP Type | Echo Reply |
| Data Length | 28 bytes |
| Encoding | Base64 |

The following encoded message was discovered:

```text
U1VDVEZyMDIze2FpX2lzX2Nvb2x9
```

---

### C.1.4 Decoding the Hidden Flag

I used the Base64 decoding command in the Kali Linux terminal.

### Command

```bash
echo 'U1VDVEZyMDIze2FpX2lzX2Nvb2x9' | base64 -d
echo
```

### Evidence

![Figure 20](images/20-packet1-decoded-flag.png)

*Figure 20: Decoding the hidden Base64 message.*

### Answer

The flag shown in my terminal result was:

```text
SUCTF2023{ai_is_cool}
```

### Interpretation

The hidden flag was discovered inside an unusual ICMP packet. This shows that ICMP traffic can contain additional data besides normal ping messages. Packet inspection is important because hidden information may be transferred through common network protocols.

---

## Question 2: Analyse packet2.pcap and Find the Flag

### C.2.1 Opening packet2.pcap

I opened the second packet capture file using Wireshark.

### Command

```bash
wireshark ~/Desktop/packet2.pcap
```

### Evidence

![Figure 21](images/21-packet2-overview.png)

*Figure 21: Network traffic overview of packet2.pcap.*

### Findings and Analysis

Unlike the first packet capture, this file contained both ICMP and TCP traffic. A TCP connection using destination port 4444 was identified for further investigation.

---

### C.2.2 Analysing TCP Stream 0

I applied the following display filter:

```text
tcp.port == 4444
```

I selected packet number 22 and used the Follow TCP Stream feature.

### Evidence

![Figure 22](images/22-packet2-tcp-stream.png)

*Figure 22: Analysis of TCP Stream 0.*

### Result

```text
Hello
How are you?
Are you a robot?
```

### Findings and Analysis

The TCP stream contained a short conversation between two devices. No direct flag was found in this stream, but the conversation provided a possible clue related to artificial intelligence.

---

### C.2.3 Analysing TCP Stream 1

I changed the stream number from 0 to 1.

### Display Filter

```text
tcp.stream eq 1
```

### Evidence

![Figure 23](images/23-packet2-ftp-stream.png)

*Figure 23: Identification of an FTP file transfer.*

### Findings

| Parameter | Result |
|---|---|
| Protocol | FTP |
| Username | anonymous |
| Login Status | Successful |
| File Name | global_thermonuclear_war.gamerules.txt |
| File Size | 29 bytes |
| Transfer Status | Transfer complete |

### Interpretation

The FTP conversation showed that an anonymous user successfully logged in and downloaded a text file. The transferred file was investigated to identify its contents.

---

### C.2.4 Analysing TCP Stream 2

I changed the TCP stream number to 2 to examine the transferred file.

### Display Filter

```text
tcp.stream eq 2
```

### Evidence

![Figure 24](images/24-packet2-ftp-data.png)

*Figure 24: Identification of a hidden URL inside FTP data.*

### Result

```text
https://tinyurl.com/yr5zprz4
```

### Findings and Analysis

The FTP data contained a shortened URL instead of a direct flag. The URL was investigated to identify its destination.

---

### C.2.5 Investigating the Hidden URL

I used Curl to inspect the HTTP response headers without automatically following the redirect.

### Command

```bash
curl -I https://tinyurl.com/yr5zprz4
```

### Evidence

![Figure 25](images/25-packet2-url-analysis.png)

*Figure 25: HTTP redirect analysis using Curl.*

### Findings

| Parameter | Result |
|---|---|
| HTTP Status | 301 Moved Permanently |
| Destination Domain | docs.google.com |
| Destination Type | Google Docs document |

### Interpretation

The HTTP response showed that the shortened URL redirected to a Google Docs document.

---

### C.2.6 Investigating the Google Docs Document

I opened the identified document using Firefox.

### Evidence

![Figure 26](images/26-packet2-google-docs.png)

*Figure 26: Encoded symbols discovered inside Google Docs.*

### Findings and Analysis

The document was titled Club Tux and contained several geometric symbols with circles and crosses. These symbols were identified as a Tic-Tac-Toe cipher.

---

### C.2.7 Decoding the Tic-Tac-Toe Cipher

I used the dCode Tic-Tac-Toe cipher decoder to convert the symbols into readable text.

Decoder:

https://www.dcode.fr/tic-tac-toe-cipher

### Evidence

![Figure 27](images/27-packet2-decoded-flag.png)

*Figure 27: Decryption of the hidden Tic-Tac-Toe cipher message.*

### Answer

```text
EXMACHINAAVA
```

### Interpretation

The decoded message refers to the movie Ex Machina and its artificial intelligence character, Ava. This is consistent with the earlier TCP conversation asking whether the other device was a robot.

The decoded message was successfully recovered, although a separate flag submission was not performed.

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
| 22 | Attempt password attacks against remote login services. |
| 80 | Identify vulnerabilities in the web server or web application. |
| 139 | Enumerate network information and shared resources. |
| 445 | Investigate exposed SMB services and vulnerable file-sharing configurations. |

---

### 3.2 What vulnerabilities are likely present based on the version?

| Service | Potential Vulnerability |
|---|---|
| vsftpd 2.3.4 | Potential backdoored distribution associated with CVE-2011-2523. |
| OpenSSH 5.3p1 | Outdated software and potential security weaknesses. |
| Apache 2.2.8 | Outdated web server with known security vulnerabilities. |
| NetBIOS | Information disclosure and insecure file sharing. |
| Windows 7 SMB | Potential EternalBlue vulnerability, CVE-2017-0144, if unpatched. |

These vulnerabilities require further verification because an open port or software version alone does not confirm that a system is exploitable.

---

### 3.3 Which one is the highest risk and why?

In my opinion, port 445 presents the highest potential risk because an unpatched Windows 7 system may be vulnerable to EternalBlue.

This vulnerability can allow remote code execution and potentially lead to system compromise without requiring normal user interaction.

---

### 3.4 What attack path can be built from this?

A potential attack path can be represented as follows:

```mermaid
flowchart TD
    A[Reconnaissance] --> B[Port Scanning]
    B --> C[Service Enumeration]
    C --> D[Vulnerability Identification]
    D --> E[Potential System Compromise]
```

An attacker could identify exposed services, investigate outdated software and potentially compromise the system if exploitable vulnerabilities are confirmed.

---

### 3.5 What should be the remediation?

| Port | Recommended Remediation |
|---|---|
| 21 | Replace insecure FTP with SFTP and update the software. |
| 22 | Update OpenSSH and implement key-based authentication. |
| 80 | Upgrade Apache and implement HTTPS. |
| 139 | Disable unnecessary NetBIOS services. |
| 445 | Disable SMBv1, install security patches and upgrade Windows 7. |

Regular vulnerability scanning and firewall configuration should also be implemented to reduce the risk of unauthorised access.

---

## Question 4: Identify the OS Using TTL

Time To Live (TTL) is a field in the IP header that limits how many network hops a packet can travel. The initial TTL value can provide an indication of the operating system used by a device.

### Image 1: Linux Operating System

### Command

```bash
ping -c 5 localhost
```

### Evidence

![Figure 30](images/30-ttl-linux.png)

*Figure 30: Linux operating system identification using TTL.*

### Answer

The TTL value of 64 is commonly associated with Linux and other Unix-like operating systems.

Based on the TTL value, the device is most likely running Linux.

---

### Image 2: Cisco Router

### Lecturer-Provided Result

The second image in the laboratory question shows a TTL value of 255.

### Additional Evidence

![Figure 31](images/31-ttl-cisco.png)

*Figure 31: Additional IPv4 TTL inspection using Wireshark.*

### Answer

The TTL value of 255 is commonly associated with Cisco routers and some Unix-based operating systems.

Based on the lecturer's example, the device is likely a Cisco router. The additional Wireshark screenshot demonstrates how the TTL field can be inspected, but does not independently confirm a Cisco device.

---

### Image 3: Windows Operating System

### Command

```cmd
ping 127.0.0.1
```

### Evidence

![Figure 32](images/32-ttl-windows.png)

*Figure 32: Windows operating system identification using TTL.*

### Answer

The TTL value of 128 is commonly associated with Microsoft Windows operating systems.

Based on the TTL value, the device is most likely running Windows.

---

### Summary of OS Fingerprinting

| Image | TTL Value | Probable Operating System |
|---|---:|---|
| Image 1 | 64 | Linux |
| Image 2 | 255 | Cisco Router |
| Image 3 | 128 | Windows |

### Interpretation

TTL fingerprinting provides a simple method to estimate the operating system of a device. However, TTL values can change when packets travel through routers. Therefore, TTL alone cannot confirm the exact operating system.

---

## Question 5: Analyse the Nessus File

### C.5.1 Searching for the Ghostcat Vulnerability

I analysed the Network_Scan.nessus file provided for this laboratory.

Instead of running a new vulnerability scan, I inspected the existing Nessus report using the Kali Linux terminal.

### Commands

```bash
cd ~/Desktop
ls
grep -in "ghostcat" Network_Scan.nessus
```

### Evidence

![Figure 28](images/28-nessus-ghostcat-search.png)

*Figure 28: Identification of the Ghostcat vulnerability inside the Nessus report.*

### Findings and Analysis

The report identified a vulnerability named Apache Tomcat AJP Connector Request Injection (Ghostcat).

The vulnerability was associated with TCP port 8009 and Nessus Plugin ID 134862.

---

### C.5.2 Extracting Vulnerability Details

I used the following command to retrieve additional information about the vulnerability.

### Command

```bash
grep -A 65 'pluginID="134862"' Network_Scan.nessus
```

### Evidence

![Figure 29](images/29-nessus-ghostcat-details.png)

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
| Severity | High |
| VPR Score | 9.6 |
| CVE | CVE-2020-1938 |
| Plugin Type | Remote |

---

### 5.1 What is the affected port number?

The affected port number is TCP port 8009, which is commonly used by the Apache Tomcat AJP connector.

---

### 5.2 What is the affected protocol?

The affected application protocol is Apache JServ Protocol version 1.3 (AJP13), which operates over TCP.

---


### 5.3 What is the CVSS score of the vulnerability found?

I used the following command to extract the CVSS scores from the Nessus report.

```bash
grep -A 65 'pluginID="134862"' ~/Desktop/Network_Scan.nessus | grep -i cvss
```

### Evidence

![Figure 33](images/33-nessus-ghostcat-cvss.png)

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

---

### 5.4 Can you find any exploit related to this vulnerability?

Yes. Public proof-of-concept exploits are available for the Ghostcat vulnerability.

A related Metasploit module is:

```text
auxiliary/admin/http/tomcat_ghostcat
```

The vulnerability may allow unauthorised reading of application files and, under certain conditions, remote code execution.

The original Nessus report also stated that its plugin was able to exploit the issue during vulnerability verification.

I did not perform additional exploitation against the affected system.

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

The original Nessus report recommends upgrading to Tomcat 7.0.100, 8.5.51, 9.0.31 or later. These are historical patched versions, so a currently supported release is recommended.

---

## 4.0 Overall Findings

| Laboratory | Main Findings |
|---|---|
| Lab A | Nmap identified open ports and running services. |
| Lab B | Metasploit port scanning was performed, including troubleshooting of the SYN scanner. |
| Lab C - Q1 | A Base64-encoded flag was discovered inside ICMP traffic. |
| Lab C - Q2 | A hidden message was recovered through FTP analysis and cipher decoding. |
| Lab C - Q3 | Potential vulnerabilities were identified from Nmap output. |
| Lab C - Q4 | Operating systems were estimated using TTL values. |
| Lab C - Q5 | The Ghostcat vulnerability was identified in a Nessus report. |

---

## 5.0 Challenges and Troubleshooting

During this laboratory, I encountered several challenges. The Nmap scan against the first 1000 ports took longer than expected because some ports were filtered and did not respond to scanning probes.

The Metasploit SYN scanner also encountered a permission issue during the initial attempt. I restarted Metasploit with administrative privileges and checked the network interface settings. Although the module completed its execution, it did not explicitly identify the open port.

Another challenge was identifying the correct cipher used in the Google Docs document. After investigating different cipher types, I identified the Tic-Tac-Toe cipher and successfully decoded the hidden message.

These challenges helped me understand the importance of troubleshooting, verifying results and using different tools during cybersecurity investigations.

---

## 6.0 Conclusion

In conclusion, this laboratory improved my understanding of network scanning, port scanning, packet analysis and vulnerability identification.

Nmap was used to identify open ports and running services, while Metasploit provided additional port scanning techniques. Wireshark helped me analyse network traffic and discover hidden information inside ICMP and FTP packets.

I also learned how TTL values can be used to estimate operating systems and how Nessus reports provide important information about security vulnerabilities such as Ghostcat.

Overall, this laboratory provided valuable practical experience in vulnerability analysis and helped me understand the importance of network security, accurate interpretation and proper vulnerability remediation.

---

## 7.0 References

1. Vulnerability Analysis - Week 7 Scanning Lecture Slides.
2. TASK W6 W7 - File Analysis: Scanning Result.
3. Nmap Documentation: https://nmap.org/book/man.html
4. Metasploit Documentation: https://docs.metasploit.com/
5. Wireshark Documentation: https://www.wireshark.org/docs/
6. Tenable Ghostcat Plugin: https://www.tenable.com/plugins/nessus/134862
7. CVE-2020-1938: https://nvd.nist.gov/vuln/detail/CVE-2020-1938
8. dCode Tic-Tac-Toe Cipher: https://www.dcode.fr/tic-tac-toe-cipher

---

**Prepared by:** MUHAMMAD ZHOFRI DINIE BIN JAFNI

**Student ID:** 52215226011

**Class:** L01-B03

**End of Lab 6 Report**
