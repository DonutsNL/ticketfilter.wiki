# TicketFilter for GLPI

**TicketFilter** matches incoming ticket subjects (and optionally message bodies) against regular expressions to correlate external tracking identifiers—such as Jira keys `(JIRA-1234)`, GitHub issues `#567`, ServiceNow IDs `INC0012345`, or monitoring alert IDs—with existing GLPI tickets.

When a matching ticket is found and the sender satisfies the configured authorization policy, TicketFilter appends the incoming message as a followup to the existing ticket instead of creating a duplicate ticket. It can also reopen recently closed tickets and transition tickets to **Solved** or **Closed** when a resolution keyword is detected.

---

## Compatibility

| Component | Supported Versions |
| :--- | :--- |
| **GLPI** | `11.0.0` – `12.x` (`>=11.0.0 <13.0.0`) |
| **PHP** | `8.0+` with PCRE2 (`pcre`) extension |
| **Content Security Policy (CSP)** | Compliant (`'csp_compliant' => true`, ready for GLPI 11/12/13 CSP enforcement) |
| **Languages** | English (`en_GB`), Dutch (`nl_NL`) |

---

## Documentation Guide

1. **[Installation and Upgrading](Installation-and-Upgrading)** — Requirements, Marketplace or manual installation, required permissions, and upgrading from v1.x.
2. **[Pattern Configuration](Pattern-Configuration)** — Complete field-by-field guide to all three pattern configuration tabs (*Pattern rules*, *Permissions*, and *Notifications & notes*).
3. **[Regex Cookbook](Regex-Cookbook)** — Copy-paste patterns for Jira, GitHub/GitLab, ServiceNow, bracketed references, and monitoring alerts (Zabbix, Nagios, Checkmk, PRTG).
4. **[Pattern Simulator](Pattern-Simulator)** — How to dry-run regex rules against sample subjects and historical GLPI tickets before enabling them.
5. **[Mailgate and Security Architecture](Mailgate-and-Security-Architecture)** — How batch IMAP processing works (including Microsoft 365 Exchange Online), sender verification policies, multi-entity boundaries, and CSP readiness.
6. **[Audit Log, Diagnostics and Troubleshooting](Audit-Log-Diagnostics-and-Troubleshooting)** — Reading audit events, configuring the `cleanLogs` automatic action, running sanity checks, and resolving common issues.

---

## Quick Start

1. Install and enable **TicketFilter** under **Setup > Plugins** (or via GLPI Marketplace).
2. Open **Setup > Ticket filter** (or click **Configure** on the plugin entry).
3. Switch to the **Pattern simulator** tab to test a regular expression containing the required named capture group `(?<match>...)` against a sample subject and recent tickets.
4. Switch back to **Filter patterns**, click **Add new pattern** (or review the inactive example rule *Jira Issue Matcher*), configure your **Permissions** and **Notifications & notes**, enable **Active**, and save.
5. Monitor matches, skips, and merges in the **Audit log** tab.

---

## Support & Releases

* **Source & Releases:** [github.com/DonutsNL/ticketfilter/releases](https://github.com/DonutsNL/ticketfilter/releases)
* **Issue Tracker:** [github.com/DonutsNL/ticketfilter/issues](https://github.com/DonutsNL/ticketfilter/issues)
