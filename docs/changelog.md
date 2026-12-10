# Changelog

Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in FluentSMTP.

## FluentSMTP v2.5.0

_Released on December 7, 2026_

::: code-group

```markdown [✨ Newly Added]
• Redesigns the connection form, with a sidebar of setup steps for every email service
• Adds the SparkPost EU region and the remaining Amazon SES regions
• Adds custom headers on Brevo and SMTP2GO
• Adds inline images on toSend, Brevo and Elastic Email
• Adds the SMTP server's reason for a failed send to the email log
```

```markdown [🚀 Improvements]
• Moves Elastic Email to its v4 API
• Improves security: the Elastic Email and toSend API keys are sent in a header, not the URL
```

```markdown [🐞 Bug fixes]
• Fixes errors on Netcore
• Fixes non-UTF-8 email on Elastic Email
• Fixes non-ASCII text lost on resend, and other minor issues
```

:::

## FluentSMTP v2.4.5

_Released on November 4, 2026_

::: code-group

```markdown [✨ Newly Added]
• Adds the SendGrid EU region and an API region choice for SMTP2GO
• Adds support for in-memory attachments (such as generated PDF invoices) and inline images on API providers
• Adds a warning before resending a logged email whose attachments can't be included
```

```markdown [🚀 Improvements]
• Improves SMTP and Amazon SES connection settings: safer credential changes and better validation
• Improves the admin UI: a clearer dashboard heatmap, better dark mode contrast, a badge for simulated emails, and formatted counts
```

```markdown [🐞 Bug fixes]
• Fixes Reply-To and sender address issues on several providers, and broken emails on Mailgun and PepiPost
• Fixes empty message IDs in the email log, PHP 8.5 deprecation notices, and other minor issues
```

:::

## FluentSMTP v2.4.1

_Released on September 27, 2026_

::: code-group

```markdown [✨ Newly Added]
• Adds the Amazon SES regions Asia Pacific (Hyderabad, Jakarta, Malaysia), Europe (Zurich), Middle East (UAE), Israel (Tel Aviv) and AWS GovCloud (US-East)
```

```markdown [🐞 Bug fixes]
• Fixes Outlook / Office 365 connections failing to authorize on servers where Microsoft returns an HTML error page instead of a token
• Fixes resending or retrying a logged email dropping every Cc, Bcc and Reply-To address when there are two or more
• Fixes the email log's To column showing serialized text for emails sent to many recipients. On existing sites, delete all logs once to widen the column
• Fixes plain-text emails losing their line breaks, and anything in angle brackets, in the email log viewer
• Fixes SparkPost sending plain-text emails as HTML, which collapses their line breaks
• Fixes emails failing on Postmark, and names being cut short on Mailgun, SMTP2GO and SparkPost, when a recipient's or sender's name contains a comma (for example "Shah, Jewel")
• Fixes a long connection error on the Settings screen hiding that connection's Edit button and address, and the provider logos not showing on phones
```

```markdown [🚀 Improvements]
• Improves translation of the test message sent by the Slack, Discord and Pushover alert channels
```

:::

## FluentSMTP v2.4.0

_Released on September 8, 2026_

::: code-group

```markdown [✨ Newly Added]
• Redesigns the whole admin on the shared Fluent design system, rebuilt on Vue 3, Element Plus and Vite
• Adds a dark theme, shared with FluentCart so choosing it in one plugin chooses it in both
```

```markdown [🐞 Bug fixes]
• Fixes the failed-count link, Prev/Next in the viewer, filtering on a later page and pagination on phones in Email Logs
• Fixes Bcc recipients never receiving an email sent over the Outlook / Office 365 connection
```

```markdown [🚀 Improvements]
• Simplifies the navigation to Dashboard, Settings, Email Logs, Alerts and About, with Settings and Alerts rebuilt as at-a-glance lists
• Improves the dashboard with sent, failed, connections and senders at the top, a Recent Activity panel and an Alerts & Notifications summary
• Improves the email log with one-line rows and a toolbar with all filters together
• Requires WordPress 6.5 or newer (was 5.5)
```

