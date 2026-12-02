<img width="2048" height="768" alt="image" src="https://github.com/user-attachments/assets/d2c07ddb-3325-4c32-aca1-c744bf7df4ac" />

# Nmap Network Reconnaissance Lab

## Project Overview
This project documents my practical learning journey using Nmap on Kali Linux.

The goal is to understand network reconnaissance, host discovery, port scanning, and service identification in an authorized lab environment.

## Project Objectives
- Understand how Nmap works.
- Discover active hosts on a network.
- Identify open, closed, and filtered ports.
- Detect running services and their versions.
- Understand basic network security observations.

## Lab Environment
- Operating System: Kali Linux
- Tool: Nmap
- Environment: VirtualBox
- Skill Level: Beginner

## Skills Demonstrated

- Network reconnaissance
- Host discovery and port scanning
- Service and version detection
- Basic operating system detection
- Identifying potential security weaknesses
- Interpreting Nmap scan results
- Basic security recommendations
- Technical documentation and reporting

## Tools and Technologies

- **Kali Linux:** Operating system used to perform network scans.
- **Nmap:** Tool used for host discovery, port scanning, and service detection.
- **Metasploitable 2:** Deliberately vulnerable virtual machine used as the target.
- **Oracle VirtualBox:** Used to run the virtual lab environment.
- **GitHub:** Used to document and showcase project findings.

## Practical Exercises
1. Basic Nmap scanning
2. Localhost scanning
3. Port scanning
4. Service and version detection
5. Network host discovery

## Practical Exercise 1: Nmap Localhost Scan

### Objective
To perform a basic network scan against my Kali Linux machine.

### Tool Used
- Nmap 7.99
- Kali Linux

### Command Executed
`nmap 127.0.0.1`

### Results
- Host status: Up
- IP address: 127.0.0.1
- Total ports scanned: 1,000 TCP ports
- Open ports: 0
- Closed ports: 1,000

### Analysis
The scan confirmed that my local Kali Linux machine was active. All 1,000 TCP ports scanned were closed, meaning no services were accepting connections on those ports during the scan.

### Learning Outcome
I learned how to perform a basic Nmap scan, identify an active host, and understand open and closed ports.

### Screenshot Evidence
![Nmap Localhost Scan](screenshots/localhost-scan.png)

## Practical Exercise 2: Basic Port Scanning

**Objective:** Identify open ports on the Metasploitable 2 virtual machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap 192.168.56.104
```

**Results:**
- Target host was up.
- 23 open TCP ports were discovered.
- 977 TCP ports were filtered (no response).

**Analysis:**

The scan revealed several open services, including FTP, SSH, Telnet, SMTP, HTTP, MySQL, and PostgreSQL. These services provide useful information about the target machine's network exposure.

**Screenshot Evidence:**

![Metasploitable Port Scan](screenshots/metasploitable-port-scan.png)

**Learning Outcome:** Learned how to identify open ports and recognise services running on a target machine.

---

## Practical Exercise 3: Service Version Detection

**Objective:** Identify the services and software versions running on Metasploitable 2.

**Command Used:**
```bash
nmap -sV 192.168.56.104
```

**Results:**
- Nmap identified 23 open TCP ports.
- Several service names and software versions were detected.
- Examples include vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, and MySQL 5.0.51a.
- Port 1524 was identified as a Metasploitable root shell service.

**Security Observations:**
- Telnet does not encrypt communication by default.
- Several detected software versions are old and should be reviewed for known security issues.
- The root shell service on port 1524 represents a serious security risk in this deliberately vulnerable lab.

**Analysis:**

Service version detection provides more information than a basic port scan. It helps a security analyst understand what software is exposed and identify areas that may need further investigation. A detected version alone does not confirm that a system is vulnerable.

**Screenshot Evidence:**

![Metasploitable Service Detection](screenshots/metasploitable-service-detection.png)

**Learning Outcome:** Learned how to use Nmap service detection to identify software versions and recognise potential security risks.

## Practical Exercise 4: Selected Port Security Analysis

**Objective:** Investigate five selected ports on the Metasploitable 2 virtual machine to identify exposed network services.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 21,23,80,3306,1524 192.168.56.104
```

