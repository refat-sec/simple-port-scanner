# Simple Port Scanner

A lightweight TCP port scanner written in Python for basic network reconnaissance and security learning. It checks a predefined list of common ports on a target domain or IP address and reports whether each port is open or closed.

## Features
- Scans common network ports (`21`, `22`, `23`, `25`, `53`, `80`, `443`, `8080`)
- Uses Python's built-in `socket` library (no third-party dependencies required)
- Configurable timeout (`1` second per port) for faster scanning
- Clear console output indicating open (`[+]`) and closed (`[-]`) ports

## Requirements
- Python 3.x

## Usage
1. Clone or download the repository:
   ```bash
   git clone [https://github.com/refat-sec/simple-port-scanner.git](https://github.com/refat-sec/simple-port-scanner.git)
   cd simple-port-scanner

1. Run the script:
python3 port_scanner.py

2. Enter the target domain or IP address when prompted:
Enter target domain or IP (e.g., scanme.nmap.org): scanme.nmap.org

Disclaimer
This tool is intended strictly for educational purposes, security learning, and authorized testing on systems or networks you own or have explicit permission to test. Unauthorized port scanning may violate laws or network policies.
