# Regex Cookbook

TicketFilter uses PHP's **PCRE2** engine. Every match rule must include the named capture group `(?<match>...)`, and every optional auto-solve rule must include `(?<solved>...)`.

---

## Delimiter Rules

* You may wrap patterns with standard delimiters (`/`, `#`, `~`, `@`, `!`) and optional PCRE flags such as `i` (case-insensitive) or `u` (UTF-8).
* If you omit delimiters, TicketFilter automatically wraps the expression in `/.../`.
* Including delimiters explicitly is recommended so you can control case sensitivity (`i`) and avoid escaping surprises.

---

## Ready-to-Use Recipes

### 1. Jira Issue Keys

Matches subjects like `Re: [Update] (JIRA-1234) Database timeout` or `PROJ-42: Deployment failed`.

* **Parenthesized Jira key (matches `(PROJ-1234)`):**
  ```regex
  /.*?(?<match>\([A-Z]{2,10}-[0-9]{1,6}\)).*/i
  ```
* **Bare Jira key (matches `PROJ-1234` anywhere with word boundaries):**
  ```regex
  /\b(?<match>[A-Z]{2,10}-[0-9]{1,6})\b/
  ```
* **Optional Auto-Solve:**
  ```regex
  /.*?(?<solved>Resolved|Closed|Done).*/i
  ```

### 2. GitHub / GitLab Issues & Pull Requests

Matches subjects like `Re: [org/repo] Fix login loop (#1428)`.

* **Match Pattern:**
  ```regex
  /.*?(?<match>#[0-9]{1,6}).*/
  ```
* **Optional Auto-Solve:**
  ```regex
  /.*?(?<solved>Closed|Merged|Fixed).*/i
  ```
* **Tip:** If your organization uses `#123` for multiple repositories, include the repository prefix in the capture group to prevent collisions:
  ```regex
  /(?<match>\[[a-z0-9_.-]+\/[a-z0-9_.-]+\].*?#[0-9]{1,6})/i
  ```

### 3. ServiceNow Incidents, Requests & Tasks

Matches `INC0012345`, `REQ0009876`, `RITM0011223`, or `TASK0045678`.

* **Match Pattern:**
  ```regex
  /\b(?<match>(?:INC|REQ|RITM|TASK)[0-9]{7})\b/i
  ```
* **Optional Auto-Solve:**
  ```regex
  /\b(?<solved>Resolved|Closed)\b/i
  ```

### 4. Generic Bracketed Reference IDs

Matches `[REF-2026-0091]`, `[CASE#8842]`, or `[VENDOR-456]`.

* **Match Pattern:**
  ```regex
  /.*?\[(?<match>[A-Za-z0-9_\-#]{4,32})\].*/
  ```

### 5. Monitoring Systems (Zabbix, Nagios, Checkmk, PRTG, Azure Monitor)

Monitoring tools typically send a **PROBLEM** / **ALERT** email followed later by an **OK** / **RESOLVED** / **RECOVERY** email containing the same event ID or host+check pair.

* **Example A — Zabbix Event ID (`Event ID: 987654`):**
  * **Match Pattern:**
    ```regex
    /Event ID:\s*(?<match>[0-9]{4,12})/i
    ```
  * **Auto-Solve Pattern:**
    ```regex
    /\b(?<solved>OK|RESOLVED|RECOVERY)\b/i
    ```
  * **Recommended Settings:**
    * **Target status when resolved:** `Closed` (`6`)
    * **Merge when:** `Requesters match` (if all alerts come from the same monitoring sender address)
    * **Do not send email notification when merging:** Enabled (prevents bouncing GLPI replies back to a `noreply@` monitoring inbox)

* **Example B — Host & Service Pair (`[PROBLEM] web-01 / Disk Space` -> `[OK] web-01 / Disk Space`):**
  * **Match Pattern:**
    ```regex
    /\]\s*(?<match>[A-Za-z0-9._-]+\s*\/\s*[A-Za-z0-9 ._-]{3,60})/
    ```
  * **Auto-Solve Pattern:**
    ```regex
    /\[(?<solved>OK|RECOVERY|RESOLVED)\]/i
    ```

### 6. External Vendor Helpdesk References

Matches vendor ticket references such as `Ticket#2026112010000123` (OTRS / Znuny) or `[Case 00451234]` (Salesforce).

* **OTRS / Znuny:**
  ```regex
  /(?<match>Ticket#[0-9]{10,20})/i
  ```
* **Salesforce Case Number:**
  ```regex
  /Case\s*#?\s*(?<match>[0-9]{6,10})/i
  ```

---

## Best Practices & Pitfalls

1. **Always include distinctive anchors or prefixes.** Avoid overly generic captures like `(?<match>[0-9]+)`—a bare number such as `2026` or `10` will match dozens of unrelated GLPI tickets and trigger collisions.
2. **Set a tight `Max ID length`.** Keep `TicketMatchStringLength` close to your real identifier length (e.g. `20`–`30` characters) to block accidental greedy captures.
3. **Avoid nested quantifiers** like `(.+)+` or `(.*)*` to prevent catastrophic regex backtracking.
4. **Always dry-run with the [Pattern Simulator](Pattern-Simulator)** against both sample subjects and existing historical tickets before activating a rule in production.
