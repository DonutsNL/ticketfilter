# Changelog

## 2.0.4
- Completed GLPI Content Security Policy (CSP) nonce compliance and GLPI 11, 12, and 13 compatibility: added `nonce="{{ csp_nonce() }}"` to all 4 Twig `<script>` blocks (`configForm.html.twig`, `simulator_tab.html.twig`, `audit_tab.html.twig`, `pattern_modal.html.twig`), registered `ticketfilter_ensure_twig_csp_nonce()` in `src/compat.php` so GLPI `< 11.0.15` / `< 12.0.4` resolve `csp_nonce()` cleanly after `Html::header()` while GLPI `11.0.15+`, `12.0.4+`, and `13.0+` use core's native `csp_nonce()`, enabled Bootstrap popover HTML sanitization (`sanitize: true`), extended `PLUGIN_TICKETFILTER_MAX_GLPI` to `13.9.99`, and added Twig AST/nonce and GLPI 13 runtime checks to `BackwardCompatibilityAndCspTest`.

## 2.0.3
- Fixed fatal `TypeError` in `FilterPattern::canView()` and related right-check methods under GLPI 11 with `strict_types=1`: cast `Session::haveRight()` bitwise integer return values explicitly to `bool` and aligned `canUpdate()`, `canDelete()`, and `canPurge()` with `'config'` `UPDATE` permissions.
- Made plugin fully compatible with GLPI Content Security Policy (CSP): declared `'csp_compliant' => true` in `plugin_version_ticketfilter()`, migrated all inline `onclick` handlers and `javascript:void(0)` links in configuration, modal, and simulator Twig templates to `data-*` attributes with delegated event listeners, and eliminated `.innerHTML` DOM assignments in favor of safe DOM construction.
- Fixed single-email simulator result container visibility on successful dry-runs (`simulator_tab.html.twig`).
- Added automated `BackwardCompatibilityAndCspTest` suite verifying isolated GLPI 11 & GLPI 12 runtime compatibility and zero CSP violations on every release build.

## 2.0.2
- Fixed signed integer warning on `entities_id` foreign key (`migration:unsigned_keys`): aligned `entities_id` in `FilterPattern` migration and schema self-healing to unsigned integer adhering to GLPI database primary and foreign key conventions.

## 2.0.1
- Fixed fatal compile error under GLPI 12 / PHP 8.1+ (`Type of FilterPattern::$rightname must be string`): introduced version-selected compatibility intermediate `FilterPatternCompat` (`src/Compat/FilterPatternCompat.php`) with typed `public static string $rightname = 'config'` on GLPI 12 and untyped `$rightname` on GLPI 11.
- Updated test shims (`tests/Shims.php`) to declare typed `CommonDropdown::$rightname` under GLPI 12.

## 2.0.0
- Restructured codebase into modern modular service architecture aligned with modern GLPI standards (`Engine`, `Controller`, `Audit`, `Cron`, `Model`).
- Redesigned pattern configuration modal into 3 focused tabs (*Pattern rules*, *Permissions*, *Notifications & notes*) following native Tabler/Bootstrap design.
- Added comprehensive audit trail database schema, logging service, and GLPI CronTask for automated retention cleanup.
- Added interactive regex pattern simulator and historical ticket test-runner for safe dry-runs.
- Added customizable intervention notes for ticket reopening and auto-solving with dynamic non-repudiation audit placeholders.
- Added configurable sender verification policies (*Requesters match*, *An actor matches*, *Sender domain matches*, *Always*) and unmatched fallback actions (*New ticket*, *Private followup*, *Reject*).
- Added multi-entity isolation checks preventing tickets in restricted entities from being matched across tenant boundaries.
- Added collision guard preventing mass-merging when generic patterns match multiple tickets in the pool.
- Added maximum age restriction for reopening closed tickets to prevent zombie ticket resurrection.
- Added strict mailgate fail-safe exception isolation ensuring errors in pattern processing never stop mail collection.
- Updated GLPI navigation menu entry to *Ticket filter* with direct routing to the plugin configuration dashboard.
- Fixed preg_match false-negative warning storm caused by treating non-matching regex result (0) as an error.
- Fixed premature process termination caused by leftover die() statement in ticket solving routine.
- Fixed unbuffered echo and print statements interfering with CLI cron and JSON responses.
- Fixed HTTP 403 Forbidden on AJAX operations in GLPI 11 by dynamically propagating CSRF tokens and headers across modal and simulator requests.
- Fixed UI locking and button unresponsiveness after errors by adding automatic tab validation focus, resilient button state recovery, and modal backdrop cleanup.
- Fixed mailgate multi-email batch interruption by eliminating mid-batch IMAP mutations and implementing reliable post-batch mailbox moving with explicit IMAP session expunge/logout at shutdown for Office 365 Exchange Online.
- Prioritized original tickets (lowest ID first) during candidate ticket resolution to prevent collision DoS from unauthorized senders.
- Isolated technical merge audit trail into independent private followups (`ITILFollowup` with `is_private=1`, `users_id=0`, `_disablenotif=true`), preventing internal filter metadata from leaking into customer-facing notifications.
- Resolved anonymous and alternative email requester identification in mailgate collections.
- Suppressed bogus `glpi_notimportedemails` error records and synchronized mailgate redirect session counters on successfully merged tickets.
- Added execution source targeting per pattern to selectively process Mailgate, Web API, or Web UI submissions.
- Added automated monitoring ticket resolution with direct status transitions to Solved or Closed via standard GLPI ticket lifecycle.
- Added standard GNU gettext internationalization (`locales/`) with pre-compiled catalogs for Dutch (`nl_NL`) and British English (`en_GB`).
- Security: Prevented sender identity spoofing in interactive sessions by deriving user identity strictly from authenticated session state and enforcing target ticket followup permissions.
- Security: Eliminated DOM-based XSS vulnerabilities in regex simulator by transitioning dynamic tables and alerts to standard DOM creation and `textContent`.
- Security: Enforced strict `config` permission boundaries across `FilterPattern` lifecycle operations.
- Security: Hardened mailgate interception by requiring verified active `MailCollector` on call stack and eliminating runtime mutations of mail collector properties.
- Security: Enforced strict entity boundary isolation and escaped LIKE wildcards during ticket pool lookups.
- Full compatibility with GLPI 11 and GLPI 12 with PHP 8.0+.

## 1.4.0
- Updated GLPI version constraints for GLPI 11 compatibility.
- Initial support for PHP 8.0+.

## 1.3.0
- Added MatchSpecificSource option to verify ticket requesters.
- Added SolvedMatchString and SolvedMatchStringLength configuration options.
- Added SuppressNotification option on followups.
- Added ReopenClosedTickets option.

## 1.2.0
- Added TicketHandler helper class for searching and manipulating tickets.
- Added support for adding followups to existing tickets.

## 1.1.0
- Initial implementation of regex pattern matching in preItemAdd hook.
- Added FilterPattern dropdown configuration model.

## 1.0.0
- Initial release of ticketfilter plugin for GLPI.
