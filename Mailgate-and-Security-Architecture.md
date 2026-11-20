# Mailgate and Security Architecture

This page explains how TicketFilter integrates with GLPI's `MailCollector` during multi-email batches, how security boundaries are enforced, and how the plugin complies with GLPI's Content Security Policy (CSP).

---

## 1. Mailgate Batch Processing Flow

TicketFilter hooks into `Hooks::PRE_ITEM_ADD` on `Ticket` and `NotImportedEmail`.

### Why Mid-Batch IMAP Mutations Are Avoided

Calling `MailCollector::deleteMails()` directly inside `pre_item_add` alters IMAP message sequence numbers while GLPI's collector loop is still iterating through the mailbox, causing subsequent messages in the same batch to fail with IMAP lookup errors.

Instead, TicketFilter separates **ticket merging** from **mailbox cleanup**:

1. **During the batch (`FilterEngine::preItemAdd`):**
   * Evaluates active patterns against the incoming ticket.
   * Merges the email into the authorized target ticket as an `ITILFollowup` and appends a separate private audit followup (`is_private = 1`, `users_id = 0`, `_disablenotif = true`).
   * Queues the verified collector ID, UID, and Message-ID in memory (`FilterEngine::$mergedMailgateMessages`) **only when an active `MailCollector` instance is present on the call stack**.
   * Cancels duplicate ticket creation by setting `$item->input = false`.
2. **Suppressing false error records (`FilterEngine::preNotImportedEmailAdd`):**
   * Intercepts the resulting `NotImportedEmail` hook for queued messages so GLPI does not log bogus *"Operation failed"* rows in `glpi_notimportedemails`.
3. **At PHP shutdown (`FilterEngine::handleMailgateShutdown`):**
   * Groups queued UIDs by collector, sorts UIDs in descending order, opens one dedicated IMAP connection per collector, moves merged messages to `MailCollector::ACCEPTED_FOLDER`, and explicitly calls `$mailCollector->storage->close()` so servers such as **Microsoft 365 Exchange Online** immediately commit and expunge the move.
   * Removes any stray `glpi_notimportedemails` records and adjusts the GLPI session redirect banner (`errors=N` -> corrected count + merge confirmation notice).

### Batch Lifecycle Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Mailbox as IMAP Server
    participant MC as GLPI MailCollector
    participant Engine as FilterEngine
    participant Processor as TicketProcessor
    participant DB as GLPI Database
    participant Shutdown as Shutdown Handler

    MC->>Mailbox: Fetch message headers in batch
    Mailbox-->>MC: Message list (UID 1001, UID 1002)

    MC->>Engine: pre_item_add hook for UID 1001
    Engine->>DB: Search candidate tickets (lowest ID first)
    Engine->>Processor: verifySender against sender_policy
    Processor->>DB: Add email content as ITILFollowup
    Processor->>DB: Add private audit followup (is_private=1, _disablenotif=true)
    Engine->>Engine: Queue UID 1001 in memory (no IMAP mutation)
    Engine-->>MC: Cancel duplicate ticket ($item->input = false)

    MC->>Engine: pre_item_add hook on NotImportedEmail
    Engine-->>MC: Suppress bogus error record

    MC->>DB: Process remaining emails in batch cleanly

    Shutdown->>Mailbox: Open dedicated collector connection
    Shutdown->>Mailbox: Move queued UIDs to accepted folder
    Shutdown->>Mailbox: Close storage (explicit LOGOUT and EXPUNGE)
    Shutdown->>DB: Cleanup stray notimportedemails rows
    Shutdown->>Shutdown: Adjust session error count and add confirmation banner
