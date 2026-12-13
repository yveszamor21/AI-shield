# AI Shield — Home Lab

A home network defense lab built step by step on Kali Linux. The goal: watch my own network traffic for suspicious activity, document what the tools see, and learn how a SOC analyst investigates alerts.

## Status (December 13, 2026)

- [x] Lab folder created on Kali Linux (`~/Ai-shield`)
- [x] Suricata 8.0.8 installed and verified
- [ ] Identify the network interface to monitor
- [ ] Test the Suricata configuration safely
- [ ] Generate a harmless test event and capture the first alert
- [ ] Add Pi-hole DNS filtering for the whole home network
- [ ] Document findings and lessons learned

Suricata is installed but **not running yet**. The next step is configuration testing before enabling monitoring, so the lab stays stable and reversible.

## Evidence

### 1. Lab folder created

![Lab folder](screenshots/01-lab-folder.jpg)

### 2. Suricata installation

![Suricata install](screenshots/02-suricata-install.jpg)

### 3. Version verification

![Suricata version](screenshots/03-suricata-version.jpg)

Verified output:

```text
$ suricata -V
This is Suricata version 8.0.8 RELEASE
```

## Commands used

```bash
mkdir Ai-shield
cd Ai-shield
pwd
sudo apt update
sudo apt install suricata
suricata -V
```

## What I learned so far

- `pwd` shows the current directory; `ls` lists files; `mkdir` creates a folder; `cd` moves into it.
- Programs do not install inside a project folder — the folder is the lab notebook, and `apt` is the package manager that installs software.
- A disabled service after installation is normal: installing a security tool and turning it on are two separate, deliberate steps.
- Screenshots are evidence. Before publishing, check them for passwords, private IP addresses, and other sensitive details.

## Safety

This lab monitors only my own home network and devices. No third-party systems are tested.
