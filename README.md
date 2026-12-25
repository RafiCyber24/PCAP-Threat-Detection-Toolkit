<div align="center">

# 🛡️ PCAP Threat Detection Toolkit

### 🔍 Python-Based Network Forensics & Security Analysis

**A Python-powered cybersecurity toolkit for analysing network traffic, identifying suspicious activity, and supporting digital forensic investigations.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-red)
![Network Forensics](https://img.shields.io/badge/Focus-Network%20Forensics-purple)
![Status](https://img.shields.io/badge/Status-Academic%20Project-green)

**Developed at Nottingham Trent University**

---

[Overview](#-overview) •
[Features](#-key-features) •
[Technologies](#-technologies-used) •
[Installation](#-installation--setup) •
[Limitations](#-project-limitations) •
[Contributors](#-contributors)

</div>

## 📖 Overview

The **PCAP Threat Detection Toolkit** is a Python-based cybersecurity project designed to analyse **Packet Capture (PCAP) files** and identify potential network security threats.

The toolkit consists of **five interconnected Python tools** that extract, analyse, and interpret network traffic data to support cybersecurity investigations.

By combining packet inspection, suspicious domain detection, IP reputation analysis, and HTTP traffic examination, the project demonstrates practical techniques used in **network forensics, threat detection, and incident investigation**.

> 🎓 **Academic Project**
>
> Developed as part of a group coursework assessment for the **Cyber Security (ISYS20301)** module at **Nottingham Trent University**.

---

## ✨ Key Features

The toolkit provides five specialised network analysis components.

### 🔹 1. PCAP Global Header Analyzer

Examines the structure and metadata of PCAP files to understand how network traffic was captured.

**Capabilities:**

- Extracts and examines the **24-byte PCAP global header**.
- Identifies the file format and byte order (endianness).
- Retrieves version numbers, snapshot length, and data link type.
- Helps validate the structure of PCAP files.

**🔎 Security Value:** Provides essential information about packet capture settings before detailed network analysis.

---

### 🔹 2. DHCP Frame Analyzer

Investigates DHCP traffic to identify network devices and understand their configuration.

**Capabilities:**

- Identifies the first DHCP packet in a PCAP file.
- Extracts source and destination IP addresses.
- Retrieves MAC addresses and device hostnames.
- Converts packet timestamps into human-readable formats.
- Supports network device identification.

**🔎 Security Value:** Helps investigators understand device activity and identify network configuration information.

---

### 🔹 3. Suspicious Domain Analyzer

Identifies potentially suspicious domain names within captured network traffic.

**Capabilities:**

- Detects domains using the `.top` top-level domain.
- Uses regular expressions to identify domain patterns.
- Resolves domain names into associated IP addresses.
- Integrates the **AbuseIPDB API** for IP reputation analysis.
- Generates reports highlighting potential security risks.

**🔎 Security Value:** Supports the identification of suspicious network communications and domains requiring further investigation.

> ⚠️ **Note:** A `.top` domain is not automatically malicious. Detection results should be verified using additional security evidence.

---

### 🔹 4. Search Engine Inspector

Analyses visible HTTP traffic to identify search engine activity and browsing patterns.

**Capabilities:**

- Examines HTTP traffic using **PyShark**.
- Identifies search engine activity.
- Extracts HTTP request information.
- Examines visible search queries and browsing patterns.
- Supports investigation of potential security incidents.

**🔎 Security Value:** Helps investigators understand web activity recorded within network captures.

> 🔒 **Note:** Encrypted HTTPS traffic limits the visibility of search queries and browsing content.

---

### 🔹 5. Integrated Security Analysis Tool

Combines the individual analysis modules into a unified cybersecurity application.

**Capabilities:**

- Integrates the different PCAP analysis components.
- Provides an interactive menu-driven interface.
- Uses colour-coded console output.
- Supports graphical PCAP file selection through **Tkinter**.
- Generates security findings and reports.

**🔎 Security Value:** Simplifies network traffic investigation by providing multiple analysis capabilities within one application.

---

## 🛠️ Technologies Used

The project combines Python libraries, network analysis tools, and external security intelligence services.

| Technology | Purpose |
|:---|:---|
| 🐍 **Python** | Core programming language |
| 📦 **Scapy** | Network packet inspection and analysis |
| 🔍 **PyShark** | HTTP traffic analysis |
| 🌐 **Wireshark / TShark** | Packet capture and protocol analysis |
| 🛡️ **AbuseIPDB API** | IP reputation and threat intelligence |
| 🧩 **Regular Expressions** | Suspicious domain pattern detection |
| 🖥️ **Tkinter** | Graphical PCAP file selection |
| 🔗 **Socket** | DNS resolution |
| ⚙️ **Struct** | Binary PCAP header analysis |

---

## 📁 Project Structure

The recommended repository structure is:

```text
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
```

### 📄 Main Project Files

| File | Description |
|:---|:---|
| `Global Header Analyzer.py` | Examines PCAP file headers and metadata |
| `DHCP Frame Analyzer.py` | Extracts DHCP packet information |
| `Top Domain Analyzer.py` | Identifies suspicious `.top` domains |
| `Search Engine Inspector.py` | Analyses visible HTTP search activity |
| `Final Security Tool.py` | Integrates the individual analysis tools |

> **Note:** The repository structure above is recommended. Include only files that are present in the published project.

---

## 🚀 Installation & Setup

Follow the steps below to set up the project locally.

### ✅ Prerequisites

Before running the toolkit, ensure you have:

- Python 3 installed.
- Git installed.
- TShark installed for PyShark functionality.
- A PCAP file available for analysis.
- An internet connection for external reputation checks.
- An AbuseIPDB API key for IP reputation analysis.

### Step 1: Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/YOUR-USERNAME/PCAP-Threat-Detection-Toolkit.git
```

### Step 2: Navigate to the Project Directory

```bash
cd PCAP-Threat-Detection-Toolkit
```

### Step 3: Install Python Dependencies

Install the required Python packages:

```bash
pip install scapy pyshark requests
```

> **Important:** PyShark requires TShark to be installed separately.

### Step 4: Configure AbuseIPDB

1. Visit [AbuseIPDB](https://www.abuseipdb.com/).
2. Create an account or sign in.
3. Obtain your API key.
4. Configure the application to use the API key securely.

**Recommended environment variable:**

```bash
export ABUSEIPDB_API_KEY="your_api_key_here"
```

> 🔐 **Security Reminder:** Never upload API keys, passwords, or other sensitive credentials to a public GitHub repository.

The Python application must be configured to read this environment variable for the setting to work.

### Step 5: Run the Application

Launch the integrated security analysis tool:

```bash
python "Final Security Tool.py"
```

### Step 6: Analyse a PCAP File

Once the application starts:

1. Select the PCAP file you want to investigate.
2. Choose an analysis option from the interactive menu.
3. Allow the selected analysis to process the captured traffic.
4. Review the extracted information and security findings.
5. Examine any generated reports for potential threats.

> **Note:** These setup instructions are based on the project documentation and should be verified against the actual source code.

---

## 🔬 Network Analysis Workflow

The toolkit follows a structured network forensic investigation process.

**1. PCAP File Selection**

Select a network packet capture file for investigation.

⬇️

**2. Packet Structure Analysis**

Examine PCAP metadata and capture configuration.

⬇️

**3. Network Traffic Inspection**

Extract DHCP information, domain names, and visible HTTP activity.

⬇️

**4. Threat Intelligence Analysis**

Investigate suspicious domains and check associated IP reputation.

⬇️

**5. Security Reporting**

Present findings to support further investigation and manual assessment.

---

## ⚠️ Project Limitations

Although the toolkit provides useful network forensic capabilities, several limitations should be considered.

| Limitation | Description |
|:---|:---|
| **Limited Domain Coverage** | Suspicious domain detection primarily focuses on `.top` domains. |
| **Encrypted Traffic** | HTTPS encryption limits visibility into browsing content. |
| **DHCP Analysis** | Only the first detected DHCP packet is examined. |
| **Performance** | Large PCAP files may cause memory and processing issues. |
| **Rule-Based Detection** | Detection relies on predefined patterns and reputation information. |
| **Manual Verification** | Security findings require human interpretation to reduce false positives. |
| **API Dependency** | IP reputation checks depend on external API availability. |

These limitations provide opportunities for future development and improvements.

---

## 🔮 Future Improvements

Potential enhancements include:

- [ ] **Expanded Domain Detection:** Support additional suspicious domain extensions.
- [ ] **Machine Learning:** Introduce anomaly detection techniques.
- [ ] **Performance Optimisation:** Improve processing of large PCAP files.
- [ ] **Visual Dashboard:** Develop graphical network traffic visualisations.
- [ ] **Threat Correlation:** Combine findings from different analysis modules.
- [ ] **Improved Error Handling:** Strengthen application reliability.
- [ ] **Secure API Management:** Improve credential handling and configuration.
- [ ] **Enhanced Reporting:** Introduce additional report formats.

---

## 🎯 Skills Demonstrated

This project demonstrates practical experience in:

- **Network Security:** g modular security analysis tools.
- **Threat Detection:** Identifying suspicious domains and network activity.
- **Threat Intelligence:** Integrating external IP reputation information.
- **Protocol Analysis:** Investigating DHCP and HTTP traffic.
- **Security Reporting:** Documenting findings from network investigations.
- **Team Collaboration:** Contributing to a group cybersecurity development project.

---

## 👥 Contributors

This toolkit was developed collaboratively as part of a university cybersecurity coursework project.

| Contributor |
|:---|
| **R Rafi** |
| Lavan S |
| Arunramanan Muruganantham |
| Shafi Mahmud |

**🏫 Institution:** Nottingham Trent University

**📚 Module:** Cyber Security (ISYS20301)

**💻 Project Type:** Group Cybersecurity Coursework

---

## ⚖️ Disclaimer

This project was developed for **educational and cybersecurity research purposes**.

The toolkit is intended for analysing network traffic obtained with appropriate authorisation.

The analysis results should not be treated as definitive evidence of malicious activity without further investigation.

---

<div align="center">

### 🛡️ PCAP Threat Detection Toolkit

**Exploring Network Traffic | Identifying Potential Threats | Supporting Digital Forensic Investigations**

Developed as part of a cybersecurity group project at **Nottingham Trent University**.

⭐ If you find this project useful, consider starring the repository!

</div>
