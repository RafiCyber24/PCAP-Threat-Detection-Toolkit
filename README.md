PCAP Threat Detection Toolkit
Python-Based Network Forensics and Security Analysis
Overview

The PCAP Threat Detection Toolkit is a Python-based cybersecurity project developed to analyse network packet capture (PCAP) files and identify potential security threats.

The project consists of five interconnected Python tools designed to extract, analyse, and interpret network traffic data.

It combines packet inspection, suspicious domain detection, IP reputation analysis, and HTTP traffic investigation to support network forensic investigations and security monitoring.

This project was developed as part of a university group coursework assessment for the Cyber Security (ISYS20301) module at Nottingham Trent University.

Key Features
1. PCAP Global Header Analyzer
Extracts and examines the 24-byte PCAP global header.
Identifies file format and byte order.
Extracts version numbers, snapshot length, and data link type.
Helps validate PCAP file structure.
2. DHCP Frame Analyzer
Identifies the first DHCP packet within a PCAP file.
Extracts source and destination IP addresses.
Retrieves MAC addresses and device hostnames.
Converts packet timestamps into readable formats.
Supports network device identification.
3. Suspicious Domain Analyzer
Detects potentially suspicious .top domains.
Uses regular expressions to identify domain patterns.
Resolves domain names into IP addresses.
Integrates the AbuseIPDB API for IP reputation analysis.
Generates reports highlighting potential security risks.
4. Search Engine Inspector
Analyses HTTP traffic using PyShark.
Identifies search engine activity.
Extracts HTTP request information.
Examines search queries and browsing patterns visible in captured traffic.
Supports investigation of potential security incidents.
5. Integrated Security Analysis Tool
Combines all analysis modules into one application.
Provides an interactive menu-driven interface.
Uses colour-coded console output.
Supports PCAP file selection through Tkinter.
Generates security findings and reports.
Technologies Used
Technology	Purpose
Python	Core programming language
Scapy	Network packet inspection
PyShark	HTTP traffic analysis
Wireshark/TShark	Packet capture and protocol analysis
AbuseIPDB API	IP reputation checking
Regular Expressions	Suspicious domain detection
Tkinter	Graphical file selection
Socket	DNS resolution
Struct	Binary PCAP header analysis
Project Structure
PCAP-Threat-Detection-Toolkit/
│
├── Global Header Analyzer.py
├── DHCP Frame Analyzer.py
├── Top Domain Analyzer.py
├── Search Engine Inspector.py
├── Final Security Tool.py
│
├── README.md
├── requirements.txt
├── .gitignore
│
└── LICENSE

This is the recommended repository structure. Include only files that are actually present, and add the supporting files before publishing.

Installation

1. Clone the repository

git clone https://github.com/YOUR-USERNAME/PCAP-Threat-Detection-Toolkit.git

2. Navigate to the project directory

cd PCAP-Threat-Detection-Toolkit

3. Install Python dependencies

pip install scapy pyshark requests

PyShark also requires TShark to be installed separately.

4. Configure AbuseIPDB

Obtain an API key from AbuseIPDB.

Configure the application to read the key from an environment variable rather than storing it directly in source code.

5. Run the application

python "Final Security Tool.py"

Select a PCAP file and choose an analysis option from the menu.

These instructions are based on the coursework description and should be tested against the actual Python scripts before publication.

Project Limitations
Suspicious domain detection primarily focuses on .top domains.
Encrypted HTTPS traffic limits visibility into browsing activity.
DHCP analysis focuses on the first detected DHCP packet.
Large PCAP files may cause performance issues.
Threat detection relies on predefined rules and reputation information.
Results require manual verification to distinguish threats from false positives.
Future Improvements
Expand detection to additional suspicious domain extensions.
Introduce machine learning for anomaly detection.
Improve support for large PCAP files.
Add visual dashboards for network traffic analysis.
Implement advanced threat correlation.
Improve error handling and API key management.
Contributors

Developed as a group cybersecurity coursework project by:

R Rafi
Lavan S
Arunramanan Muruganantham
Shafi Mahmud

Institution: Nottingham Trent University
Module: Cyber Security (ISYS20301)

Disclaimer

This project was developed for educational and cybersecurity research purposes.

It is intended for analysing network traffic obtained with appropriate authorisation.
