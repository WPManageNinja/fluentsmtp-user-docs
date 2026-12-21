# Remove All FluentSMTP Data

FluentSMTP keeps its settings and email logs when you deactivate or delete the plugin. This is on purpose, so a reinstall picks up where you left off. If you want a clean removal, delete the data yourself by following the steps below –

> [!Warning]
> Take a full database backup first. Deleting `fluentmail-settings` removes your saved connections, including SMTP passwords and API keys.

## What FluentSMTP Stores

| Type | Name | What it holds |
|---|---|---|
| Database table | `{prefix}fsmpt_email_logs` | Your email logs |
| Option | `fluentmail-settings` | Connections, API keys and general settings |
| Option | `_fluent_smtp_notify_settings` | Alert and notification settings |
| Option | `_fluentmail_last_email_digest` | Last email digest run |
| Option | `_fluentmail_last_generated_state` | Internal state |
| Option | `_fluentsmtp_dismissed_timestamp` | Dismissed admin notices |
| Option | `_fluentsmtp_intended_outlook_info` | Outlook connection setup |
| Option | `_fluentsmtp_sub_update` | Update notice state |
| Option | `_fsmtp_last_notification_sent` | Last failure alert sent |
| Option | `fluent_smtp_docs_v1_last_success` | Cached docs timestamp |
| Transient | `fluent_smtp_docs_v1` | Cached docs |
| Cron event | `fluentmail_do_daily_scheduled_tasks` | Daily log cleanup, digest and health check. Deactivating the plugin removes it. |

FluentSMTP adds no user meta and no files.

## Remove the Data with WP-CLI

First, deactivate and delete FluentSMTP from **Plugins** in your WordPress dashboard.

Then, run these commands from your site's root folder:

```bash
wp db query "DROP TABLE IF EXISTS $(wp db prefix)fsmpt_email_logs"
wp option delete fluentmail-settings _fluent_smtp_notify_settings _fluentmail_last_email_digest _fluentmail_last_generated_state _fluentsmtp_dismissed_timestamp _fluentsmtp_intended_outlook_info _fluentsmtp_sub_update _fsmtp_last_notification_sent fluent_smtp_docs_v1_last_success
wp transient delete fluent_smtp_docs_v1
wp cron event unschedule fluentmail_do_daily_scheduled_tasks
```

> [!Note]
> On a multisite network, run the commands for each site with `--url=<site-url>`.

## Without WP-CLI

Use a database tool such as phpMyAdmin. Drop the `{prefix}fsmpt_email_logs` table, then delete the rows listed above from the `{prefix}options` table. The transient rows are named `_transient_fluent_smtp_docs_v1` and `_transient_timeout_fluent_smtp_docs_v1`.
