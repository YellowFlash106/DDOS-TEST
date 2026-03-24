 # Simple DDoS Test Tool (Student Project)

**⚠️ For educational use only — test only on systems you own.**

This repository contains a minimal Python program created as a student project to demonstrate and study basic TCP and HTTPS flood techniques in a controlled, legal environment.

## Features
- TCP flood: send random TCP payloads to a target IP/port.
- HTTPS/HTTP flood: issue repeated GET requests to a target URL.

## Prerequisites
- Python 3.x
- `requests` (for HTTPS/HTTP mode)

## Installation
- On typical systems: `pip install requests`
- On Termux: run the included `install.sh` script.

## Usage
- Run the script and follow prompts:

```bash
python3 ddos.py
```

When prompted, choose `tcp` or `https`, provide the target (IP/port or URL), and the number of threads.

## Notes
- This code is for learning purposes only. Do not use it to attack or disrupt systems you do not own or have explicit permission to test.

Created by a student for coursework and learning.
