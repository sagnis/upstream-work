# Upstream work

Public ledger of changes proposed to upstream WordPress projects.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the idea and validation workflow.

## Proposed

| Change | Repository | Upstream issue / PR | Status note |
| --- | --- | --- | --- |
| Translations API: expose installer chooser label and page title | [`wordpress.org`](https://github.com/WordPress/wordpress.org) | [Meta Trac #8557](https://meta.trac.wordpress.org/ticket/8557) · [PR #1569](https://github.com/WordPress/wordpress.org/pull/1569) | [Issue #7](https://github.com/sagnis/upstream-work/issues/7) · API change awaiting upstream review. |
| Localize installer chooser label and page title | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67255](https://core.trac.wordpress.org/ticket/67255) · [PR #17192](https://github.com/WordPress/wordpress-develop/pull/17192) | [Issue #5](https://github.com/sagnis/upstream-work/issues/5) · Corresponding Core patch; awaiting upstream review. |
| Pass the inferred type to the `the_generator` filter | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67266](https://core.trac.wordpress.org/ticket/67266) · [PR #17224](https://github.com/WordPress/wordpress-develop/pull/17224) | [Issue #1](https://github.com/sagnis/upstream-work/issues/1) · Regression tests added; external test report confirms the fix; awaiting upstream review. |
| Guard missing plugin update response keys | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67267](https://core.trac.wordpress.org/ticket/67267) · [PR #17225](https://github.com/WordPress/wordpress-develop/pull/17225) | [Issue #3](https://github.com/sagnis/upstream-work/issues/3) · Regression test added; external test report confirms the fix; awaiting upstream review. |
| Filter site table prefixes for legacy multisite layouts | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #51779](https://core.trac.wordpress.org/ticket/51779) · [PR #17226](https://github.com/WordPress/wordpress-develop/pull/17226) | [Issue #6](https://github.com/sagnis/upstream-work/issues/6) · Filter and legacy-prefix regression test added; awaiting upstream review. |
| Accept loopback ports in `enableMultisite` | [`wordpress-playground`](https://github.com/WordPress/wordpress-playground) | [Issue #5036](https://github.com/WordPress/wordpress-playground/issues/5036) · [PR #5037](https://github.com/WordPress/wordpress-playground/pull/5037) | [Issue #20](https://github.com/sagnis/upstream-work/issues/20) · Loopback-port support with portless Multisite network-domain regression coverage; awaiting upstream review. |
| Resolve main-site posts table in multisite post-type discovery | [`wp-migrate-db`](https://github.com/deliciousbrains/wp-migrate-db) | [Issue #177](https://github.com/deliciousbrains/wp-migrate-db/issues/177) · [PR #178](https://github.com/deliciousbrains/wp-migrate-db/pull/178) | [Issue #10](https://github.com/sagnis/upstream-work/issues/10) · Uses `get_blog_prefix( 1 )` instead of hardcoded `base_prefix` posts query; CI-verified zero SQL errors on patched 2.7.12; awaiting upstream review. |
| Set WordPress-compatible session SQL modes on new database handles | [`HyperDB`](https://github.com/Automattic/HyperDB) | [PR #196](https://github.com/Automattic/HyperDB/pull/196) | [Issue #21](https://github.com/sagnis/upstream-work/issues/21) · Uses `ex_mysql_*` wrappers and the `incompatible_sql_modes` filter on dataset and fallback handles; PHPCS/Psalm and MySQL 8.4 / MariaDB 11.4 matrix verified; relates to upstream #104, #120, #105; awaiting upstream review. |
| Execute `DROP TABLE` queries instead of rewriting them to `SELECT 1=1` | [`wp-sqlite-db`](https://github.com/aaemnnosttv/wp-sqlite-db) | [Issue #72](https://github.com/aaemnnosttv/wp-sqlite-db/issues/72) · [PR #73](https://github.com/aaemnnosttv/wp-sqlite-db/pull/73) | [Issue #17](https://github.com/sagnis/upstream-work/issues/17) · Passes `DROP TABLE` through to SQLite instead of `return_true()` so `wpmu_delete_blog()` drops site tables; upstream PHPUnit matrix (PHP 5.6–8.5) and stock Multisite E2E verified; awaiting upstream review. |
| Make PostgreSQL schema installation idempotent with `IF NOT EXISTS` | [`wordpress-databases-support`](https://github.com/adamziel/wordpress-databases-support) | [Issue #16](https://github.com/adamziel/wordpress-databases-support/issues/16) · [PR #17](https://github.com/adamziel/wordpress-databases-support/pull/17) | [Issue #16](https://github.com/sagnis/upstream-work/issues/16) · Adds `IF NOT EXISTS` to tables and secondary indexes so `install_network()` no longer dies on existing global tables; full upstream PostgreSQL suite, red-proof, and stock Multisite schema E2E verified; awaiting upstream review. |
| Resolve legacy `wsal_options` table on main site during migration | [`wp-security-audit-log`](https://github.com/Melapress/wp-security-audit-log) | [Issue #734](https://github.com/Melapress/wp-security-audit-log/issues/734) · [PR #735](https://github.com/Melapress/wp-security-audit-log/pull/735) | [Issue #15](https://github.com/sagnis/upstream-work/issues/15) · Uses `$wpdb->get_blog_prefix( get_main_site_id() )` instead of context `$wpdb->prefix` so subsite-triggered upgrades migrate main-site legacy options; stock Multisite E2E verified on MySQL 8.4 and MariaDB 11.4; awaiting upstream review. |
| Add missing `Notification_Helper::normalize_query()` and guard legacy option deletion | [`wp-security-audit-log`](https://github.com/Melapress/wp-security-audit-log) | [Issue #736](https://github.com/Melapress/wp-security-audit-log/issues/736) · [PR #737](https://github.com/Melapress/wp-security-audit-log/pull/737) | [Issue #26](https://github.com/sagnis/upstream-work/issues/26) · Fixes undefined-method `Error` fatal in legacy notification migration and custom notification save, and prevents unsaved legacy option deletion; stock single-site WordPress verified on MySQL 8.4 and MariaDB 11.4; awaiting upstream review. |
| Preserve destination `new_prefix` when renaming restored tables in WPvivid | [`wpvivid-backuprestore`](https://wordpress.org/plugins/wpvivid-backuprestore/) | [WP.org support forum topic (pending moderation)](https://wordpress.org/support/plugin/wpvivid-backuprestore/) | [Issue #24](https://github.com/sagnis/upstream-work/issues/24) · Uses `$sub_task['db_info']['new_prefix']` instead of context `$wpdb->prefix` in `rename_db()` so subsite restores do not overwrite current-context tables; patch verified on stock WP 7.2 (and 6.9.12) with native MySQL 8.4 / MariaDB 11.4; submitted with inline patch, topic held in moderation (public topic URL to be linked once approved). |
| Resolve destination options prefixes in UpdraftPlus restore search-replace | [`updraftplus`](https://wordpress.org/plugins/updraftplus/) | [WP.org support forum topic (pending moderation)](https://wordpress.org/support/plugin/updraftplus/) | [Issue #11](https://github.com/sagnis/upstream-work/issues/11) · Uses `$wpdb->get_blog_prefix()` for destination options lookups and integer blog-ID array keys in `migrator-lite.php`, plus per-blog cross-layout restore prefix mapping proposal; patch verified on 1.26.17; submitted with inline patch, topic held in moderation (public topic URL to be linked once approved). |
| Point FluxDB repository metadata URLs to maintained `AmphiBee/fluxdb` | [`fluxdb`](https://github.com/AmphiBee/fluxdb) | [PR #1](https://github.com/AmphiBee/fluxdb/pull/1) | [Issue #18](https://github.com/sagnis/upstream-work/issues/18) (closed after umbrella drop-in evaluation completed) · Replaces 404 `stuttter/fluxdb` links in plugin/drop-in headers, `readme.txt`, and `composer.json` metadata; metadata-only change, awaiting upstream review. |

## Accepted

| Change | Repository | Upstream PR | Status note |
| --- | --- | --- | --- |
| Preserve requests across scoped redirects | [`wordpress-playground`](https://github.com/WordPress/wordpress-playground) | [PR #5026](https://github.com/WordPress/wordpress-playground/pull/5026) | Merged 28 December 2026. |

## Rejected / stalled

| Change | Repository | Source | Status note |
| --- | --- | --- | --- |
| Clear site-level plugin activation when network-activating | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Issue #4](https://github.com/sagnis/upstream-work/issues/4) · [Core Trac #14170](https://core.trac.wordpress.org/ticket/14170) | Rejected: Core intentionally preserves site-level activation after network deactivation; current tests under [#65819](https://core.trac.wordpress.org/ticket/65819) codify the opposite behavior. |

## Status rules

- **Proposed** — an upstream patch or PR is open, or a patch-bearing report has been submitted to an upstream forum (e.g., WordPress.org support forums).
- **Accepted** — the change has been merged upstream.
- **Rejected** — the change was explicitly declined, closed as unwanted, or withdrawn.
- **Stalled** — there has been no upstream action for 30 days, and there is no productive action remaining on our side.

A stalled entry returns to **Proposed** if upstream activity resumes or a useful next step becomes available.

_Last reviewed: 30 December 2026._
