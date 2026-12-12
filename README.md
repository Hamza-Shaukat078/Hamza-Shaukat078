<div align="center">

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/banner.svg" alt="Hamza Shaukat — SOC Analyst, Penetration Tester, SAST Researcher" width="100%"/>

<a href="https://github.com/Hamza-Shaukat078">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=22&duration=2400&pause=1000&color=FF2A3D&center=true&vCenter=true&multiline=true&repeat=true&width=900&height=100&lines=root%40hamza%3A~%23+whoami;%3E+SOC+Analyst+L1+%40+NTC+%E2%80%94+hunting+threats+in+real+time;Red+Team+mindset.+Blue+Team+discipline.;0-days+are+just+bugs+nobody+reported+yet;Finding+the+exploit+before+the+attacker+does" alt="Typing SVG" />
</a>

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=16&duration=1800&pause=600&color=FFAA00&center=true&vCenter=true&multiline=true&repeat=true&width=820&height=140&lines=%5BSIEM%5D+wazuh+alert+triaged+%E2%80%94+severity+12;%5BWAF%5D+FortiWeb+blocked+SQLi+%E2%80%94+source+IP+blocklisted;%5BPHISH%5D+template-injection+lure+analysed+%E2%80%94+IOCs+extracted;%5BHUNT%5D+DLL+side-loading+chain+mapped+%E2%80%94+T1574.002;%5BESC%5D+incident+escalated+to+L2+with+full+timeline;%5B+OK+%5D+threat+contained" alt="SOC Terminal SVG" />


