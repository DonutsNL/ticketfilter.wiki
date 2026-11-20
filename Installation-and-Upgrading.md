# Installation and Upgrading

## Prerequisites

* **GLPI:** `11.0.0` through `12.x`
* **PHP:** `8.0` or higher
* **PHP Extensions:** `pcre` (PCRE2 with named capture group support `(?<match>...)`)
* **GLPI Permissions:** Administrator profile with **Setup (`config`) -> Update** rights to install plugins and manage filter patterns (`READ` right for viewing dropdown metadata).

---

## Option 1: Install via GLPI Marketplace (Recommended)

1. In GLPI, navigate to **Setup > Plugins** and open the **Marketplace** tab.
2. Search for **Ticket Filter** (`ticketfilter`).
3. Click **Download**, then **Install**, and finally **Enable**.
4. Clear or refresh your browser session if the **Setup > Ticket filter** menu entry does not appear immediately.

---

## Option 2: Manual Installation from GitHub Releases

1. Download the latest `ticketfilter_<version>.zip` archive from the [GitHub Releases](https://github.com/DonutsNL/ticketfilter/releases) page.
2. Extract the archive into your GLPI `plugins/` directory so the directory path is:
   ```text
   <GLPI_ROOT>/plugins/ticketfilter/setup.php
   ```
3. Ensure your web server user owns or can read the plugin directory and files.
4. In GLPI, navigate to **Setup > Plugins**.
5. Locate **TicketFilter**, click **Install**, and then click **Enable**.

### What Installation Creates

During installation (`plugin_ticketfilter_install()`):

* Creates table `glpi_plugin_ticketfilter_filterpatterns` with an inactive example rule (*Jira Issue Matcher*) for reference.
* Creates table `glpi_plugin_ticketfilter_logs` for the audit trail.
* Registers the GLPI automatic action `cleanLogs` (`GlpiPlugin\Ticketfilter\Cron\CleanLogsTask`) with a default retention of 60 days.
* Resets GLPI caches automatically via `CacheManager`.

---

## Verifying the Installation

1. Navigate to **Setup > Ticket filter** (or click **Configure** next to TicketFilter in **Setup > Plugins**).
2. Open the **System diagnostics** tab.
3. Confirm that all three checks report **Pass**:
   * Patterns table (`glpi_plugin_ticketfilter_filterpatterns`) exists.
   * Audit log table (`glpi_plugin_ticketfilter_logs`) exists.
   * PCRE2 regex engine supports named capture groups.

---

## Upgrading

### Upgrading Between `2.0.x` Releases (e.g. `2.0.0` / `2.0.1` / `2.0.2` -> `2.0.3`)

1. Update via GLPI Marketplace, or replace the `plugins/ticketfilter` directory with the new release archive.
2. In **Setup > Plugins**, click **Upgrade** (if prompted) and **Enable**.
3. On GLPI 11/12 CLI, you can verify database foreign-key compliance at any time:
   ```bash
   php bin/console migration:unsigned_keys
   ```
   Since `2.0.2`, `entities_id` on `glpi_plugin_ticketfilter_filterpatterns` is automatically migrated to `INT UNSIGNED` during installation or pattern save (`FilterPattern::ensureSchema()`).

### Upgrading from `1.x` to `2.0.x`

* Existing patterns in `glpi_plugin_ticketfilter_filterpatterns` are preserved automatically; incremental column migrations add `sender_policy`, `unmatched_sender_action`, `max_reopen_age_days`, `is_private_followup`, `reopen_message_template`, `solved_message_template`, `entities_id`, `is_recursive`, `apply_to_mailgate`, `apply_to_api`, `apply_to_web`, `enable_auto_solve`, and `auto_solve_status`.
* **Review sender authorization policies after upgrading:** New columns default to safe values (`sender_policy = strict_requester`, `unmatched_sender_action = new_ticket`, `apply_to_mailgate = 1`, `apply_to_api = 0`, `apply_to_web = 0`, `enable_auto_solve = 0`).
* If you previously used `SolvedMatchString` in `1.x`, open each pattern and explicitly enable **Enable automated ticket resolution** (`enable_auto_solve`) on the **Pattern rules** tab.

---

## Uninstalling

1. In GLPI, navigate to **Setup > Plugins**.
2. Click **Disable**, then **Uninstall** on **TicketFilter**.
3. Uninstalling removes `glpi_plugin_ticketfilter_filterpatterns`, `glpi_plugin_ticketfilter_logs`, and unregisters the `cleanLogs` automatic action.
