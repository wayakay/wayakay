# Hello, I'm a WordPress Website Designer 👋

I'm a WordPress website designer focused on building responsive, user-friendly websites and e-commerce platforms.

## My Skills
- WordPress Website Design
- Elementor & ElementsKit
- WooCommerce Store Setup
- Dokan Multi-Vendor Marketplace
- Astra & Hello Elementor Themes
- Responsive Website Design
- Plugin Installation and Configuration
- Basic CSS Customisation
- Website Testing and Troubleshooting

## Featured Projects

### Crestfield University
A fictional university website concept built with WordPress and Elementor.

[View Repository](https://github.com/wayakay/crestfield-university) | [Watch Website Demo](https://youtu.be/SuSC0eBPgNo)

### Buyora
A multi-vendor marketplace prototype built with WordPress, WooCommerce and Dokan.

[View Repository](https://github.com/wayakay/buyora) | [Watch Website Demo](https://youtu.be/4BLYKIQPbe0)

## Technologies
WordPress | Elementor | WooCommerce | Dokan | Astra | CSS

## Contact
Open to WordPress website design opportunities and freelance projects.

## Hire Me

Find my WordPress website design service on Fiverr:

[Hire me on Fiverr](https://www.fiverr.com/s/EmrpXQD)


# SOC Incident Response Report: IR-2026-001

## 1. Executive Summary
- **Incident ID:** IR-2026-001
- **Date / Time (UTC):** December 14, 2026, 06:11:21 – 06:11:33 UTC
- **Affected Asset:** `DESKTOP-L32QF9L` (`10.141.15.133` — Windows 10 Endpoint, Wazuh Agent `001`)
- **Severity:** High (SIEM Alert Level 12)
- **Classification:** True Positive (Controlled Malware Drop & SOAR Containment Simulation)
- **Mean Time to Detect (MTTD):** < 1 second (Real-time FIM)
- **Mean Time to Contain (MTTC):** 11.36 seconds (Automated SOAR deletion)

On December 14, 2026, at `06:11:21 UTC`, Wazuh real-time File Integrity Monitoring (`FIM`) detected a new executable file (`c:\atomicredteam\ar_debug_test.com`) written to disk on endpoint `DESKTOP-L32QF9L`. Automated threat intelligence enrichment via VirusTotal API v3 confirmed the file's SHA-256 hash matched a known malicious signature (51+ AV engines), triggering a Level 12 alert (`Rule 87105`). Wazuh's SOAR engine (`wazuh-execd`) immediately dispatched `remove-threat.exe` to the host, permanently deleting the malicious binary within 12 seconds of initial creation.

---

## 2. Detection & Automated Containment Timeline

| Timestamp (UTC) | Telemetry Source | Rule ID | Severity | Event Details |
| :--- | :--- | :--- | :--- | :--- |
| `06:11:21.762` | Wazuh FIM (`syscheck`) | `554` | Level 5 | File added to monitored directory: `c:\atomicredteam\ar_debug_test.com` (Size: 68 bytes) |
| `06:11:26.349` | VirusTotal Integration | `87105` | Level 12 | Hash lookup returned malicious verdict (`51` engines positive) |
| `06:11:32.000` | Windows Active Response | — | Info | `remove-threat.exe` executed on `DESKTOP-L32QF9L` and deleted `c:\atomicredteam\ar_debug_test.com` |
| `06:11:33.124` | Wazuh FIM (`syscheck`) | `553` | Level 7 | File deletion verified on `DESKTOP-L32QF9L` |

---

## 3. Indicators of Compromise (IoCs)

| Indicator Type | Value | Context |
| :--- | :--- | :--- |
| **File Path** | `c:\atomicredteam\ar_debug_test.com` | Dropped executable in monitored directory |
| **MD5 Hash** | `44d88612fea8a8f36de82e1278abb02f` | Standard EICAR test signature |
| **SHA-1 Hash** | `3395856ce81f2b7382dee72602f798b642f14140` | Flagged malicious by VirusTotal API v3 |
| **SHA-256 Hash** | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` | Confirmed across 51+ AV engines |
| **MITRE ATT&CK** | `T1203` / `T1059.001` | Exploitation for Client Execution / PowerShell |

---

## 4. Containment, Eradication & Verification
1. **Automated Containment:** Upon `Rule 87105` triggering, `wazuh-execd` invoked `remove-threat.exe` on Agent `001`, parsing the JSON alert payload and executing `File.Delete()` against `c:\atomicredteam\ar_debug_test.com`.
2. **Host Verification:** Endpoint `active-responses.log` confirmed deletion at `06:11:32`, and `Test-Path` returned `False`.
3. **SIEM Verification:** Wazuh FIM independently generated `Rule 553` (*File deleted*) at `06:11:33.124`, confirming eradication without analyst intervention.

---

## 5. Lessons Learned & Engineering Tuning
- **API Rate-Limit Management:** Free VirusTotal API keys enforce a 4-requests-per-minute ceiling; scoping real-time `<directories realtime="yes">` monitoring strictly to high-risk staging directories prevents quota exhaustion during normal OS activity.
- **Custom Windows Active Response:** Because `remove-threat.exe` is not bundled in default Windows MSI agent installers, compiling a native C# binary (`RemoveThreat.cs`) and registering it in `shared/ar.conf` ensures deterministic, dependency-free execution across Windows endpoints.

