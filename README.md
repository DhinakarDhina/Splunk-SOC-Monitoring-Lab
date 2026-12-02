# Splunk SOC Monitoring Lab

## Project Overview

The Splunk SOC Monitoring Lab is a hands-on Security Operations Center monitoring project designed to collect, centralize and analyze security logs from Windows and Linux environments using Splunk Enterprise.

The project simulates a basic Security Operations Center environment in which endpoint logs are forwarded to a centralized monitoring platform for security visibility and investigation.

## Objectives

- Configure a centralized Splunk Enterprise monitoring environment.
- Collect Linux authentication and system logs.
- Forward Windows Security Event Logs using Splunk Universal Forwarder.
- Centralize logs using a dedicated Splunk index.
- Explore Windows security events and Linux authentication activities.
- Develop security detection searches and incident investigation workflows.

## Lab Architecture

**Monitoring Server:** Ubuntu Linux (WSL2)  
**Monitoring Platform:** Splunk Enterprise 10.6.2.5  
**Windows Endpoint:** Windows 11  
**Log Forwarder:** Splunk Universal Forwarder  
**Receiving Port:** 9997  
**Splunk Web Port:** 8000  
**Splunk Index:** soc_logs

### Log Collection Architecture

Windows 11 → Splunk Universal Forwarder → Ubuntu Splunk Enterprise

Ubuntu Linux → Local Log Monitoring → Ubuntu Splunk Enterprise

## Implemented Components

### 1. Splunk Enterprise Installation
- Installed Splunk Enterprise on Ubuntu Linux.
- Configured and verified Splunk Web access.
- Created a dedicated index named `soc_logs`.
- Enabled receiving on TCP port 9997.

### 2. Linux Log Monitoring

Configured the following Linux log sources:

| Log Source | Sourcetype | Purpose |
|---|---|---|
| `/var/log/auth.log` | `linux_secure` | Authentication and privilege-related activity |
| `/var/log/syslog` | `syslog` | General system events |

### 3. Windows Security Log Monitoring

- Configured Splunk Universal Forwarder on Windows 11.
- Configured forwarding to the Ubuntu Splunk receiver.
- Enabled Windows Security Event Log collection.
- Verified Windows events in the centralized `soc_logs` index.

Windows log source: `WinEventLog:Security`

Observed sourcetype: `XmlWinEventLog:Security`

## Log Ingestion Verification

### Linux Authentication Logs

```spl
index=soc_logs sourcetype=linux_secure
```

### Linux System Logs

```spl
index=soc_logs sourcetype=syslog
```

### Windows Security Logs

```spl
index=soc_logs sourcetype=XmlWinEventLog:Security
```

### Log Source Statistics

```spl
index=soc_logs
| stats count by host, source, sourcetype
```

## Project Status

| Component | Status |
|---|---|
| Splunk Enterprise installation | Completed |
| Linux authentication monitoring | Completed |
| Linux system log monitoring | Completed |
| Windows Universal Forwarder configuration | Completed |
| Windows Security event collection | Completed |
| Initial log ingestion verification | Completed |
| Security detection searches | In progress |
| Alerts and dashboards | Planned |
| Incident investigation reports | Planned |

## Tools and Technologies

- Splunk Enterprise
- Splunk Universal Forwarder
- Ubuntu Linux
- Windows 11
- Windows Security Event Logs
- Linux System Logs
- Splunk Search Processing Language
- Windows Subsystem for Linux 2

## Future Improvements

- Develop failed login detection searches.
- Investigate repeated authentication failures.
- Configure security alerts.
- Build a SOC monitoring dashboard.
- Perform controlled security event investigations.
- Document incident investigation reports.

## Learning Outcomes

This project provides practical exposure to centralized log collection, endpoint monitoring, Splunk configuration, Windows Security Event Logs, Linux authentication logs and foundational security monitoring workflows.

---

**Project Category:** Cybersecurity | Security Operations Center | Security Information and Event Management

**Status:** Ongoing hands-on learning project.
ty | Network Security

