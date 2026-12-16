# Cybersecurity Assessment of a Web Application

## Overview
A hands-on web application security assessment conducted using OWASP Juice Shop in a local Docker environment.

## Objective
To understand basic web application security testing, identify potential vulnerabilities, inspect HTTP communication, and document security findings.

## Tools Used
- Zorin OS 18
- Docker
- OWASP Juice Shop
- Nmap
- Wireshark
- cURL
- Firefox Developer Tools

## Key Activities and Findings

### 1. Network Reconnaissance
- Scanned the local application using Nmap.
- Identified port 3000 as open.
- Inspected listening network services.

### 2. HTTP Inspection
- Examined HTTP response headers using cURL.
- Identified security headers in the application response.
- Noted that Content-Security-Policy was not observed in the inspected response.

### 3. Network Traffic Analysis
- Captured application traffic using Wireshark.
- Analysed TCP and HTTP communication over the loopback interface.

### 4. SQL Injection Testing
- Tested the login functionality.
- Confirmed an SQL Injection authentication bypass that granted access to the administrator account.

### 5. XSS Testing
- Tested the search functionality using a benign JavaScript payload.
- No script execution was observed in the tested input.

## Scope and Limitations
- Testing was restricted to a local OWASP Juice Shop environment.
- Only selected application functionalities were assessed.
- The XSS test was limited to one input and payload.
- This project was not a comprehensive security audit.

## Learning Outcomes
- Basic web application security testing.
- Network reconnaissance and service detection.
- HTTP header inspection.
- Packet capture and traffic analysis.
- Understanding SQL Injection and XSS.
- Vulnerability documentation and remediation recommendations.

## Project Report
See `assessment-report.txt` for the complete assessment.

## Evidence
The original Wireshark packet capture is retained locally and is not included in this public repository.

