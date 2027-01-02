# Blue Team Homelab

![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat&logo=pfsense&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![Unraid](https://img.shields.io/badge/Unraid-F15A2C?style=flat&logo=unraid&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat&logo=tailscale&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3D8FCF?style=flat)
![Suricata](https://img.shields.io/badge/Suricata-EF7E1A?style=flat)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat&logo=pihole&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

This is my home network and security lab. It runs real services for my household, and it's where I practice the work I do as a security analyst: segmenting networks, writing firewall policy, deploying a SIEM and IDS, setting off alerts on purpose, investigating them, and tuning the rules.

I document it the way I'd document a production environment. Real IP addresses, hostnames, keys, and ports are left out.

## Highlights

- Segmented network on pfSense with separate VLANs for trusted, guest, and lab devices, each with its own firewall policy
- Two remote access paths: WireGuard for full admin access, Tailscale for family with access to two services only
- Network-wide DNS filtering with Pi-hole, Unbound, and pfBlockerNG
- Wazuh SIEM and Suricata IDS used as a detection test range: trigger, detect, investigate, tune
- Physical and logical network diagrams maintained as code
- Documented detection tests with evidence, starting with [SSH brute force](detections/01-ssh-brute-force.md)
- Roadmap includes an Active Directory attack and defense lab, cloud detection on AWS, and infrastructure as code

## Contents

- [Network overview](#network-overview)
- [What's running](#whats-running)
- [Network segmentation](#network-segmentation)
- [Remote access](#remote-access)
- [DNS filtering](#dns-filtering)
- [Security monitoring](#security-monitoring)
- [Roadmap](#roadmap)
- [Detection tests](#detection-tests)
- [Skills this lab covers](#skills-this-lab-covers)
- [About me](#about-me)

## Network overview

The network is documented in two layers, the same way it would be at work: the physical diagram shows what's cabled to what, and the logical diagram shows subnets, trust zones, and how traffic is routed.

### Layer 1: physical topology

![Layer 1 physical topology](diagrams/l1-physical.png)

### Layer 3: logical topology and trust zones

![Layer 3 logical topology](diagrams/l3-logical.png)

Both diagrams are written as code in Graphviz (`diagrams/*.dot`), so they can be updated and version-controlled alongside the docs.

## What's running

| Component | Runs on | Purpose |
|---|---|---|
| pfSense Plus | Dedicated firewall | Routing, VLANs, firewall rules, WireGuard, pfBlockerNG, Suricata |
| Proxmox VE | Homelab VLAN | Hypervisor for DNS, dashboard, and security VMs |
| Pi-hole + Unbound | Proxmox VM | Network-wide DNS filtering with a local recursive resolver |
| Homepage | Proxmox (Docker) | One dashboard for every service in the lab |
| Unraid | NAS | Storage, media server, Immich photo backup, apps, and VMs |
| Tailscale | Unraid | Family access to the media server and Immich only |
| WireGuard | pfSense | My remote access for admin and home services |
| Wazuh | Proxmox | SIEM, host monitoring, and alerting |
| Suricata | pfSense | Network intrusion detection |

## Network segmentation

Every device lands in a segment based on how much I trust it, and pfSense controls what each segment can reach. pfSense denies by default, so anything not explicitly allowed is dropped.

| Segment | VLAN | Who's on it | Trust level |
|---|---|---|---|
| LAN | untagged | My personal devices | Trusted |
| Guest | 10 | Visitors, untrusted devices | Internet only |
| Homelab | 20 | Proxmox, Unraid, lab VMs | Restricted |
| WireGuard | tunnel | My remote devices | Admin |

### Inter-zone policy

Rows are where traffic starts, columns are where it's going.

| From \ To | LAN | Guest | Homelab | Internet |
|---|---|---|---|---|
| **LAN** | allow | allow | allow | allow |
| **Guest** | deny | n/a | DNS only | allow |
| **Homelab** | deny | deny | allow | allow |
| **WireGuard** | allow | deny | allow | allow |

A few things I learned setting this up:

- pfSense already blocks anything not allowed, so block rules only do something when they sit above a broader allow rule.
- A TCP-only allow rule quietly breaks DNS and anything else on UDP. Allow rules use "any" protocol unless there's a reason not to.
- Aliases such as `RFC1918` keep the rules readable and easy to change.

## Remote access

There are two ways in, for two different groups of people, and they don't overlap.

```mermaid
flowchart LR
    ME["Me, away from home"] -->|WireGuard tunnel| PF["pfSense"]
    PF --> ADMINUI["pfSense, Proxmox,<br/>Unraid admin"]
    PF --> SVC["All home services"]

    FAM["Family"] -->|Tailscale| NAS["Unraid NAS"]
    NAS --> M["Media server"]
    NAS --> I["Immich"]
```

**WireGuard on pfSense is mine.** The tunnel ends at the firewall and gives me full admin access while I'm traveling. Each device has its own key, so I can revoke one lost phone without touching the rest.

**Tailscale on Unraid is for family.** They get the media server and Immich and nothing else. It needs no open ports on the firewall, and family accounts never have a path to the firewall or the hypervisor.

## DNS filtering

DNS runs on its own small VM instead of a shared container host. If Docker breaks, name resolution keeps working for the whole house.

```mermaid
flowchart LR
    C["Any device"] --> PH["Pi-hole<br/>blocklists"]
    PH -->|allowed| UB["Unbound<br/>recursive resolver"]
    PH -.->|blocked| X["Sinkholed"]
    UB --> ROOT["Root and authoritative<br/>DNS servers"]
    PF["pfBlockerNG on pfSense"] -.->|second layer| X
```

- **Pi-hole** blocks ads, trackers, and known-bad domains for every device on the network.
- **Unbound** resolves queries itself, starting from the root servers, so no outside DNS provider sees my full query history.
- **pfBlockerNG** adds domain and IP blocklists at the firewall as a second layer.

Pi-hole is set to answer queries from all origins. The default, local requests only, would reject queries from other VLANs, since they come through pfSense from a different subnet. That's safe here because port 53 is never exposed to the internet.

## Security monitoring

Wazuh and Suricata turn the lab into a detection test range. I generate suspicious activity on purpose, see what fires, work the alert like a real case, and tune anything noisy.

```mermaid
flowchart LR
    T["1. Trigger<br/>simulate an attack"] --> D["2. Detect<br/>did Wazuh or<br/>Suricata alert?"]
    D --> I["3. Investigate<br/>logs and timeline"]
    I --> TU["4. Tune<br/>fix noise or gaps"]
    TU --> DOC["5. Document<br/>write it up"]
    DOC -.->|re-test| T
```

| Tool | Where | What it watches |
|---|---|---|
| Suricata | pfSense | Network traffic between segments and to the internet |
| Wazuh | Proxmox | Host logs, file integrity, authentication events, alerts |

Examples of what I test: port scans between VLANs, repeated failed SSH logins, and requests to domains on a blocklist. Each exercise is mapped to a MITRE ATT&CK technique and written up when it's done. See [Detection tests](#detection-tests).

## Roadmap

The lab grows one piece at a time. This is what's planned and why.

### Active Directory lab

Most companies run Active Directory, and most real attacks go through it at some point. Building one lets me see attacks on it from both sides and learn what they look like in logs.

```mermaid
flowchart TB
    subgraph ADLAB["Isolated AD VLAN (planned)"]
        DC["Windows Server<br/>domain controller"]
        WS1["Windows client"]
        WS2["Windows client"]
    end
    KALI["Kali attack VM"] -->|simulated attacks| ADLAB
    ADLAB -->|Sysmon + Wazuh agents| WAZUH["Wazuh SIEM"]
    WAZUH --> DET["Detections mapped<br/>to MITRE ATT&CK"]
```

- [ ] Windows Server domain controller with users, groups, and Group Policy
- [ ] Windows clients joined to the domain
- [ ] Sysmon and Wazuh agents on every Windows host
- [ ] Simulate common attacks: password spraying, Kerberoasting, and BloodHound enumeration
- [ ] Build and tune detections for each one, then harden AD so the attack fails

### Detection and response

- [ ] Send pfSense firewall logs and Suricata alerts into Wazuh, so network and host data sit in one place
- [ ] Atomic Red Team for repeatable attack simulations
- [ ] Velociraptor for endpoint forensics and incident response practice
- [ ] Splunk free instance to practice SPL on the same data

### Cloud and automation

- [ ] AWS detection pipeline with CloudTrail, GuardDuty, and Security Hub
- [ ] Rebuild lab VMs with Terraform and Ansible, so the lab is defined as code
- [ ] Public write-ups of each detection in this repo

### Infrastructure

- [ ] Backups following 3-2-1, starting with Immich photos and Proxmox VMs
- [ ] Scheduled pfSense config backups
- [ ] Uptime Kuma for service monitoring and alerts
- [ ] Reverse proxy with internal TLS for lab services
- [ ] IoT VLAN for smart devices
- [ ] Isolated attack VLAN for the Kali VM
- [ ] MFA on every admin interface

## Detection tests

Each test is documented with the attack, what fired, the investigation, and what I learned.

| # | Detection | ATT&CK | Result |
|---|-----------|--------|--------|
| 01 | [SSH brute force](detections/01-ssh-brute-force.md) | T1110 | Detected, threshold gap found |
| Case 01 | [SSH password guessing, full report](cases/case-01-ssh-password-guessing.md) | T1110 | Detected, alert history gap fixed |

## Skills this lab covers

| Area | What I practice here |
|---|---|
| Network security | VLAN segmentation, firewall policy, 802.1Q trunking, default-deny design |
| Remote access | WireGuard VPN design, Tailscale access controls, least-privilege access |
| DNS security | Recursive resolution, DNS filtering, DNSBL sinkholing |
| Detection and response | SIEM and IDS deployment, alert triage, investigation, rule tuning, MITRE ATT&CK mapping |
| Infrastructure | Virtualization, containers, NAS administration |
| Documentation | Network diagrams as code, design decisions, detection write-ups |

## About me

I'm Ahmed Sulieman, a security analyst with more than four years in SOC, MDR, and incident response work. I hold CompTIA CySA+, Security+, and Blue Team Level 1, and I'm starting a Master of Science in Cyber Defense at Dakota State University in January 2027.

[LinkedIn](https://www.linkedin.com/in/ahmed-sulieman/)
