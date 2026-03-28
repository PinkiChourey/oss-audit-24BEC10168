# OSS Audit Project - 24BEC10168

**Author:** Pinki Chourey
**Registration Number:** 24BEC10168
**Course:** Open Source Software

**Chosen Software:** Python (PSF License)

---

## Project Overview

This project is an **Open Source Software (OSS) audit** designed to analyze:

1. **System Identity Report**
2. **FOSS Package Inspection (Python)**
3. **Disk and Permission Audit**
4. **Log File Analysis**
5. **Open Source Manifesto Generator**

Each script is modular and can be executed individually, making the project easy to run and extend.

---

## Repository Structure
oss-audit-24BEC10168/
├── script1_system_identity.sh
├── script2_foss_package.sh
├── script3_disk_permission.sh
├── script4_log_analyzer.sh
├── script5_manifesto_generator.sh
└── README.md

---

## Prerequisites

- **Operating System:** Ubuntu 22.04 (or any Debian-based Linux)
- **Bash Shell** installed (default in Ubuntu)
- **Python3** installed
- Access to terminal with `sudo` privileges (for certain system checks)

---

## Step-by-Step Setup

1. **Clone the repository** to your local machine:

```bash
git clone https://github.com/PinkiChourey/oss-audit-24BEC10168.git
cd oss-audit-24BEC10168

2. Make the scripts executable:

```bash
chmod +x script1_system_identity.sh
chmod +x script2_foss_package.sh
chmod +x script3_disk_permission.sh
chmod +x script4_log_analyzer.sh
chmod +x script5_manifesto_generator.sh

3. Run the scripts as needed:
./script1_system_identity.sh
./script2_foss_package.sh
./script3_disk_permission.sh
./script4_log_analyzer.sh /var/log/dpkg.log python
./script5_manifesto_generator.sh


4. After running, check the generated files (like manifesto_pinki.txt) or terminal outputs for results.

Notes
Make sure you have sudo privileges for certain scripts that check system info.
The log analyzer script accepts two optional arguments: log file path and keyword. Defaults are /var/log/dpkg.log and python.
Scripts are modular — you can run them independently.