:::

## FluentSMTP v2.3.1

_Released on August 13, 2026_

::: code-group

```markdown [✨ Newly Added]
• Adds optional Directory (tenant) ID for Outlook / Office 365, for single-tenant Entra app registrations that cannot accept personal Microsoft accounts
```

```markdown [🐞 Bug fixes]
• Fixes "Could not instantiate mail function." on the PHP mail() connection when a host or plugin selects its own transport from the phpmailer_init hook
• Fixes mail routed outside FluentSMTP being sent through the site's own SMTP relay when a bulk sending session held a connection open
```

:::

## FluentSMTP v2.3.0

_Released on August 5, 2026_

::: code-group

```markdown [✨ Newly Added]
• Adds Cloudflare Email Sending Provider
• Adds Recipient Picker and Resend History for Email Logs (props @faisalahammad)
• Adds Daily Connection Health Check with dashboard alerts and failure notifications
• Adds WP-CLI commands for test email, connection health, stats and log pruning
• Adds Amazon SES EU Sovereign Cloud region (Germany, Brandenburg)
• Adds send time tracking on every email log
• Adds fluent_mail/manage_capability filter to change the required admin capability
• Adds inline image embedding for SMTP connections via the wp_mail_embed_args filter
• Adds inline setup guides for Cloudflare and toSend
```

```markdown [🐞 Bug fixes]
• Fixes List-Unsubscribe one-click headers being encoded and ignored by mailbox providers on Amazon SES, Gmail and Outlook (props @rogerjudd)
• Fixes ampersands in the site title showing as HTML entities in the From Name, subject and email logs (props @ikamal7)
• Fixes Outlook failures reporting a generic "Unauthorized" instead of the reason Microsoft gave (props @reikjarloekl)
• Fixes From Name losing its last character when written without a space before the angle bracket
• Fixes weekly and monthly reports merging data across different years
• Fixes toSend Reply-To formatting and sender validation messages
• Fixes nested array sanitization issue in email logs
```

```markdown [🚀 Improvements]
• Improves sending speed with connection reuse for Amazon SES, toSend and FluentCRM bulk sending
• Improves Email Log performance with a new database index and batched pruning
• Updates the wp_mail() replacement to match WordPress 7.0 core
• Security: Hardens security across the plugin
• Improves UI and translations
```

:::

## FluentSMTP v2.2.95

_Released on December 28, 2025_

::: code-group

```markdown [✨ Newly Added]
• Adds Multiple Notification Channels for Email Failure Notification
• Adds Pushover Notification Support
• Adds toSend Email Sending Provider
• Adds Option to disable API Keys Encryption
```

```markdown [🐞 Bug fixes]
• Fixes PHP 8.4 Compatibility Issues
```

:::

## FluentSMTP v2.2.92

_Released on August 27, 2025_

::: code-group

```markdown [✨ Newly Added]
• Adds PHP 8.4 support for FluentMail\App\Services\Mailer\Manager
• Adds new Amazon SES region: ap-northeast-3 (Asia Pacific – Osaka)
```

```markdown [🐞 Bug fixes]
• Fixes attachment handling issue with Elastic Email
• Fixes import statement issue for SMTP2GO
• Fixes Logger Resend Email to respect Content-Type for HTML emails
• Fixes redundant navigation error in Logs screen when refreshing
• Fixes Content-Type header to always be logged for accurate email resends
• Fixes general bugs and minor issues
```

```markdown [🚀 Improvements]
• Improves error handling in BaseHandler
• Improves fallback email handling to return true on success
• Improves overall performance
• Improves styling across the dashboard
```

:::

## FluentSMTP v2.2.90

_Released on February 7, 2025_

::: code-group

