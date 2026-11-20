# Pattern Simulator

The **Pattern simulator** tab (**Setup > Ticket filter > Pattern simulator**) lets administrators validate regular expressions and inspect matching tickets in a **read-only dry run** without creating followups, modifying tickets, or sending notifications.

---

## 1. Single Email Tester

Use the left card (**Single email tester**) to test how a candidate regex behaves against a specific incoming email subject.

### Quick Presets

Click **Regex presets** in the top-right corner of the card to populate both the **Single email tester** and **Existing tickets tester** with tested starting expressions:

* **Jira:** `/.*?(?<match>\([A-Z]{2,10}-[0-9]{1,6}\)).*/i`
* **GitHub / GitLab:** `/.*?(?<match>#[0-9]{1,6}).*/`
* **ServiceNow:** `/.*?(?<match>(?:INC|REQ|TASK)[0-9]{7}).*/i`
* **Bracketed:** `/.*?\[(?<match>[A-Za-z0-9_\-#]+)\].*/`

### Inputs

1. **Ticket identifier pattern (regex):** Your candidate regex containing `(?<match>...)`.
2. **Sample email subject:** A realistic subject line (e.g. `Re: (JIRA-1042) Database cluster outage update`).
3. **Sample sender email (optional):** When provided, the simulator also checks whether that sender would be authorized under the default requester policy (`strict_requester`) against matching tickets.
4. **Auto-solve keyword pattern (optional):** Test a `(?<solved>...)` regex at the same time.

### Interpreting Results

| Simulated Action | Meaning |
| :--- | :--- |
| `WOULD_MERGE_FOLLOWUP` | The pattern extracted a token, found an open matching ticket, and would append the email as a followup. |
| `WOULD_REOPEN_AND_MERGE` | The matched target ticket is currently **Closed**; if reopening is enabled on the pattern, it would be reopened and merged. |
| `WOULD_MERGE_AND_SOLVE` | Both `(?<match>...)` and `(?<solved>...)` matched; the ticket would be merged and transitioned to Solved/Closed. |
| `WOULD_REOPEN_MERGE_AND_SOLVE` | The matched ticket is closed and both match and solve patterns triggered. |
| `WOULD_SKIP_UNMATCHED_SENDER` | A matching ticket exists, but the sample sender email is not authorized under the sender policy (fallback action would run). |
| `NO_EXISTING_TICKET_FOUND` | The regex extracted a token successfully, but no non-deleted GLPI ticket currently contains that token in its title (so GLPI would create a new ticket). |
| `NO_MATCH` | The regex compiled cleanly but did not match the sample subject (normal non-match, no error). |
| `INVALID_REGEX` | The pattern has a syntax error or is missing the required `(?<match>...)` capture group. |

If multiple existing tickets share the extracted token, the simulator displays a **Collision** warning badge and lists all matching GLPI ticket links so you can tighten your regex.

---

## 2. Existing Tickets Tester

Use the right card (**Existing tickets tester**) to scan the most recent **25, 50, 100, or 200** non-deleted GLPI tickets against a candidate regex.

### Summary Counters

* **Scanned:** Total recent tickets evaluated.
* **Matched:** Tickets whose titles matched the regex and produced a non-empty `(?<match>...)` token.
* **Collisions:** Matched tickets whose extracted token appears in **more than one** ticket in the database.

### Status Badges

* **Unique** (green): The extracted token identifies exactly one ticket—ideal for deterministic merging.
* **Collision** (red): Multiple tickets contain the same extracted token. Before activating the rule, verify whether those are genuinely duplicate threads (where TicketFilter will prioritize the lowest ticket ID) or whether your regex is too broad and needs tighter anchors.
