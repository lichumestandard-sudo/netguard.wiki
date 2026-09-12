# Usage Guide

All commands are run as a Python module from the project root.

## Host Discovery
```bash
python -m netguard.cli discover 192.168.0.0/24
```
Sends a multithreaded ping sweep across the subnet and reports live hosts.

## Port Scanning
```bash
python -m netguard.cli scan 192.168.0.1 -p 1-1024
```
Multithreaded TCP connect scan. Accepts ranges (`1-1024`) or comma lists (`80,443,8080`).

## Banner Grabbing
```bash
python -m netguard.cli banner 192.168.0.1 80
```
Connects to a port and reads whatever the service announces (or sends an HTTP HEAD request for web ports).

## ARP Scanning
```bash
python -m netguard.cli arp 192.168.0.0/24
```
Discovers devices on the local network segment along with their MAC addresses. Requires Administrator/root and Npcap.

## Packet Sniffing
```bash
python -m netguard.cli sniff -c 20
```
Captures live packets and prints a protocol-aware summary of each. Requires Administrator/root and Npcap.

## Exporting Results
Add `-o <filename>` and `-f json` or `-f html` to discover, scan, banner, or arp commands:
```bash
python -m netguard.cli scan 192.168.0.1 -p 1-1024 -o report.html -f html
```