```markdown [✨ Newly Added]
• Adds SMTP2GO Provider
• Adds name attribute to attachment files
```

```markdown [🐞 Bug fixes]
• Fixes Email Failed Notification issue with Slack
```

```markdown [🚀 Improvements]
• Improves Translations
• Improves styling across the dashboard
• Security: Updates Google SDK Library to the latest version and updates JS DomPurify Library
```

:::

## FluentSMTP v2.2.83

_Released on November 22, 2024_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes unserialize parameter issue
```

:::

## FluentSMTP v2.2.82

_Released on November 22, 2024_

::: code-group

```markdown [🐞 Bug fixes]
• Security: Fixes data un-serialization issue
• Fixes Sparkpost recipient issue
```

:::

## FluentSMTP v2.2.81

_Released on October 20, 2024_

::: code-group

```markdown [✨ Newly Added]
• Adds custom header support for Postmark
```

```markdown [🐞 Bug fixes]
• Security: Fixes nonce verification for Slack request (props to Patchstack)
• Fixes WooCommerce emailing issue when text mode is enabled
• Fixes translation issues
```

:::

## FluentSMTP v2.2.80

_Released on July 2, 2024_

::: code-group

```markdown [✨ Newly Added]
• Adds Plain Text Support: Convert HTML emails to plain text and send as multi-part email
```

```markdown [🚀 Improvements]
• Improves translations
• Improves internal code base
```

:::

## FluentSMTP v2.2.73

_Released on April 25, 2024_

::: code-group

```markdown [✨ Newly Added]
• Adds Day-of-the-time email sending chart
```

```markdown [🚀 Improvements]
• Improves compatibility with PHP 8.X
```

:::

## FluentSMTP v2.2.72

_Released on March 16, 2024_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes Slack notification issue
```

```markdown [🚀 Improvements]
• Improves compatibility with PHP 8.4
```

:::

## FluentSMTP v2.2.71

_Released on January 1, 2024_

::: code-group

```markdown [🐞 Bug fixes]
• Hot Fix: Fixes the issue with input fields
```

:::

## FluentSMTP v2.2.7

_Released on January 1, 2024_

::: code-group

```markdown [✨ Newly Added]
• Adds real-time email failure notification via Telegram, Slack, and Discord
• Adds option to add additional email addresses for Amazon SES
```

```markdown [🚀 Improvements]
• Improves overall UI
```

:::

## FluentSMTP v2.2.6

_Released on October 1, 2023_

::: code-group

```markdown [✨ Newly Added]
• Adds encryption for all SMTP connection keys
```

```markdown [🐞 Bug fixes]
• Fixes UI conflict with other plugins
```

```markdown [🚀 Improvements]
• Improves migration of SendInBlue API to Brevo API
• Improves plugin conflict detection with auto-fix
```

:::

## FluentSMTP v2.2.5

_Released on July 6, 2023_

::: code-group

```markdown [🐞 Bug fixes]
• Security: Email subject is now sanitized and escaped on preview
• Fixes http_build_query issue for the latest PHP version
```

```markdown [🚀 Improvements]
• Shows Server Response by default in logs
• Improves UI and UX for email preview
```

:::

## FluentSMTP v2.2.4

_Released on February 4, 2023_

::: code-group

```markdown [✨ Newly Added]
• Adds FLUENTMAIL_SIMULATE_EMAILS constant to simulate emails programmatically
```

```markdown [🐞 Bug fixes]
• Fixes Outlook API connection issues
• Fixes inline documentation links
```

```markdown [🚀 Improvements]
• Email preview is now sanitized
• Improves overall UX
```

:::

## FluentSMTP v2.2.2

