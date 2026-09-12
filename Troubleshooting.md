# Troubleshooting

## Permission denied on ARP scan or sniff
ARP scanning and packet sniffing need raw socket access. On Windows, run Git Bash as Administrator. On Linux/macOS, use sudo.

## OSError mentioning Npcap on Windows
Install Npcap from npcap.com and make sure "Install Npcap in WinPcap API-compatible Mode" is checked during setup.

## Discovery finds 0 hosts
Double-check your subnet matches your actual network. Run ipconfig (Windows) or ifconfig/ip a (Linux/macOS) and use the subnet shown for your active adapter.

## ARP scan finds fewer devices than ping sweep
This can happen if scapy picks a different network interface than your primary adapter, especially on machines with multiple virtual or physical adapters.

## python3 command not found on Windows
Windows Python installs typically register as python, not python3. Use python instead, or reinstall from python.org with "Add python.exe to PATH" checked.
