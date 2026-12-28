# Upstream work

Public ledger of changes proposed to upstream WordPress projects.

The ledger can include work across multiple repositories. The linked upstream ticket or pull request is the source of truth for the technical discussion.

## Proposed

A patch or pull request has been submitted, but it has not been merged upstream.

| Change | Repository | Upstream issue / PR | Status note |
| --- | --- | --- | --- |
| Avoid caching failed site and network lookups as missing | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Trac #57483](https://core.trac.wordpress.org/ticket/57483) · [PR #4574](https://github.com/WordPress/wordpress-develop/pull/4574) | Regression tests added; awaiting upstream review. |
| `wp_update_term_count()` site context | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Trac #58490](https://core.trac.wordpress.org/ticket/58490) · [PR #4583](https://github.com/WordPress/wordpress-develop/pull/4583) | Multisite regression tests added; awaiting upstream review. |
| Translations API: expose installer chooser label and page title | [`wordpress.org`](https://github.com/WordPress/wordpress.org) | [Meta Trac #8557](https://meta.trac.wordpress.org/ticket/8557) · [PR #1569](https://github.com/WordPress/wordpress.org/pull/1569) | API change awaiting upstream review. |
| Localize installer chooser label and page title | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [PR #17192](https://github.com/WordPress/wordpress-develop/pull/17192) | Corresponding Core patch; awaiting upstream review. |

## Accepted

The change has been merged upstream.

| Change | Repository | Upstream PR | Status note |
| --- | --- | --- | --- |
| Preserve requests across scoped redirects | [`wordpress-playground`](https://github.com/WordPress/wordpress-playground) | [PR #5026](https://github.com/WordPress/wordpress-playground/pull/5026) | Merged 28 December 2026. |

## Rejected / stalled

Rejected means explicitly declined, closed as unwanted, or withdrawn.

Stalled means there has been no upstream action for 30 days, and there is no productive action remaining on our side.

_No entries yet._

## Status rules

- **Proposed** — a patch or PR has been submitted.
- **Accepted** — the change has been merged upstream.
- **Rejected** — the change was explicitly declined, closed as unwanted, or withdrawn.
- **Stalled** — there has been no upstream action for 30 days, and there is no productive action remaining on our side.

A stalled entry returns to **Proposed** if upstream activity resumes or a useful next step becomes available.

_Last reviewed: 28 December 2026._