[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://hamza-shaukat078.github.io/Hamza-s-Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamza-shaukat-7185792b7)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shaukathamza291@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Hamza-Shaukat078)

![Status](https://img.shields.io/badge/SYSTEM-ONLINE-ff2a3d?style=flat-square&labelColor=0a0a0a)
![Role](https://img.shields.io/badge/ROLE-SOC_ANALYST_L1-ffaa00?style=flat-square&labelColor=0a0a0a)
![Mode](https://img.shields.io/badge/MODE-DETECT_%26_DISRUPT-ff004f?style=flat-square&labelColor=0a0a0a)

</div>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🧬 `// whoami`

```yaml
name:        Hamza Shaukat
role:        SOC Analyst L1 (Resident Engineer) — Outriders @ National Telecommunication Corporation
education:   BS Cybersecurity — COMSATS University Islamabad (CGPA 3.49/4.00)
focus:       SOC Operations · Threat Detection · Phishing & Malware Analysis · Pentesting · SAST
certs:       [CRTA, CRTOM, CLLMSP, Google Cybersecurity Professional Certificate]
ctf:         Black Hat MEA 2026 Finalist (Riyadh) | 1st — Comstech CTF | 10th — PCC 24 National CTF
mindset:     Attacker's perspective first, defender's rigor always
status:      Open to opportunities — SOC · Threat Detection · Pentest · Red Team
```

I'm a **cybersecurity grad on the front line of a national SOC**: monitoring and triaging live **Wazuh SIEM** alerts across telecom and government infrastructure, investigating phishing and compromised mailboxes, analysing **FortiWeb WAF** logs, and escalating confirmed incidents to L2 with full context. Before that, a 6-week penetration-testing internship at **NTC** (a CWE-209 finding on a government website, plus three security platforms shipped), and on my own time **Vulcan** — a production-grade AI-powered SAST engine with interprocedural taint analysis.

<div align="center">

<table>
<tr>
<td width="400" valign="top"><img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/radar.svg" width="400" alt="Animated threat radar"></td>
<td width="600" valign="top"><img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/soc-feed.svg" width="600" alt="Animated SOC alert triage queue (simulated)"></td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/killchain.svg" width="100%" alt="Animated cyber kill chain — attacker contained before exploit">

<sub>Animations above are hand-built SVGs (simulated data, not real client alerts) — see <code>assets/</code>.</sub>

</div>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🛰️ `// soc_ops`

- **Triage** — real-time Wazuh (Elastic/Kibana) alerts: classify true/false positives, set severity by asset criticality and impact
- **Investigate** — phishing and compromised-email cases, log correlation, attack-timeline reconstruction
- **Web defence** — FortiWeb WAF + web-server log analysis, malicious-IP blocking recommendations, breach-claim threat-intel checks
- **Analyse** — phishing-delivered malware (template-injection Word lure, DLL side-loading backdoor) → IOCs, MITRE ATT&CK mapping, mitigations, SOC hunt queries
- **Tune & report** — Wazuh rule tuning to cut false positives; incident reports and tickets built for handover, audit and post-incident review

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## ⚡ `// featured_builds`

<table>
<tr>
<td width="50%" valign="top">

### 🧠 [Vulcan](https://github.com/Hamza-Shaukat078) — AI-Powered SAST Engine
Final Year Project (🥉 3rd, Career Expo) — full Code Property Graph pipeline (9 graph types) over Tree-sitter, interprocedural taint tracing across file/function boundaries, 13-model LLM fallback chain for classification + PoC generation, SARIF 2.1.0 export, CVSS v3.1 scoring. Validated against 82+ CWE-annotated CodeQL benchmarks.

`Python` `Tree-sitter` `FastAPI` `LLM APIs` `WebSocket` `SARIF`

</td>
<td width="50%" valign="top">

### 🛡️ ControlGate — OWASP ASVS 5.0 Compliance Engine
Validates codebases against the full ASVS 5.0.0 standard (345 controls, 17 chapters), fusing 5 evidence sources into one verdict per control. Tree-sitter CPG + 88-rule static catalog + DAST engine (SSRF/IDOR/race/JWT-forgery) with OOB collaborator confirmation.

`FastAPI` `async SQLAlchemy` `MongoDB` `WebSocket`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦅 PageHawk — Web Recon & Defacement Threat-Intel
Headless-browser crawler (Playwright, BFS + robots.txt compliant) scanning rendered DOM against a keyword/regex engine, Pakistan-focused defacement feed correlation, scan-over-scan diffing, SMTP/desktop alerting.

`Python` `Flask` `Playwright` `SQLite`

</td>
<td width="50%" valign="top">

### 📡 BaselineIQ — Network Hardening Auditor
Device-agnostic CIS/vendor compliance scanner across 8 device types (Cisco, FortiGate, Juniper, Huawei, SOHO) via a pluggable rule engine with 190+ hardening rules, REST API, and a pytest-covered parser-to-checker pipeline.

`Python` `FastAPI` `vanilla JS` `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👁️ WRAITH — API Security Scanner
Full-stack OWASP API Top 10 scanner (IDOR, Broken Auth, JWT attacks, Rate Limiting) with live SSE finding streams and one-click PDF/JSON reports. Production-deployed.

`Python` `SSE` `JWT`

</td>
<td width="50%" valign="top">

### 🌀 VORTEX — SOC Threat Analyzer
Browser-based SOC dashboard for phishing-email analysis and IOC scanning — VirusTotal (70+ engines), MITRE ATT&CK tagging, STIX 2.1 export, case management and attack timelines. Deployed as a PWA.

`React` `VirusTotal API` `STIX 2.1`

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🎯 `// toolkit`

**SOC / Blue Team:** ![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square) ![Elastic](https://img.shields.io/badge/Elastic_Security-005571?style=flat-square&logo=elastic&logoColor=white) ![Kibana](https://img.shields.io/badge/Kibana-E8478B?style=flat-square&logo=kibana&logoColor=white) ![FortiWeb](https://img.shields.io/badge/FortiWeb_WAF-EE3124?style=flat-square&logo=fortinet&logoColor=white) ![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=flat-square&logo=virustotal&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-D62E1F?style=flat-square) ![STIX](https://img.shields.io/badge/STIX_2.1-navy?style=flat-square)

**Offensive:** ![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white) ![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-000000?style=flat-square&logo=nmap&logoColor=white) ![Nessus](https://img.shields.io/badge/Nessus-00C1DE?style=flat-square&logo=tenable&logoColor=white) ![Frida](https://img.shields.io/badge/Frida-black?style=flat-square) ![MobSF](https://img.shields.io/badge/MobSF-green?style=flat-square) ![JADX](https://img.shields.io/badge/JADX-orange?style=flat-square) ![John the Ripper](https://img.shields.io/badge/John_the_Ripper-red?style=flat-square) ![CyberChef](https://img.shields.io/badge/CyberChef-8b4513?style=flat-square)

**RE / Forensics:** ![Ghidra](https://img.shields.io/badge/Ghidra-9C1A22?style=flat-square) ![IDA Pro](https://img.shields.io/badge/IDA_Pro-4B0082?style=flat-square) ![Volatility](https://img.shields.io/badge/Volatility-2E8B57?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) ![Autopsy](https://img.shields.io/badge/Autopsy-slateblue?style=flat-square) ![FTK Imager](https://img.shields.io/badge/FTK_Imager-teal?style=flat-square) ![Velociraptor](https://img.shields.io/badge/Velociraptor-darkred?style=flat-square)

**Frameworks:** ![OWASP](https://img.shields.io/badge/OWASP_Top_10-000000?style=flat-square&logo=owasp&logoColor=white) ![CVSS](https://img.shields.io/badge/CVSS_v3.1-orange?style=flat-square) ![CWE](https://img.shields.io/badge/CWE-darkred?style=flat-square) ![CIS](https://img.shields.io/badge/CIS_Benchmarks-262626?style=flat-square) ![SARIF](https://img.shields.io/badge/SARIF_2.1.0-blue?style=flat-square) ![Kill Chain](https://img.shields.io/badge/Cyber_Kill_Chain-8B0000?style=flat-square)

**Languages:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnu-bash&logoColor=white) ![x86 Assembly](https://img.shields.io/badge/x86_Assembly-6E4C13?style=flat-square)

**DevOps / OS:** ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🏆 `// certifications_and_wins`

![BHME](https://img.shields.io/badge/💀_Black_Hat_MEA_2026_CTF-Finalist_·_Riyadh-ff2a3d?style=for-the-badge&labelColor=0a0a0a)
![CTF](https://img.shields.io/badge/🥇_Comstech_CTF-1st_Place-gold?style=for-the-badge)
![CRTA](https://img.shields.io/badge/CRTA-Certified_Red_Team_Analyst-black?style=for-the-badge)
![CRTOM](https://img.shields.io/badge/CRTOM-Certified_Red_Team_Ops_Management-black?style=for-the-badge)
![CLLMSP](https://img.shields.io/badge/CLLMSP-Certified_LLM_Security_Professional-purple?style=for-the-badge)
![Google](https://img.shields.io/badge/Google_Cybersecurity-Professional_Certificate-4285F4?style=for-the-badge&logo=google&logoColor=white)
![CTF2](https://img.shields.io/badge/PCC_24_National_CTF-10th_Place-silver?style=for-the-badge)
![CPTS](https://img.shields.io/badge/HTB_CPTS-In_Progress-9fef00?style=for-the-badge&logo=hackthebox&logoColor=black)

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 📊 `// github_analytics`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Hamza-Shaukat078&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&bg_color=0a0a0a&title_color=ff2a3d&text_color=ddd3d3&icon_color=ffaa00&ring_color=ff2a3d" height="165"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Hamza-Shaukat078&hide_border=true&background=0a0a0a&ring=ff2a3d&fire=ffaa00&currStreakLabel=ffaa00&currStreakNum=ddd3d3&sideLabels=ff2a3d&sideNums=ddd3d3&dates=857575" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hamza-Shaukat078&layout=compact&hide_border=true&langs_count=10&bg_color=0a0a0a&title_color=ff2a3d&text_color=ddd3d3" height="165"/>
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Hamza-Shaukat078&hide_border=true&area=true&bg_color=0a0a0a&color=ff2a3d&line=ff2a3d&point=ffaa00&area_color=ff2a3d" height="165"/>

<img src="https://github-profile-trophy.vercel.app/?username=Hamza-Shaukat078&theme=alduin&no-frame=true&row=1&column=7&margin-w=8" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details.svg?username=Hamza-Shaukat078&theme=gruvbox" height="140"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time.svg?username=Hamza-Shaukat078&theme=gruvbox&utcOffset=5" height="140"/>

</div>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🐍 `// contribution_snake`

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/output/github-contribution-grid-snake.svg">
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/output/github-contribution-grid-snake.svg">
</picture>

<sub>Generated automatically by <code>.github/workflows/snake.yml</code> — first run populates the <code>output</code> branch.</sub>

</div>

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/assets/divider.svg" width="100%">

## 🧊 `// contribution_graph_3d`

<div align="center">

<img src="https://raw.githubusercontent.com/Hamza-Shaukat078/Hamza-Shaukat078/main/profile-3d-contrib/profile-night-rainbow.svg" width="100%">

<sub>Generated automatically by <code>.github/workflows/profile-3d-contrib.yml</code> — commits into <code>profile-3d-contrib/</code> on this branch.</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0a0a0a,100:0a0a0a&height=100&text=ACCESS%20GRANTED&fontColor=ff2a3d&fontSize=40&animation=twinkling" width="100%">

<div align="center">

### 🎯 `// currently_hunting`
SOC · Threat Detection · Penetration Testing · Red Team roles

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamza-shaukat-7185792b7)
[![Email](https://img.shields.io/badge/Say_Hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shaukathamza291@gmail.com)

[![](https://visitcount.itsvg.in/api?id=Hamza-Shaukat078&icon=6&color=6)](https://visitcount.itsvg.in)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3a0a10,50:1a0508,100:0a0a0a&height=100&section=footer" width="100%"/>

</div>