**Results:**

The scan identified five open TCP ports:

- Port 21 – FTP
- Port 23 – Telnet
- Port 80 – HTTP
- Port 1524 – Ingreslock (previously identified as a Metasploitable root shell)
- Port 3306 – MySQL

**Security Observations:**

1. **FTP (Port 21):** May expose files if access permissions are weak.
2. **Telnet (Port 23):** Does not encrypt communication by default.
3. **HTTP (Port 80):** Does not encrypt web traffic by default.
4. **Port 1524:** Exposes a root shell service, which is a serious security concern.
5. **MySQL (Port 3306):** May expose database information if access controls are weak.

**Analysis:**

The scan showed that several services were accessible on the target machine. These services may introduce security risks if they are not properly configured and protected.

An open port does not automatically mean a system is vulnerable. Further investigation is required.

**Learning Outcome:**

Learned how to scan selected ports, identify exposed services, and recognise potential security concerns from a security analyst's perspective.

**Screenshot Evidence:**

![Selected Port Security Scan](screenshots/selected-port-security-scan.png)

## Practical Exercise 5: FTP Anonymous Access Investigation

**Objective:** Check whether the FTP service allows anonymous login on the Metasploitable 2 machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 21 --script ftp-anon 192.168.56.104
```

**Results:**
- Port 21 was open.
- FTP anonymous login was allowed.
- Nmap returned FTP code 230, indicating successful anonymous login.

**Security Finding:**

Anonymous FTP access can expose files to users who do not have individual accounts. This may create a security risk if sensitive files are accessible.

**Recommendation:**

Disable anonymous FTP access unless there is a clear business requirement. Restrict access and review file permissions.

**Analysis:**

The investigation confirmed that the FTP server accepts anonymous login. A security analyst should investigate what files are accessible and whether the permissions create an exposure.

**Learning Outcome:**

Learned how to use the Nmap FTP anonymous access script to identify potentially insecure FTP configurations.

**Screenshot Evidence:**

![FTP Anonymous Access](screenshots/ftp-anonymous-access.png)

## Practical Exercise 6: Telnet Security Investigation

**Objective:** Identify the Telnet service running on the Metasploitable 2 machine and understand its security implications.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 23 -sV 192.168.56.104
```

**Results:**
- Port 23 was open.
- The detected service was Telnet.
- The service version identification showed Linux telnetd.
- The target operating system was identified as Linux.

**Security Finding:**

Telnet is an insecure remote-access protocol because it does not encrypt communication by default. Usernames, passwords and other transmitted information may be exposed to network monitoring.

**Recommendation:**

Disable Telnet where it is not required and use SSH for secure remote administration.

**Analysis:**

The scan confirmed that the Telnet service was accessible on the target machine. This is a potential security concern because unencrypted remote connections can expose sensitive information.

**Learning Outcome:**

Learned how to use Nmap service detection to identify Telnet and understand why encrypted remote-access protocols are important.

**Screenshot Evidence:**

![Telnet Security Scan](screenshots/telnet-security-scan.png)

## Practical Exercise 7: HTTP Service Investigation

**Objective:** Identify the web server software and version running on the Metasploitable 2 machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 80 -sV 192.168.56.104
```

**Results:**
- Port 80 was open.
- The detected service was HTTP.
- The web server was identified as Apache httpd 2.2.8.
- The server identified itself as running on Ubuntu.
- WebDAV support was indicated by the DAV/2 fingerprint.

**Security Finding:**

Apache 2.2.8 is an old software version that deserves further security review. Older software may contain known vulnerabilities and may no longer receive security updates.

**Recommendation:**

Upgrade unsupported web server software, apply security updates, review server configuration, and use HTTPS to protect web communications.

**Analysis:**

The Nmap service detection scan confirmed that an Apache web server was accessible on port 80. Identifying the web server and its version helps a security analyst investigate potential weaknesses.

Detecting an old version alone does not confirm that the server is vulnerable.

**Learning Outcome:**

Learned how to identify HTTP services and web server versions using Nmap and recognise potential web server security concerns.

**Screenshot Evidence:**

![HTTP Service Scan](screenshots/http-service-scan.png)

## Practical Exercise 8: MySQL Database Service Investigation

**Objective:** Identify the MySQL database service and its version running on the Metasploitable 2 machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 3306 -sV 192.168.56.104
```

