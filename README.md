# Hi, I'm Victor Chukwuemeka 👋

**Infrastructure, Networking & Security Engineer | MSc Distinction | London**

I keep networks and systems running, support the people who use them, and build security in from the start. Software is a skill I use to build and automate, not my job title.

---

- 🌍 Based in **London, UK**
- 🎓 **MSc Computer Networking & Cyber Security — Distinction**, London Metropolitan University (2026)
- 🛡️ Author of **[StackSentry](https://pypi.org/project/stacksentry/)** — an automated web application security assessment tool, published on PyPI (my MSc dissertation, 85/100)
- 📡 Studying for the **Cisco CCNA 200-301** — hands-on Packet Tracer labs in progress
- 🏆 **UK Cyber Leaders Challenge 2026** — full marks for threat assessment & technical remediation (team: No Phishing Allowed)
- 🔐 Open to junior roles in **networking, infrastructure, IT support and security**
- 📫 Reach me: **onwuegbuchulemvic02@gmail.com** · [Portfolio](https://vickkykruzprogramming.dev)

---

## What I do

**Networking & Infrastructure** — Cisco switching and routing; VLANs, inter-VLAN routing, NAT and ACLs; wireless; site-to-site and remote-access VPN; firewall rules; Wireshark. Windows and Linux administration; Active Directory, DNS and DHCP.

**IT Support & End-User Computing** — first to third-line support for 5,000+ users; ticketing in Jira; Windows imaging and device rollout; Microsoft 365, Teams and SharePoint.

**Security** — vulnerability assessment with OWASP ZAP; CVSS 3.1; OWASP Top 10; access control; incident and disaster recovery procedures.

---

## 🛡️ Featured Project — StackSentry

> **Automated web application security assessment with AI-powered remediation.**

[![PyPI](https://img.shields.io/badge/pypi-v1.0.0-orange)](https://pypi.org/project/stacksentry/)
[![Tests](https://img.shields.io/badge/tests-321%20passing-brightgreen)](https://github.com/vickkykruz/stacksentry)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://pypi.org/project/stacksentry/)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/vickkykruz/stacksentry/blob/main/LICENSE)

StackSentry scans a full web application stack — Flask/Django app, Nginx/Apache, Docker containers, and Linux host — across **24+ security checks**, assigns a security grade (A–F), maps findings to the **OWASP Top 10**, and generates fix scripts that can be applied via SSH or directly to your config files.

```bash
stacksentry --target https://your-app.com --mode full --patch --fix \
  --ssh-host your-server-ip --ssh-user root \
  --dockerfile ./Dockerfile --compose-file ./docker-compose.yml
```

**In one command:**
- Runs 24+ security checks across 4 layers (App → Web Server → Container → Host)
- Produces a PDF report with OWASP mapping and a prioritised Day 1 / Day 7 / Day 30 hardening plan
- Generates tailored fix scripts (Anthropic API integration)
- Applies fixes via SSH or directly to config files
- Tracks security posture drift between scans

---

## 🚀 Projects

- **[StackSentry](https://pypi.org/project/stacksentry/)** — Automated web app security assessment, published on PyPI. OWASP Top 10 mapped, 321 passing tests. `Python · OWASP · Docker · SSH`

- **DeployShield** *(in active development)* — Grades a live website A–F across its application, web server, container and host layers, and issues cryptographically signed (Ed25519) badges. Runs in production on my own Ubuntu VPS with Flask, React, PostgreSQL, Celery, Redis and systemd. `Flask · React · PostgreSQL · Nginx`

- **[Vigilo](https://github.com/vickkykruz/vigilo)** — Detects and automatically blocks ARP spoofing (man-in-the-middle) attacks by inspecting Layer 2 traffic in real time. One-click installers for Windows and Linux. `Python · Scapy · Networking · React`

- **[CCNA 200-301 Lab Practice](https://github.com/vickkykruz/CCNA-200-301-Lab-Practice)** — Hands-on Cisco Packet Tracer labs with configs and notes, built as I prepare for the exam. Growing towards VLANs, inter-VLAN routing, OSPF, NAT and ACLs. `Cisco · Packet Tracer · VLANs · OSPF`

- **Production VPS** — I run my own Ubuntu server for [this site](https://vickkykruzprogramming.dev) and DeployShield: DNS, SSL, Nginx, Gunicorn, systemd, Redis and Celery. After a Namecheap datacentre outage, services failed to come back because systemd had wiped the `/run` socket directories, so I fixed it permanently with  `RuntimeDirectory`. `Linux · Nginx · systemd · Celery`

---

## 🛠️ Tech

**Networking:** Cisco routing & switching · VLANs · TCP/IP · NAT · ACLs · VPN · Wireshark · Packet Tracer

**Systems:** Windows & Windows Server · Linux (Ubuntu, systemd) · Active Directory · DNS · DHCP

**Security:** OWASP ZAP · CVSS 3.1 · OWASP Top 10 · access control · incident response

**Automation & code:**
![Python](https://skillicons.dev/icons?i=python) ![Flask](https://skillicons.dev/icons?i=flask) ![React](https://skillicons.dev/icons?i=react) ![Postgres](https://skillicons.dev/icons?i=postgres) ![Docker](https://skillicons.dev/icons?i=docker) ![Linux](https://skillicons.dev/icons?i=linux) ![Nginx](https://skillicons.dev/icons?i=nginx) ![Git](https://skillicons.dev/icons?i=git)

---

## 🏆 Competitions & Recognition

**UK Cyber Leaders Challenge 2026 — Scotland Regional Qualifiers**
Competed as part of team *No Phishing Allowed* in a national critical-infrastructure cyber crisis exercise. Briefing note received **full marks** for clarity of threat assessment and technical remediation plan, presented to a panel of industry judges.

---

*London, UK · Open to junior roles in networking, infrastructure, IT support and security*
