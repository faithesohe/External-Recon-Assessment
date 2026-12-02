# External-Recon-Assessment
Understanding how Reconnaissance and Asset Discovery integrate into Penetration Testing operations — identifying hosts, domains and services; discovering ports, technologies and users; and validating weaknesses safely.

Hands-on penetration testing project covering reconnaissance, asset discovery and network enumeration — mapping an external attack surface with OSINT and Nmap, then turning findings into remediation.

**Project Overview**

This project simulates the opening phases of a professional penetration test for a fictional client, Haiku Financial, a company running a hybrid IT estate (Linux servers for customer-facing banking apps, APIs, databases and authentication; Windows systems for administration, file sharing and remote management).

**Project Problem**
The organization’s challenge can be broken down into measurable and investigable components. There are publicly accessible systems exposing multiple open ports and services that require identification and enumeration. Some web applications appear to expose sensitive functionality through insecure HTTP methods and weak authentication mechanisms. Evidence suggests the presence of outdated software and default configurations that may be exploitable. Additionally, the organization lacks visibility into how attackers may discover and interact with its external-facing infrastructure.

**Project Rationale**
To identify and map the organization’s external attack surface through reconnaissance and asset discovery techniques. This includes discovering
publicly exposed domains, services, and technologies. To leverage network scanning and enumeration techniques to identify open ports, running services, software
versions, and potential weaknesses within the target environment.
To develop actionable, data-driven recommendations that strengthen Apex Financials security posture through improved visibility, secure configurations, patching, and monitoring.

After unusual activity was detected against public-facing infrastructure, the goal was to assess the external attack surface and identify weaknesses before they could be exploited maliciously. The work deliberately stops at discovery, fingerprinting and safe validation — no destructive exploitation was performed, and all active scanning was carried out against an isolated, intentionally vulnerable lab target.

**Introduction**

Reconnaissance is the foundation of every engagement. Before a single exploit is attempted, an attacker (and therefore a tester) builds a complete picture of the target: what domains and hosts exist, which services are live, what technology sits behind them, and where the weak points are.

This project works through that process as a funnel — starting wide and passive (pulling intelligence from public sources without touching the target), then narrowing phase by phase to active scanning of a single host down to its individual open ports and software versions. Each phase feeds the next, and the final output is a prioritised attack surface profile with practical remediation guidance.

**Objectives**

Map the external attack surface — discover publicly exposed domains, subdomains, services and technologies using OSINT and asset-discovery techniques.
Enumerate services and weaknesses — identify live hosts, open ports, running services, software versions and potential weak points.
Deliver actionable recommendations — produce data-driven guidance to strengthen security posture through visibility, secure configuration, patching and monitoring.

**Tools & Technologies**

Category	Tools
Operating Systems:Kali Linux, Ubuntu, Windows
Subdomain / Asset Discovery: Subfinder and Assetfinder for passive, OSINT-based enumeration
HTTP Probing & Fingerprinting:Httpx for identifying live hosts, web servers, technologies and status codes
Data Processing	jq, sort, sed, tr, grep and find for cleaning , de-duplicating and triaging results
Network Scanning & Enumeration	Nmap, using host discovery (-sn), SYN scanning (-sS), service/version detection (-sV) and full-range scans (-p-)
Lab Target	Metasploitable2 (intentionally vulnerable Virtual Machine)
Environment	VirtualBox host-only network for safe, isolated testing

**Key Findings**

A single parent domain can expose hundreds to thousands of subdomains, including non-production, admin, test and build hosts that are rarely monitored.
Non-production systems (staging, demo, pre-prod) reachable from the public internet are a recurring, high-value weakness.
Exposed authentication surfaces (login and account-creation portals) are prime targets for credential-based attacks.
The enumerated lab host exposed legacy and cleartext services (e.g. outdated FTP, Telnet, old web servers) and network-facing databases — each a well-documented attack path.
Inconsistent edge protection (some hosts behind a WAF, others answering directly) is exactly the gap an attacker looks for.

**Recommendations**

Build and maintain an asset inventory — scan yourself the way an attacker would, on a schedule.
Take non-production systems off the public internet (VPN / IP allow-list).
Decommission or isolate legacy and cleartext services; never expose databases directly.
Patch to supported software versions and track a patch cadence.
Harden and standardise the edge — consistent WAF, HSTS and TLS across all public hosts.
Protect authentication surfaces with MFA, rate-limiting and look-alike-domain monitoring.
Instrument monitoring — log and alert on scanning and enumeration attempts; recon is the earliest warning you get

**Skills Acquired**

OSINT & footprinting — gathering intelligence from public data sources
Asset & subdomain discovery — mapping an organisation's external footprint
HTTP probing & technology fingerprinting — identifying live services and their tech stacks
Data wrangling — cleaning, de-duplicating and triaging large result sets with command-line tools
Network scanning & enumeration — host discovery, port scanning and service/version detection with Nmap
Attack surface analysis — turning raw data into a prioritised, decision-ready profile
Linux command-line proficiency — piping, filtering and scripting in a Kali environment
Security reporting — documenting methodology and writing clear, actionable remediation guidance
Ethical testing discipline — scoping, authorisation and safe handling of active scanning

**Disclaimer**

This project was conducted for educational purposes in a controlled, authorised lab environment. All active scanning and enumeration were performed against an intentionally vulnerable virtual machine (Metasploitable2) on an isolated private network. Never perform reconnaissance, scanning or enumeration against systems you do not own or have explicit written permission to test — doing so may be illegal.

**Author**

Faith Esohe Ejele Reconnaissance · Asset Discovery · Network Enumeration
