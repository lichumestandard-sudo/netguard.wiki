# Installation

## Requirements
- Python 3.10+
- Npcap (Windows only, required for ARP scanning and packet sniffing) - https://npcap.com/#download
- Administrator/root privileges (required for ARP scanning and packet sniffing)

## Steps

```bash
git clone https://github.com/lichumestandard-sudo/netguard.git
cd netguard
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Verify it works

```bash
python -m netguard.cli --help
```

You should see the list of available subcommands: discover, scan, banner, arp, sniff.
