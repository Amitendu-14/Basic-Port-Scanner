# Basic Port Scanner

A Python-based cybersecurity project that scans a target system to identify open and closed ports.

## Project Description
Port scanning is one of the first steps in network security assessment.  
This project checks a range of ports on a target IP address and identifies whether each port is open or closed.

## How It Works
- The user enters a target IP address
- The user specifies a port range
- The program attempts to establish a TCP connection to each port
- If the connection is successful, the port is marked as OPEN
- Otherwise, the port is marked as CLOSED

## Technologies Used
- Python 3
- Socket programming
- TCP/IP networking

## How to Run the Project
```bash
cd Desktop/Basic-Port-Scanner
python3 basic_port_scanner.py
