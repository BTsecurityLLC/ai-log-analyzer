# AI Log Analyzer

**AI-Powered Log Analysis, Anomaly Detection and Security Event Investigation**

Developed by **BT Security LLC**.

## Overview

AI Log Analyzer is a cybersecurity software project designed to analyze Windows and Linux system logs, identify suspicious activities, detect anomalies and provide intelligent security assessments.

The platform aims to combine traditional log analysis, security event correlation and locally hosted artificial intelligence models to support cybersecurity professionals, system administrators and Security Operations Centers (SOC).

## Planned Features

### Windows Log Analysis

- Windows Event Log analysis
- EVTX file import
- Security event identification
- Failed authentication detection
- Suspicious login activity detection
- User account modification analysis
- Privilege escalation indicators
- System and application event analysis

### Linux Log Analysis

- Syslog analysis
- Journald log analysis
- SSH authentication monitoring
- Failed login detection
- Sudo activity analysis
- System service event analysis
- Suspicious system activity identification

### Log Processing

- EVTX, CSV, JSON and LOG file import
- Log parsing and normalization
- Timestamp normalization
- Event categorization
- Event filtering and searching
- Duplicate event identification
- Security event correlation
- Statistical analysis

### Anomaly Detection

- Unusual authentication patterns
- Brute-force attack indicators
- Abnormal event frequency
- Suspicious administrative activities
- Unexpected system behavior
- Security event severity classification
- Risk scoring

### Artificial Intelligence

- Local AI integration through Ollama
- AI-powered security event analysis
- Natural language explanations
- Suspicious activity classification
- Incident investigation summaries
- Remediation recommendations
- AI-assisted event correlation
- Security risk assessment

### Security Dashboard

- Interactive web-based interface
- Security event visualization
- Event severity distribution
- Authentication activity statistics
- Security event timelines
- Investigation history
- Advanced filtering
- Security report generation

## Proposed Technologies

| Technology | Purpose |
|---|---|
| Python | Core analysis engine |
| Pandas | Log processing and statistical analysis |
| Streamlit | Web-based graphical interface |
| Ollama | Local artificial intelligence |
| Python-evtx | Windows EVTX file parsing |
| SQLite | Event and investigation storage |
| Docker | Application deployment |
| Plotly | Interactive data visualization |

## Proposed Architecture

The platform will be based on a modular architecture consisting of:

1. **Data Sources:** Windows and Linux logs.
2. **Data Ingestion:** Log import, parsing and validation.
3. **Processing Engine:** Normalization and event categorization.
4. **Detection Engine:** Anomaly detection and security rules.
5. **AI Analysis Engine:** Local AI processing through Ollama.
6. **Data Storage:** Security events and investigation results.
7. **Presentation Layer:** Streamlit dashboard and security reports.

## Project Objectives

- Simplify Windows and Linux log analysis.
- Automate preliminary security investigations.
- Reduce manual log analysis activities.
- Identify potentially malicious system activities.
- Improve security event visibility.
- Provide understandable AI-generated security explanations.
- Protect sensitive information through local AI processing.
- Support SOC and MSSP operations.

## Target Audience

- IT System Administrators
- Cybersecurity Analysts
- SOC Analysts
- Incident Response Teams
- Digital Forensics Professionals
- Managed Security Service Providers
- IT Security Managers

## Development Roadmap

| Version | Development Phase |
|---|---|
| v0.1.0 | Initial log analysis prototype |
| v0.2.0 | Windows and Linux log processing |
| v0.3.0 | Anomaly detection and event correlation |
| v0.4.0 | Local artificial intelligence integration |
| v0.5.0 | Advanced dashboard and reporting |
| v1.0.0 | Integrated security log analysis platform |

## Future Integrations

- Wazuh
- Zabbix
- SIEM platforms
- Syslog servers
- Windows Event Forwarding
- REST API
- SOC and MSSP platforms

## Security and Privacy

The platform will be developed according to the following principles:

- Security by Design
- Privacy by Design
- Local AI processing
- Data minimization
- Secure log storage
- Sensitive data anonymization
- Access control
- Audit logging
- Prompt injection protection
- Human validation of AI-generated findings

System logs may contain confidential information, personal data and authentication details.

Log data must be treated as untrusted input and processed only within authorized environments.

Original log files should be preserved without modification when required for forensic investigations.

## Project Status

**Planning & Research**

The project is currently in the research and architectural planning phase.

All described features and integrations represent planned capabilities and are subject to development, testing and security validation.

## Software Availability

This public repository is dedicated to:

- Project documentation
- Technical specifications
- Development roadmap
- Architecture diagrams
- Feature descriptions
- Demonstration materials
- Project updates

The software and its source code are proprietary and are not publicly available.

## Disclaimer

This project is intended exclusively for authorized defensive cybersecurity activities, system administration, security monitoring and incident investigation.

Automated findings and AI-generated assessments may contain inaccuracies and require independent professional validation.

## About BT Security LLC

BT Security LLC focuses on managed cybersecurity services, security research, threat intelligence, security automation and cybersecurity software development.

## Copyright and Intellectual Property

Copyright © 2026 BT Security LLC.

All rights reserved.

This project is proprietary software and is not distributed under an open-source license.
