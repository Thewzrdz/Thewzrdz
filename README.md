<p align="center">
  <img src="assets/thewizrdz-hat-block-mono.svg" alt="Thewizrdz logo drawn as terminal character art: a wizard hat with sparkles above THEWIZRDZ.IO in block letters" width="640">
</p>

# Eugenio Sebastian Perez

Cybersecurity analyst in San Diego, CA. I go by Sebastian.

I work on incident response, security compliance (CMMC, NIST 800-171) and small security tools. I also build and secure websites for small businesses.

- Portfolio: https://eugeniosebastianperez.com
- LinkedIn: https://www.linkedin.com/in/e-s-p-/

## Certifications

- CompTIA Security+ (valid through 2029)
- CompTIA Network+
- CompTIA A+
- ITIL 4 Foundation

## Start here

- [detection-rules](https://github.com/Thewzrdz/detection-rules): 14 tested Sigma rules for business email compromise, Windows and Linux web servers.
- [wordpress-malware-incident-response](https://github.com/Thewzrdz/wordpress-malware-incident-response): the runbook and scripts from a real cleanup.
- [fortifisecure-lite](https://github.com/Thewzrdz/fortifisecure-lite): full source of a live threat intelligence triage console.

## Projects

| Project | What it is | What it shows |
|---|---|---|
| [detection-rules](https://github.com/Thewzrdz/detection-rules) | 14 Sigma rules for Microsoft 365, Windows and Linux web servers, mapped to MITRE ATT&CK, each tested against a matching and a non-matching log. | Detection writing, ATT&CK mapping, log analysis, KQL, CI. |
| [wordpress-malware-incident-response](https://github.com/Thewzrdz/wordpress-malware-incident-response) | The runbook I wrote after cleaning a compromised WordPress site whose malware kept reinstalling itself. | Incident response, persistence hunting, hardening, documentation. |
| [fortifisecure-lite](https://github.com/Thewzrdz/fortifisecure-lite) | The full source of [FortifiSecure](https://fortifisecure.com), a console that checks an IP, domain, URL or file hash against VirusTotal, urlscan.io and AbuseIPDB. | TypeScript, API security (input validation, rate limiting, SSRF defences), tests and CI. |
| [Thewizrdz-pq-aegis](https://github.com/Thewzrdz/Thewizrdz-pq-aegis) | A Go command line tool that checks whether a TLS or SSH endpoint is ready for post-quantum cryptography and scans a folder for quantum-vulnerable cryptography. | Go, TLS and SSH protocol work, fuzz tests, CI on Linux and Windows with vulnerability scanning. |
| [fortifisecure-docs](https://github.com/Thewzrdz/fortifisecure-docs) | User guide and demo for [FortifiSecure](https://fortifisecure.com), a free console that checks an IP, domain, URL or file hash against VirusTotal, urlscan and AbuseIPDB. | Threat intelligence triage, technical writing. |
| [never-twice-lite](https://github.com/Thewzrdz/never-twice-lite) | A wrapper that keeps an append-only lessons file for scheduled AI agent runs and checks the file was only appended to. | Bash and PowerShell scripting, automation with integrity checks. |

Every repository linked here is built to security best practices and self-assessed against the NIST Secure Software Development Framework (SP 800-218), threat-modeled with MITRE ATT&CK, and mapped to MITRE D3FEND countermeasures. Each repository has a SECURITY-AUDIT.md with the date, the checks run, and any open findings.

Most of my commits are in private client repositories, so the contribution graph shows more activity than the public repositories do.
