# Phishing-Analysis-Lab
SOC phishing investigation using PhishTank, VirusTotal, URLScan - MITRE ATT&amp;CK T1566
# 🎣 Phishing URL Investigation Lab

## Case ID: PHISH-2026-001 | May 22, 2026

## 🎯 Objective
Investigate a live phishing URL using industry-standard 
SOC tools — following NIST SP 800-61 Rev.2 methodology 
and MITRE ATT&CK framework.

## 🌐 Target
- **URL:** https://sitio-oficial.click
- **Status:** ONLINE at time of investigation
- **Source:** PhishTank #9431028

## 🛠️ Tools Used
| Tool | Purpose |
|------|---------|
| PhishTank | Phishing URL source and verification |
| VirusTotal | URL reputation — 3/92 engines flagged |
| URLScan.io | Safe URL analysis — domain age 22 days |
| AbuseIPDB | IP reputation check |

## 🔍 Key Findings
- ✅ PhishTank: 100% verified phish
- ⚠️ VirusTotal: 3/92 engines — Mimecast, Webroot, Netcraft flagged
- 🔴 Domain Age: 22 days old — purpose-built phishing infrastructure
- 🛡️ Attacker hid real IP behind Cloudflare CDN
- 📅 Pre-attack setup: April 30, 2026 — 22 days before detection

## 🎯 MITRE ATT&CK Mapping
| Technique | ID | Tactic |
|-----------|-----|--------|
| Phishing | T1566 | Initial Access |
| Acquire Infrastructure: Domains | T1583.001 | Resource Development |
| Proxy (Cloudflare CDN) | T1090 | Defense Evasion |
| Phishing for Information | T1598 | Reconnaissance |

## 📋 IOCs
| Type | Value | Action |
|------|-------|--------|
| Domain | sitio-oficial.click | BLOCK |
| URL | https://sitio-oficial.click/ | BLOCK |
| IP | 188.114.96.3 | MONITOR |
| IP | 172.67.144.0 | MONITOR |

## 📂 Files in This Repo
- 📄 Phishing_Investigation_Report_PHISH2026001.pdf
- 📸 Screenshots — PhishTank, VirusTotal, URLScan, AbuseIPDB

## 🔗 References
- NIST SP 800-61 Rev.2
- MITRE ATT&CK T1566
- PhishTank #9431028

## 👤 Analyst
George Eze | SOC Analyst
github.com/GeorgeEzeSOCAnalyst
