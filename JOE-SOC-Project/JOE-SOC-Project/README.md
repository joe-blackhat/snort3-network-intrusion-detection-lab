# Snort 3 Network Intrusion Detection Lab

## Project Overview
A beginner-friendly cybersecurity lab demonstrating network traffic monitoring and signature-based intrusion detection using Snort 3.

## Lab Environment
- Host OS: Windows
- Virtualization: Oracle VirtualBox
- IDS VM: Ubuntu 24.04
- Test VM: Kali Linux
- IDS Engine: Snort 3.13.3
- Network: SNORT-LAB (Internal Network)

## Lab IP Addresses
- Kali Linux: 192.168.100.10
- Ubuntu IDS: 192.168.100.20

## Detection Rules
| SID | Detection |
|---|---|
| 1000001 | ICMP Ping |
| 1000002 | TCP SYN Scan |
| 1000003 | SSH Connection Attempt |

## Tests Performed
- ICMP ping detection
- TCP SYN scan detection
- SSH connection attempt detection
- Fragmented SYN scan test
- Slow SYN scan test

## Results
All five test categories generated the expected detection alerts in the controlled lab.

Snort configuration validation: 222 rules loaded, zero warnings.

## Evidence
See `evidence/final-alerts.txt` for captured Snort alert output.

## Limitations
This project uses Snort in passive IDS mode. It detects selected traffic patterns but does not block traffic. The tests do not prove protection against every evasion technique.

## Safety
All testing was performed between the project's own Kali and Ubuntu virtual machines on an isolated internal network.