```

### Decision Flow per Incoming Ticket

```mermaid
flowchart TD
    Start(["Incoming ticket or email"]) --> Hook["Hooks::PRE_ITEM_ADD"]
    Hook --> Channel{"Execution channel enabled<br/>(Mailgate / API / Web)?"}
    Channel -- No --> StandardTicket["Create standard new GLPI ticket"]
    Channel -- Yes --> Entity{"Ticket entity within<br/>pattern entity scope?"}
    Entity -- No --> LogEntity["Log SKIPPED_ENTITY_MISMATCH"]
    LogEntity --> StandardTicket
    Entity -- Yes --> Regex{"Regex matches<br/>(?&lt;match&gt;...) token?"}
    Regex -- No --> StandardTicket
    Regex -- Yes --> Pool["Search non-deleted tickets<br/>(LIKE-escaped, ordered by id ASC)"]
    Pool --> Found{"Candidate ticket found?"}
    Found -- No --> StandardTicket
    Found -- Yes --> Verify{"Sender authorized<br/>under sender_policy?"}
    Verify -- Yes --> Process["TicketProcessor::processTicket"]
    Verify -- No --> Fallback{"unmatched_sender_action"}
    Fallback -- "new_ticket" --> StandardTicket
    Fallback -- "private_followup" --> ProcessPrivate["Add private followup to oldest candidate"]
    Fallback -- "reject" --> Discard["Cancel ticket creation and log skip"]
    Process --> CancelDup["Cancel new ticket creation"]
    ProcessPrivate --> CancelDup
```

---

## 2. Security Controls

| Control | Implementation Details |
| :--- | :--- |
| **Mailgate Fault Isolation** | `FilterEngine::preItemAdd()` and `preNotImportedEmailAdd()` wrap all processing in top-level `try ... catch (\Throwable)` blocks so unexpected database or regex errors never halt mail collection. |
| **Interactive Anti-Spoofing** | In Web UI and authenticated API contexts (where no active `MailCollector` is on the stack), sender identity is derived exclusively from `Session::getLoginUserID()`—caller-supplied `_users_id_requester` / `_head` fields are ignored—and `$targetTicket->canAddFollowup()` is enforced even under `POLICY_OPEN`. |
| **Actor Isolation** | Merging an email never promotes an unauthorized or anonymous sender to a ticket actor. |
| **Private Audit Trail Separation** | Rule match provenance, reopen messages, and auto-solve notices are written as separate private followups (`is_private = 1`, `users_id = 0`, `_disablenotif = true`) rather than appended to customer-visible email followups. |
| **Multi-Entity Scoping** | Patterns only execute against tickets inside their own entity (plus child entities when `is_recursive = 1`) and only query target tickets within that same entity boundary. |
| **SQL Wildcard Escaping** | Extracted tokens have `%` and `_` escaped via `addcslashes()` before executing `LIKE` queries against `glpi_tickets.name`. |
| **Access Control** | Configuration routes enforce `Session::checkRight('config', UPDATE)`; `FilterPattern` binds all lifecycle permissions (`canView`, `canCreate`, `canUpdate`, `canDelete`, `canPurge`, and item methods) strictly to GLPI's `config` right. |

---

## 3. GLPI Content Security Policy (CSP) Readiness

Starting with version **`2.0.3`**, TicketFilter declares `'csp_compliant' => true` in `plugin_version_ticketfilter()` and adheres strictly to GLPI's nonce-based Content Security Policy (`script-src 'nonce-<random>' 'unsafe-eval'`):

* **Zero inline event handlers** (`onclick`, `onchange`, `oninput`, `onsubmit`, etc.) across all Twig templates and PHP files.
* **Zero `javascript:` URLs**—all interactive links and buttons use standard `<button>` / `<a href="#">` controls with `data-*` attributes and delegated event listeners inside literal Twig `<script>` blocks (which receive GLPI's per-request nonce automatically).
* **Zero `.innerHTML` / `.outerHTML` DOM sinks**—all dynamic alerts, badges, buttons, and table rows are built with `document.createElement()`, `textContent`, and `replaceChildren()`.
* **Automated Verification:** `tests/BackwardCompatibilityAndCspTest.php` statically scans all templates and PHP source files and runs isolated GLPI 11 and GLPI 12 probes on every release build.
