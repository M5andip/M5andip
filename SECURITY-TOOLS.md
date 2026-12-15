# Open-source cybersecurity tools: learning path

This is a **curated starter list**, not a complete list of every tool. It moves from network fundamentals to monitoring, defensive testing, and privacy networks. Each link points to a project-maintained or official site.

Use tools only in systems and networks you own or have explicit permission to assess. Keep active testing inside an isolated lab or an agreed scope. Tool availability and licenses can change; check each project's current documentation and license.

## 1. Network fundamentals

| Tool | What it does | Why it matters for security | Official link |
|---|---|---|---|
| Wireshark | Captures and interactively inspects network packets. | Helps analysts understand protocols, investigate suspicious connections, and troubleshoot traffic. | [wireshark.org](https://www.wireshark.org/) |
| tcpdump | Captures and filters packets from a command line. | Useful for lightweight diagnostics and evidence collection on servers or lab machines. | [tcpdump.org](https://www.tcpdump.org/) |
| Nmap | Discovers hosts and services on a network. | Supports authorized asset inventory and exposure checks; its probes are active, so scan only approved targets. | [nmap.org](https://nmap.org/) |

**Suggested first step:** inspect a sample capture or traffic from your own lab with Wireshark; then learn how tcpdump captures compare. Use Nmap only against your own lab or explicitly approved scope.

## 2. Network monitoring and detection

| Tool | What it does | Why it matters for security | Official link |
|---|---|---|---|
| Zeek | Monitors network traffic and produces structured logs about protocols and activity. | Helps defenders investigate events and build detections from network evidence. | [zeek.org](https://zeek.org/) |
| Suricata | Provides network intrusion detection/prevention and network security monitoring. | Can alert on suspicious traffic and help teams review network events. | [suricata.io](https://suricata.io/) |

**Suggested next step:** replay or inspect traffic from a controlled lab and compare Zeek's logs with Suricata alerts. Tune detections to reduce false positives.

## 3. Vulnerability and exposure management

| Tool | What it does | Why it matters for security | Official link |
|---|---|---|---|
| Greenbone Community Edition (OpenVAS) | Scans systems for known vulnerabilities and configuration issues. | Helps defenders prioritize remediation on assets they are responsible for. | [Greenbone Community Edition](https://www.greenbone.net/en/community-edition/) |
| testssl.sh | Checks TLS/SSL services for protocol and configuration issues. | Helps verify that your own web services use safer transport settings. | [testssl.sh](https://testssl.sh/) |

Run scanners only on systems you own or have written authorization to test. Review results before acting; scanners can produce false positives and may affect fragile systems.

## 4. Endpoint monitoring and incident response

| Tool | What it does | Why it matters for security | Official link |
|---|---|---|---|
| Wazuh | Provides open-source security monitoring, log analysis, and endpoint detection capabilities. | Helps centralize endpoint and server signals for alerting and investigation. | [wazuh.com](https://wazuh.com/) |
| osquery | Exposes operating-system state through SQL-like queries. | Helps defenders inventory hosts and check endpoint configuration consistently. | [osquery.io](https://osquery.io/) |
| Velociraptor | Supports digital forensics and incident response collection and analysis. | Helps responders gather endpoint evidence during authorized investigations. | [docs.velociraptor.app](https://docs.velociraptor.app/) |
| YARA | Matches files or memory artifacts against descriptive rules. | Helps defenders identify and classify suspicious artifacts; use it for analysis, not to run unknown files. | [YARA documentation](https://virustotal.github.io/yara/) |

## 5. Application and software supply-chain security

| Tool | What it does | Why it matters for security | Official link |
|---|---|---|---|
| OWASP ZAP | Tests web applications for common security issues. | Supports defensive testing before release; use only on your own app or a deliberately vulnerable training lab. | [zaproxy.org](https://www.zaproxy.org/) |
| Semgrep | Analyzes source code for security and quality issues. | Helps developers find risky patterns early and add checks to code review. | [semgrep.dev](https://semgrep.dev/) |
| Trivy | Scans containers, dependencies, and configuration for known issues. | Helps teams find vulnerable components and risky configuration before deployment. | [trivy.dev](https://trivy.dev/) |
| Gitleaks | Detects secrets accidentally committed to repositories. | Helps prevent credentials from being exposed in source control; rotate any real secret that is found. | [Gitleaks project](https://github.com/gitleaks/gitleaks) |

## 6. Privacy networks and privacy-focused systems

Tor and I2P are privacy networks, **not vulnerability scanners or permission to access systems**. Learning about them can help explain routing, metadata, censorship resistance, and privacy threat models. Neither guarantees anonymity or makes unsafe activity safe.

| Project | What it does | Why it matters for security learning | Official link |
|---|---|---|---|
| Tor Browser / Tor Project | Tor Browser routes browser traffic through the Tor network; the project develops privacy and censorship-circumvention software. | Useful for learning how privacy networks work and how browser behavior affects privacy. It does not protect every application or make all traffic end-to-end encrypted. | [torproject.org](https://www.torproject.org/) |
| I2P | An encrypted, decentralized overlay network designed for private communication and internal services. | Helps learners understand a different privacy-network design and its threat-model tradeoffs. It is not a general-purpose security testing tool. | [geti2p.net](https://geti2p.net/en/) |
| Tails | A live operating system designed to support privacy and leave minimal traces on the computer it runs from. | Useful for studying privacy-focused operating-system design; read its documentation to understand limitations and safe use. | [tails.net](https://tails.net/) |

## A practical progression

1. Learn basic networking, then analyze your own lab traffic with Wireshark and tcpdump.
2. Inventory only your lab systems with Nmap; document what should and should not be exposed.
3. Add Zeek or Suricata to a controlled lab and practice reading logs and alerts.
4. Add endpoint telemetry with Wazuh or osquery, then learn evidence handling with Velociraptor and YARA.
5. Practice application and dependency checks on your own code or intentionally vulnerable training apps.
6. Study Tor and I2P as privacy technologies; focus on their architecture and limitations, not on reaching unknown services.

Keep notes on the question each tool answers, the evidence it produces, and its limitations. A smaller set of tools used carefully is more valuable than a long list installed without understanding.