_Released on November 11, 2022_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes vendor conflict for Google/Gmail connection
```

```markdown [🚀 Improvements]
• Improves UI on connection wizard
```

:::

## FluentSMTP v2.2.1

_Released on November 8, 2022_

::: code-group

```markdown [✨ Newly Added]
• Adds contributors to the plugin's about page
```

```markdown [🐞 Bug fixes]
• Fixes encoding issues for Outlook API connection
• Fixes ElasticEmail attachment issues
• Fixes digest email esc_* issues
```

```markdown [🚀 Improvements]
• Refactors Google API integration
• Improves overall UI and UX
```

:::

## FluentSMTP v2.2.0

_Released on August 21, 2022_

::: code-group

```markdown [✨ Newly Added]
• Adds Elastic Mail API
```

```markdown [🚀 Improvements]
• Improves PHP 8.0 and 8.1 compatibility
• Improves overall UI
```

:::

## FluentSMTP v2.1.2

_Released on July 5, 2022_

::: code-group

```markdown [🚀 Improvements]
• Upgrades the Google/Gmail API
• Improves overall UI
```

:::

## FluentSMTP v2.1.1

_Released on March 12, 2022_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes auto-delete of old email logs
```

```markdown [🚀 Improvements]
• Improves the Email Logging screen
• Improves the UI and Settings
```

:::

## FluentSMTP v2.1.0

_Released on October 24, 2021_

::: code-group

```markdown [✨ Newly Added]
• Adds the ability to remove "from email" and "from name" via filter hook
```

```markdown [🐞 Bug fixes]
• Fixes cron issues
• Fixes PHP 8.0 compatibility issue
```

```markdown [🚀 Improvements]
• Improves multiple-connection UX
```

:::

## FluentSMTP v2.0.2

_Released on September 21, 2021_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes scheduled database cleanup
```

```markdown [🚀 Improvements]
• Improves wp_mail loading and email sending
• Improves Pepipost driver
• Improves SendGrid driver
• Improves SendinBlue driver
```

:::

## FluentSMTP v2.0.1

_Released on July 28, 2021_

::: code-group

```markdown [✨ Newly Added]
• Adds Postmark API connection
```

```markdown [🐞 Bug fixes]
• Fixes dashboard stat number
• Fixes sanitization issue
```

:::

## FluentSMTP v2.0.0

_Released on July 27, 2021_

::: code-group

```markdown [✨ Newly Added]
• Adds Outlook / Office 365 API connection
• Adds Fallback Connection feature
• Adds one-click migration from WP Mail SMTP plugin
• Adds one-click migration from WP Easy SMTP plugin
• Adds the ability to disable force From Email for supported connections
• Adds nonce and sanitization for connection inputs
```

```markdown [🚀 Improvements]
• Improves Amazon SES connection
• Improves overall UI
```

:::

## FluentSMTP v1.2.0

_Released on May 26, 2021_

::: code-group

```markdown [✨ Newly Added]
• Adds Gmail and Google Workspace API connection
• Adds built-in docs
• Adds bulk send emails from logs
• Adds Email Simulator
```

```markdown [🐞 Bug fixes]
• Fixes PHP 8 compatibility issue
• Fixes Amazon API issue
```

```markdown [🚀 Improvements]
• Improves overall UI
```

:::

## FluentSMTP v1.1.1

_Released on April 26, 2021_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes database warning issue
```

:::

## FluentSMTP v1.1.0

_Released on April 25, 2021_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes error handling issues
```

```markdown [🚀 Improvements]
• Optimizes database queries
• Optimizes Amazon SES connection
• Improves overall UI
• Improves VueJS loading
```

:::

## FluentSMTP v1.0.1

_Released on January 24, 2021_

::: code-group

```markdown [🐞 Bug fixes]
• Fixes UTF-8 issues
• Fixes SendinBlue wp-config constant issue
• Fixes fallback "from name" issue
• Fixes search for email logs
```

:::

## FluentSMTP v1.0.0

_Released on January 18, 2021_

🎉 Initial Release

```markdown
• Hello World! The first release of FluentSMTP is here.
• 349 git commits so far.
• Three months in the making.
• Let's make email sending easier!
```
