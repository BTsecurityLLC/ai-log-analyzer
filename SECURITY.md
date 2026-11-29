# Security Policy

## Project Information

- **Project:** AI Log Analyzer
- **Company:** BT Security LLC
- **Software type:** Proprietary cybersecurity software
- **Current status:** Planning & Research

## Supported Versions

| Version | Security Support | Status |
|---|---|---|
| 0.1.0 | Not yet available | Planned |
| Future versions | To be defined | Planned |

The project is currently in the research and architectural planning phase. No production-ready software has been released.

## Security Principles

The project will be developed according to the following principles:

- Security by Design
- Privacy by Design
- Defense in Depth
- Least Privilege
- Secure Software Development
- Data Confidentiality and Integrity
- Data Minimization
- Local Artificial Intelligence Processing
- Responsible Vulnerability Disclosure
- Continuous Security Improvement

## Reporting a Vulnerability

Security researchers and authorized users are encouraged to report potential vulnerabilities responsibly.

Where available, please use GitHub Private Vulnerability Reporting or contact BT Security LLC through an authorized private communication channel.

Vulnerability reports should include:

- Vulnerability description
- Affected software version
- Technical details
- Steps to reproduce the issue
- Potential security impact
- Suggested remediation, if available

Confidential vulnerability details must not be published through public GitHub Issues.

## Responsible Disclosure

Security researchers are requested to:

- Perform testing exclusively on authorized systems.
- Avoid accessing or modifying third-party data.
- Avoid disrupting production environments.
- Protect confidential investigation information.
- Allow reasonable time for investigation and remediation before public disclosure.

## Secure Log Processing

The platform will be designed to process potentially sensitive and malicious log data securely.

Planned security controls include:

- Secure EVTX, CSV, JSON and LOG file parsing
- Input validation
- File type validation
- File size restrictions
- Resource consumption limits
- Malformed log detection
- Protection against malicious file uploads
- Protection against log injection
- Prevention of unauthorized command execution
- Safe handling of untrusted log content

Imported log files must always be treated as untrusted input.

## Log Integrity and Digital Forensics

Planned integrity protection mechanisms include:

- SHA-256 hash calculation
- Original log file preservation
- Read-only analysis of original evidence
- Timestamp and time zone preservation
- Integrity verification
- Evidence acquisition documentation
- Investigation activity logging
- Traceability of data transformations
- Chain of custody documentation support

Original log files must not be modified during analysis.

Hash verification alone does not establish the authenticity or completeness of the original evidence.

## Artificial Intelligence Security

AI Log Analyzer aims to integrate locally hosted artificial intelligence models through Ollama.

Planned security safeguards include:

- Local AI processing
- Sensitive data anonymization
- Prompt injection protection
- AI output validation
- Human oversight
- AI model integrity verification
- Restricted AI service access
- Prevention of unauthorized external data transmission
- Restrictions on automated actions
- Secure AI configuration management

Log contents must be treated as untrusted data and must not override application security instructions.

AI-generated findings must not be considered definitive evidence of malicious activity without independent validation.

## Data Protection and Privacy

System logs may contain sensitive information, including:

- Usernames and account identifiers
- IP addresses
- Hostnames
- Authentication events
- Personal information
- Network configuration details
- System configuration details
- Application activity
- Authentication tokens and credentials
