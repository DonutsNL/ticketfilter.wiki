# Pattern Configuration

Open **Setup > Ticket filter** to access the **Filter patterns** tab. Click **Add new pattern** or click an existing pattern name / edit button to open the 3-tab configuration modal.

> **Evaluation Order:** Active patterns are evaluated in ascending ID order (`id ASC`). Evaluation stops at the first pattern that matches an existing authorized ticket (or triggers a `reject` / `private_followup` unmatched action).

---

## Tab 1: Pattern Rules

### General Fields

| Field | Required | Description |
| :--- | :---: | :--- |
| **Pattern name** | Yes | Descriptive name shown in the dashboard, audit log, and private intervention notes (e.g. `Jira Issue Matcher`). |
| **Active** | No | Enables or disables this rule. Newly installed examples start inactive so you can review them first. |
| **Description / notes** | No | Optional administrative note explaining which external system or mailbox this rule targets. |

### Identifier Matching

| Field | Default | Description |
| :--- | :--- | :--- |
| **Ticket identifier pattern (regex)** | *(Required)* | PCRE2 regular expression containing the named capture group `(?<match>...)`. The captured substring is searched against existing GLPI ticket titles (`glpi_tickets.name`). |
| **Max ID length** | `255` | Maximum character length allowed for the extracted `(?<match>...)` token. If a regex matches a longer string, the match is ignored and logged as an error to prevent accidental broad matches. |
| **Also search email body** | Off | If the identifier is not found in the email subject, TicketFilter also runs the regex against the ticket/email body (`content`). |

### Auto-Solve / Close (Optional)

Toggle **Enable automated ticket resolution** to inspect the incoming subject for a secondary resolution keyword whenever a ticket is merged by this pattern.

| Field | Default | Description |
| :--- | :--- | :--- |
| **Auto-solve keyword pattern** | *(Empty)* | Optional regex containing the named capture group `(?<solved>...)`, e.g. `/.*?(?<solved>Resolved\|Closed).*/i`. |
| **Max keyword length** | `255` | Maximum character length for the extracted `(?<solved>...)` token. |
| **Target status when resolved** | **Solved** (`5`) | Choose **Solved** (`5`) for standard helpdesk workflows or **Closed** (`6`) for monitoring tools (Zabbix, Nagios, Checkmk) whose recovery emails should close alert tickets directly. |

---

## Tab 2: Permissions

### Sender Authorization (`Merge when`)

Before merging an incoming message into an existing ticket, TicketFilter verifies the sender against the target ticket's actors (`Ticket_User`):

| Policy | Value | Behavior |
| :--- | :--- | :--- |
| **Requesters match (ticket creator only)** | `strict_requester` | *(Default, strictest)* Only users or email addresses listed as a **Requester** on the target ticket can merge into it. |
| **An actor matches** | `any_actor` | Any **Requester**, **Technician (Assignee)**, or **Observer** on the target ticket can merge. |
| **Sender domain matches** | `same_domain` | Any sender whose email domain (e.g. `@company.com`) matches the domain of a Requester on the target ticket can merge. |
| **Always (allow any sender)** | `open` | Any sender can merge if the ticket identifier matches. Use carefully (for example, dedicated internal monitoring mailboxes). |

> **Interactive Web/API Sessions:** When a logged-in user submits via Web UI or API, TicketFilter derives the sender strictly from `Session::getLoginUserID()` (never from form input fields) and additionally requires GLPI followup rights (`canAddFollowup()`) on the target ticket—even when the policy is set to **Always**.

### Fallback Action (`If sender does not match`)

Specifies what happens when a matching ticket exists in GLPI, but the incoming sender fails the **Merge when** policy on all candidate tickets:

| Fallback Action | Value | Behavior |
| :--- | :--- | :--- |
| **Create a standard new ticket** | `new_ticket` | *(Default)* Does not merge; GLPI proceeds to create a separate new ticket normally. |
| **Add as private followup** | `private_followup` | Appends the message to the oldest matching ticket as a **private** followup (`is_private = 1`) visible only to technicians. |
| **Discard email** | `reject` | Cancels ticket creation and logs a `SKIPPED_SENDER_POLICY` audit record. |

### Closed Ticket Lifecycle

| Field | Default | Description |
| :--- | :--- | :--- |
| **Reopen ticket if closed** | Off | When enabled, a matching followup on a **Closed** ticket transitions the ticket back to **Incoming** (`INCOMING`), records a private reopen note, and merges the incoming message. When disabled, closed tickets are not modified and GLPI creates a new ticket. |
| **Maximum age for reopening (days)** | `30` | Prevents reopening old archived tickets ("zombie tickets"). If `closedate` is older than this threshold, reopening is skipped and a new ticket is created instead. |

### Execution Channels

Select which ticket creation channels evaluate this pattern:

* **Mailgate** (`apply_to_mailgate`, enabled by default): Incoming email collectors (`MailCollector`).
* **API / Webhooks** (`apply_to_api`, disabled by default): REST / XML-RPC API and CLI ticket creations.
* **Web UI** (`apply_to_web`, disabled by default): Manual ticket creation in the browser interface.

---

## Tab 3: Notifications & Notes

### Notification Suppression

* **Do not send email notification when merging** (`SuppressNotification`): Passes `_disablenotif = true` when adding the merged email as a followup, preventing automated reply loops between GLPI and external ticketing or monitoring platforms.
* Internal TicketFilter audit notes (reopen notes, auto-solve notes, and merge provenance notes) are **always** created as private followups (`is_private = 1`, `users_id = 0`, `_disablenotif = true`) so technical details never leak to external requesters.

### Intervention Note Templates

Leave either field blank to use the built-in default message:

* **Default reopen note:**
  ```text
  This ticket was reopened by automated rule "{pattern_name}" (match: {match_token}, sender: {sender_email}).
  ```
* **Default auto-solve / close note:**
  ```text
  This ticket was marked as solved by automated rule "{pattern_name}" (keyword: {solved_token}, sender: {sender_email}).
  ```

### Supported Placeholders

Click any placeholder badge in the modal to insert it at the cursor position of the focused note field:

| Placeholder | Value Substituted |
| :--- | :--- |
| `{pattern_name}` | Name of the matched filter pattern |
| `{pattern_id}` | Database ID of the matched filter pattern |
| `{match_token}` | Extracted identifier captured by `(?<match>...)` |
| `{solved_token}` | Extracted keyword captured by `(?<solved>...)` *(auto-solve note)* |
| `{sender_email}` | Normalized email address of the incoming sender |
| `{subject}` | Incoming email/ticket subject line |
| `{ticket_id}` | GLPI ID of the target ticket |
| `{datetime}` | Execution timestamp (`YYYY-MM-DD HH:MM:SS`) |
| `{date}` | Execution date (`YYYY-MM-DD`) |
| `{time}` | Execution time (`HH:MM:SS`) |

---

## Multi-Entity Isolation & Candidate Selection

* **Entity scoping:** Each pattern has an `entities_id` and `is_recursive` flag. TicketFilter only applies a pattern when the incoming ticket belongs to the pattern's entity (or a child entity when recursive), and searches for existing tickets strictly within that same entity scope.
* **Original-ticket prioritization:** Candidate tickets matching the extracted token are queried in ascending ID order (`id ASC`), so the original ticket is always evaluated first.
* **LIKE wildcard escaping:** Characters `%` and `_` inside extracted tokens are escaped automatically before database search so tokens like `ALERT_100%` never match unrelated tickets.
