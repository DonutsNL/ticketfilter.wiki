# Audit Log, Diagnostics and Troubleshooting

## 1. Audit Log

Open **Setup > Ticket filter > Audit log** to inspect the 100 most recent filter evaluations recorded in `glpi_plugin_ticketfilter_logs`. Use the search input at the top right to filter rows in real time by ticket ID, pattern name, token, sender, subject, or action.

### Event Types

| Action Constant | UI Badge | Description |
| :--- | :--- | :--- |
| `MERGED_FOLLOWUP` | **Merged followup** | Incoming email matched an existing ticket and was added as a followup. |
| `TICKET_REOPENED` | **Reopened** | A closed target ticket was reopened within `max_reopen_age_days`. |
| `TICKET_SOLVED` | **Solved** | A target ticket matched `SolvedMatchString` and transitioned to **Solved** or **Closed**. |
| `SKIPPED_SENDER_POLICY` | **Policy skipped** | Matching ticket found, but sender failed `sender_policy` (created new ticket or discarded per fallback action). |
| `SKIPPED_REOPEN_DISABLED` | *(Info/Warning)* | Matched ticket is closed and `ReopenClosedTickets` is disabled. |
| `SKIPPED_MAX_AGE_EXCEEDED` | *(Info/Warning)* | Matched ticket was closed longer ago than `max_reopen_age_days`. |
| `SKIPPED_AMBIGUOUS_COLLISION` | **Collision aborted** | Token matched multiple tickets ambiguously. |
| `SKIPPED_ENTITY_MISMATCH` | *(Info)* | Incoming ticket belongs to an entity outside the pattern's entity scope. |
| `ERROR` | **Error** | Token exceeded `TicketMatchStringLength`, mailgate folder move failed, or an exception was caught by mailgate isolation. |

### Log Retention (`cleanLogs` Automatic Action)

TicketFilter registers a GLPI automatic action to purge aged rows from `glpi_plugin_ticketfilter_logs`:

1. Navigate to **Setup > Automatic actions** and search for `cleanLogs` (`GlpiPlugin\Ticketfilter\Cron\CleanLogsTask`).
2. Adjust **Log retention period (in days, 0 for infinite)** — default is **60 days**.
3. Runs daily in either internal or CLI cron mode.

### File Logging

All audit events and caught exceptions are also appended to GLPI's plugin log file:

```text
<GLPI_ROOT>/files/_log/ticketfilter.log
```

---

## 2. System Diagnostics

Open **Setup > Ticket filter > System diagnostics** to verify runtime health:

* Confirms `glpi_plugin_ticketfilter_filterpatterns` exists.
* Confirms `glpi_plugin_ticketfilter_logs` exists.
* Executes a live `preg_match('/(?<match>test)/', 'test', $m)` check to confirm PCRE2 named capture groups work properly.

---

## 3. Troubleshooting FAQ

### Emails are creating duplicate tickets instead of merging

Check these items in order:

1. **Pattern active?** Verify the pattern has **Active** enabled on the **Filter patterns** tab.
2. **Execution channel enabled?** Open the pattern -> **Permissions** tab -> verify **Mailgate** is checked (and **API** / **Web UI** if testing from those channels).
3. **Regex captures the exact string inside the existing ticket title?** Test the pattern and subject in the **Pattern simulator** tab. Remember: TicketFilter searches `glpi_tickets.name LIKE '%<extracted_token>%'`. If the captured token includes extra characters (such as parentheses or brackets) that do not appear in the original GLPI ticket title, the search will find zero candidates.
4. **Sender authorized?** Check the **Audit log** tab for `SKIPPED_SENDER_POLICY`. If external monitoring tools or colleagues reply from another address, switch **Merge when** from *Requesters match* to *An actor matches*, *Sender domain matches*, or *Always*.
5. **Entity mismatch?** Check the **Audit log** tab for `SKIPPED_ENTITY_MISMATCH`. Verify the pattern's entity and recursive setting cover the entity where MailCollector creates tickets.
6. **Target ticket closed?** If the existing ticket is closed, enable **Reopen ticket if closed** and verify `max_reopen_age_days` covers the ticket's `closedate`.

### Emails remain in the Inbox on Microsoft 365 Exchange Online

* Ensure your GLPI **Receiver** (**Setup > Receivers**) has an **Accepted mail archive folder** configured (e.g. `INBOX/Processed` or `Archive`).
* Check `files/_log/ticketfilter.log` for `Mailbox shutdown cleanup warning` or `Storage close warning` entries, which report IMAP folder permission or naming mismatches.

### Auto-solve keyword matches, but ticket status does not change

* Open the pattern -> **Pattern rules** tab -> ensure **Enable automated ticket resolution** (`enable_auto_solve`) is switched **On**.
* Confirm the **Auto-solve keyword pattern** contains the named group `(?<solved>...)` (not `(?<match>...)`) and that the matched keyword does not exceed **Max keyword length**.

### HTTP 403 Forbidden when saving patterns or running the simulator

* Verify your GLPI profile has **Setup (`config`) -> Update** permission.
* On GLPI 11 (token-based CSRF), reload the configuration page once if your session expired; TicketFilter automatically refreshes CSRF tokens on every AJAX response.

### Fatal `TypeError` in `FilterPattern::canView()` on GLPI 11

* Fixed in **`2.0.3`**. Earlier `2.0.0`–`2.0.2` releases returned GLPI 11's bitwise integer from `Session::haveRight()` directly inside a `strict_types=1` `: bool` method. Upgrade to **`2.0.3`** or later.

### GLPI 12 `migration:unsigned_keys` warning on `entities_id`

* Fixed in **`2.0.2`** and later. Opening and saving any pattern or running the plugin upgrade automatically converts `glpi_plugin_ticketfilter_filterpatterns.entities_id` to `INT UNSIGNED`.

---

## Reporting a Bug

When opening an issue on [GitHub Issues](https://github.com/DonutsNL/ticketfilter/issues), please include:

1. GLPI version (e.g. `11.0.x` or `12.0.x`) and PHP version.
2. TicketFilter plugin version.
3. Relevant excerpts from `files/_log/php-errors.log` and `files/_log/ticketfilter.log` (with credentials and personal emails redacted).
4. Sample subject and regex pattern (tested in the **Pattern simulator**).