**Results:**
- Port 3306 was open.
- The detected service was MySQL.
- The identified version was MySQL 5.0.51a-3ubuntu5.

**Security Finding:**

MySQL 5.0 is an outdated database software version. Exposing database services to unauthorised networks can increase the risk of unauthorised access and sensitive data exposure.

**Recommendation:**

- Restrict database access to authorised systems.
- Enforce strong authentication.
- Upgrade outdated database software.
- Monitor database login attempts.
- Avoid exposing database services unnecessarily.

**Analysis:**

The scan confirmed that a MySQL database service was accessible on port 3306. Identifying the database software and version helps a security analyst investigate potential weaknesses.

An open port does not automatically mean that database information is accessible.

**Learning Outcome:**

Learned how to identify database services and software versions using Nmap and recognise potential database security risks.

**Screenshot Evidence:**

![MySQL Service Scan](screenshots/mysql-service-scan.png)

## Practical Exercise 9: SSH Service Investigation

**Objective:** Identify the SSH service and software version running on the Metasploitable 2 machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 22 -sV 192.168.56.104
```

**Results:**
- Port 22 was open.
- The detected service was SSH.
- The identified software was OpenSSH 4.7p1 Debian 8ubuntu1.
- SSH protocol version 2.0 was detected.
- The target operating system was identified as Linux.

**Security Finding:**

The detected OpenSSH version is old and should be reviewed for known security vulnerabilities. Weak authentication and unrestricted remote access may also expose SSH services to security risks.

**Recommendation:**

- Upgrade outdated SSH software.
- Enforce strong authentication.
- Restrict remote access to trusted systems.
- Monitor failed login attempts.
- Disable unnecessary remote access.

**Analysis:**

The scan confirmed that SSH was accessible on port 22. Identifying the SSH software and version helps a security analyst assess the remote-access service and investigate potential weaknesses.

An outdated version alone does not confirm that the system is vulnerable.

**Learning Outcome:**

Learned how to identify SSH services and software versions using Nmap and recognise potential remote-access security risks.

**Screenshot Evidence:**

![SSH Service Scan](screenshots/ssh-service-scan.png)

## Practical Exercise 10: SMB Service Investigation

**Objective:** Identify SMB-related services and the Samba software detected on the Metasploitable 2 machine.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
nmap -p 139,445 -sV 192.168.56.104
```

**Results:**
- Port 139 was open and identified as `netbios-ssn`.
- Port 445 was open and identified as `netbios-ssn`.
- Nmap identified Samba smbd in the 3.X–4.X version range.
- The detected workgroup was `WORKGROUP`.

**Security Finding:**

SMB services can expose shared files and resources if access controls are weak or misconfigured. The scan identified a Samba version range, but not an exact release, so further checks are required before assessing specific vulnerabilities.

**Recommendations:**
- Restrict SMB access to trusted systems.
- Review shared-folder permissions.
- Require strong authentication.
- Keep Samba software updated.
- Monitor unusual file-sharing activity.

**Analysis:**

The scan confirmed that SMB-related services were accessible on ports 139 and 445. Identifying these services helps a security analyst understand which file-sharing services are exposed. Further investigation is needed to determine which shares are accessible and what permissions apply.

**Learning Outcome:**

Learned how to identify SMB-related ports and Samba services using Nmap service detection and recognise potential file-sharing security risks.

**Screenshot Evidence:**

![SMB Service Scan](screenshots/smb-service-scan.png)

## Practical Exercise 11: Operating System Detection

