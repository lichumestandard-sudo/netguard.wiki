# Architecture

NetGuard is organized as a Python package with one module per feature, all wired together through a single CLI entry point.

## Design Notes
- Host discovery and port scanning use ThreadPoolExecutor for concurrency, since these are I/O-bound operations well suited to threads over processes.
- ARP scanning and packet sniffing rely on scapy, which requires raw socket access, hence the Administrator/root and Npcap requirements on Windows.
- Input validation is centralized in validators.py so every command fails gracefully with a clear message instead of a raw traceback.
