# Splunk-SOC-Monitoring-Lab

## 📌 Project Overview

This project focuses on building a hands-on Security Operations Center (SOC) monitoring lab using Splunk Enterprise and Splunk Universal Forwarder. The objective is to collect, forward, monitor, and analyze system logs to understand security events, identify suspicious activities, and develop practical Security Information and Event Management (SIEM) skills.

## 🎯 Project Objectives

- Configure Splunk Enterprise for centralized log monitoring.
- Install and configure Splunk Universal Forwarder.
- Collect and forward Windows system event logs.
- Monitor system activities and security-related events.
- Analyze logs using Splunk Search Processing Language (SPL).
- Understand security event investigation and threat detection.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Splunk Enterprise | Centralized log monitoring and analysis |
| Splunk Universal Forwarder | Log collection and forwarding |
| Windows 11 | Log source |
| PowerShell | System administration and troubleshooting |
| Linux | Command-line and security fundamentals |
| SPL | Log searching and analysis |

## 🏗️ Lab Architecture

The lab follows a centralized log monitoring architecture.

```text
+---------------------------+
|      Windows 11           |
|                           |
|   Windows Event Logs      |
+-------------+-------------+
              |
              v
+---------------------------+
| Splunk Universal          |
| Forwarder                 |
|                           |
| Collects and forwards     |
| system logs               |
+-------------+-------------+
              |
              | Forwarded Logs
              v
+---------------------------+
|     Splunk Enterprise     |
|                           |
|  Log Indexing             |
|  Search & Analysis        |
|  Security Monitoring      |
+---------------------------+
```

## ⚙️ Implementation

### 1. Splunk Enterprise Setup
- Installed and configured Splunk Enterprise.
- Accessed the Splunk Web Interface.
- Configured the receiving port for incoming forwarded logs.

### 2. Splunk Universal Forwarder Configuration
- Installed Splunk Universal Forwarder on Windows.
- Configured the forwarder to communicate with Splunk Enterprise.
- Configured log forwarding through `outputs.conf`.

### 3. Log Collection
- Identified Windows Event Logs as a source of system activity.
- Configured log collection and forwarding.
- Verified incoming events in Splunk.

### 4. Log Analysis
- Explored collected events using Splunk Search Processing Language (SPL).
- Practiced filtering, searching, and analyzing system logs.
- Developed an understanding of security event monitoring.

## 🔍 Key Skills Developed

- SIEM Configuration and Monitoring
- Windows Event Log Analysis
- Log Collection and Forwarding
- Splunk Universal Forwarder Configuration
- Splunk Search Processing Language (SPL)
- Linux and PowerShell Fundamentals
- Security Monitoring and Event Investigation
- SOC Operations Fundamentals

## 📚 Learning Outcomes

- Understood the architecture and working principles of a SIEM platform.
- Gained practical experience with centralized log collection.
- Learned how to configure communication between Splunk Universal Forwarder and Splunk Enterprise.
- Developed foundational skills in log analysis and security monitoring.
- Improved understanding of real-world SOC workflows.

## 🚀 Future Enhancements

- Integrate Linux system logs into Splunk.
- Create dashboards for security monitoring.
- Configure alerts for suspicious activities.
- Investigate failed login attempts and unusual authentication patterns.
- Map detected activities to MITRE ATT&CK techniques.
- Develop basic security incident investigation workflows.

## 👨‍💻 Author

**Dhinakar**

Computer Science and Business Systems Undergraduate  
Aspiring SOC Analyst | Cybersecurity | Network Security

