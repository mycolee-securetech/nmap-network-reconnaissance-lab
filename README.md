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

## Security and Authorization
All scanning activities will be conducted against systems I own or have explicit permission to test.

## Learning Outcomes
This project will demonstrate my practical understanding of network reconnaissance and basic security assessment.

## Author
Mycolee SecureTech

Cybersecurity Student | SOC Analyst in Training