**Objective:** Attempt to identify the operating system running on the Metasploitable 2 target using Nmap.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
sudo nmap -O 192.168.56.104
```

**Results:**
- The target host was up.
- Nmap identified several open services, including FTP, SSH, Telnet, HTTP, SMB, MySQL and PostgreSQL.
- Nmap attempted to identify the operating system.
- The scan returned possible guesses involving VirtualBox, QEMU and other devices.
- No exact operating system match was found.

**Security Finding:**

Nmap could not confidently identify the operating system because it could not find at least one open port and one closed port for reliable OS detection.

The operating system guesses were therefore inconclusive and should not be treated as confirmed results.

**Recommendation:**
- Verify the operating system using additional information from the target machine.
- Ensure the scan environment allows reliable OS fingerprinting.
- Do not treat estimated scanner results as confirmed facts.

**Analysis:**

This exercise demonstrated how Nmap attempts to identify operating systems through network fingerprinting. Although the target was reachable and several services were detected, the OS detection result was unreliable because the scan conditions were not ideal.

**Learning Outcome:**

Learned how to perform operating system detection with Nmap and understand why scan results sometimes require further verification.

**Screenshot Evidence:**

![OS Detection Scan](screenshots/os-detection-scan.png)

## Practical Exercise 12: Final Nmap Security Assessment

**Objective:** Perform a final security assessment of the Metasploitable 2 lab machine using Nmap to identify open ports, service versions, and possible security weaknesses.

**Target IP:** `192.168.56.104`

**Command Used:**
```bash
sudo nmap -sC -sV 192.168.56.104
```

### Key Results
- The target machine was online.
- Nmap identified 22 open TCP ports and 978 filtered ports.
- Services included FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, MySQL, PostgreSQL, VNC and others.
- Anonymous FTP login was allowed.
- SMTP supported the outdated SSLv2 protocol.
- SMB message signing was reported as disabled.
- Port 1524 exposed a Metasploitable root shell.
- Several services were running old software versions.

### Important Security Findings

1. **Port 1524 – Exposed root shell:** A critical risk in this intentionally vulnerable lab environment.
2. **Port 21 – Anonymous FTP:** Anonymous login was permitted.
3. **Port 23 – Telnet:** An insecure remote access protocol.
4. **SMTP – SSLv2 support:** An outdated encryption protocol.
5. **SMB – Message signing disabled:** A configuration weakness that requires review.
6. **Old service versions:** These require further vulnerability checks.

### Security Recommendations
- Disable unnecessary services.
- Restrict or disable anonymous FTP access.
- Replace Telnet with secure SSH access.
- Disable SSLv2 and use modern TLS.
- Enable SMB message signing where appropriate.
- Restrict access to database and NFS services.
- Keep software updated and monitor network activity.

### Analysis
The final scan provided a broader view of the target machine's attack surface. It revealed several security weaknesses and exposed services that could increase security risks. These findings relate to the deliberately vulnerable Metasploitable 2 lab. Identifying an old service version does not automatically prove that it is exploitable; further investigation would be required.

### Learning Outcome
I learned how to combine Nmap service detection and default scripts to identify network services, investigate security weaknesses, and recommend defensive measures.

### Screenshot Evidence

![Final Nmap Assessment 1](screenshots/final-nmap-assessment-1.png)

![Final Nmap Assessment 2](screenshots/final-nmap-assessment-2.png)

![Final Nmap Assessment 3](screenshots/final-nmap-assessment-3.png)

## Project Results

Successfully completed 12 practical Nmap exercises in an isolated cybersecurity lab environment.

Through this project, I gained hands-on experience in:

- Discovering network hosts and identifying open ports.
- Detecting running services and software versions.
- Investigating common network services such as FTP, SSH, HTTP, SMB, and MySQL.
- Identifying potential security weaknesses and misconfigurations.
- Analysing scan results and suggesting basic security improvements.

This project strengthened my understanding of network reconnaissance and provided practical experience that supports my ongoing development towards a SOC Analyst career.

## Security and Authorization
All scanning activities will be conducted against systems I own or have explicit permission to test.

## Learning Outcomes
This project will demonstrate my practical understanding of network reconnaissance and basic security assessment.

## Author
Mycolee SecureTech

Cybersecurity Student | SOC Analyst in Training

