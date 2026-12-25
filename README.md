# Raspberry Pi 3 Home Lab: Headless Linux Server & DNS Sinkhole

## Overview
This project documents the deployment, hardening, and configuration of a headless Linux server running on a **Raspberry Pi 3 Model B**. The goal of this home lab is to build practical experience in Linux system administration, network engineering, DNS-level traffic filtering, and real-world infrastructure troubleshooting.

---

## Architecture & Hardware
* **Hardware:** Raspberry Pi 3 Model B (connected via wired `eth0` Ethernet for low latency and stability)
* **Operating System:** Raspberry Pi OS Lite (64-bit Debian-based headless environment)
* **Workstation:** Fedora Linux Workstation (managed remotely via SSH)
* **Network Topology:** Client devices (Fedora workstation, Windows desktop, iOS mobile) route DNS queries to the Raspberry Pi (`192.168.12.122`) behind a T-Mobile Home Internet gateway (`192.168.12.1`).

```text
[Client Devices: Fedora / Windows / iOS]
        │
        ├── DNS Queries (Port 53) ──▶ [Raspberry Pi 3: Pi-hole (192.168.12.122)]
        │                                       │
        │                              (Blocks Ads/Trackers)
        │                                       │
        └── Standard Traffic ───────────────────┴──▶ [ISP Gateway (192.168.12.1)] ──▶ Internet
```

---

## Key Implementation Steps

### 1. Headless Provisioning & SSH Hardening
* Deployed **Raspberry Pi OS Lite** without a desktop environment to conserve system resources (1 GB RAM) and minimize the attack surface.
* Generated an **Ed25519 SSH key pair** (`ssh-keygen -t ed25519`) on the Fedora workstation and deployed the public key (`ssh-copy-id`) to eliminate password-based logins.
* Configured a local `~/.ssh/config` host alias (`ssh pi`) for streamlined remote administration.

### 2. Static IP Configuration via NetworkManager
* Identified network interfaces using `ip -br a` and `nmcli connection show` to separate wired (`eth0`) and wireless (`wlan0`) traffic.
* Configured a permanent static IPv4 address (`192.168.12.122/24`) directly on the `netplan-eth0` profile using `nmcli` to ensure DNS routing remains consistent across system reboots.

### 3. DNS Sinkhole Deployment (Pi-hole)
* Installed **Pi-hole** bound to the `eth0` interface with upstream DNS resolution pointed to privacy-focused resolvers (Cloudflare / Quad9).
* Verified DNS interception and sinkholing from the command line using `resolvectl status` and `nslookup doubleclick.net` (confirming `0.0.0.0` sinkhole responses).

---

## Troubleshooting & Lessons Learned
* **ISP Gateway Limitations:** Discovered that the ISP-provided gateway restricts custom LAN DNS and DHCP reservation settings. Resolved this by assigning a static IP directly on the Linux host via `nmcli` and configuring manual DNS settings across client endpoints without introducing conflicting DHCP servers.
* **iOS FaceTime & Private Relay Conflicts:** Diagnosed connectivity issues with Apple FaceTime after enabling DNS filtering. Identified that iCloud Private Relay (`https://icloud.com`) and specific Apple relay domains were being blocked or disrupted by custom DNS, resolving the issue through Query Log analysis, selective domain whitelisting, and adjusting iOS *Limit IP Address Tracking* settings.
* **IPv6 DNS Bypass:** Observed that dual-stack clients could bypass IPv4 DNS filtering via router-advertised IPv6 DNS servers, requiring explicit IPv6 DNS configuration on Linux clients.

---

## Skills Demonstrated
* **Linux Administration:** Debian/Raspberry Pi OS CLI, package management (`apt`), service management, and headless server operations.
* **Networking:** IPv4/IPv6 addressing, CIDR subnetting, DNS resolution, DHCP behavior, and CLI diagnostics (`ip`, `nmcli`, `resolvectl`, `nslookup`).
* **Security & Hardening:** Public-key cryptography (Ed25519 SSH keys), attack surface reduction, and DNS-layer threat/tracker mitigation.

---

## Roadmap
* [x] **Phase 1:** Headless Linux setup, SSH key authentication, static IP, and Pi-hole DNS sinkhole
* [ ] **Phase 2:** Install Docker & Docker Compose for containerized service management
* [ ] **Phase 3:** Deploy a lightweight self-hosted media/music server
* [ ] **Phase 4:** Implement network monitoring, log analysis, and uptime alerting
