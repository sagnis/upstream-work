# Upstream work

Public ledger of changes proposed to upstream WordPress projects.

The ledger can include work across multiple repositories. The linked upstream ticket or pull request is the source of truth for the technical discussion.

Contribution ideas and upstream investigations live in the [Issues](https://github.com/sagnis/upstream-work/issues) for this repository. The ledger below intentionally contains only work with a submitted upstream patch or pull request.

## Pre-PR validation

Before pursuing any WordPress Core idea, search Core Trac for recent and related tickets and record whether an existing ticket or patch already covers it. Do not file a duplicate.

Before opening a WordPress Core pull request, run the relevant PHPCS and PHPStan checks locally and resolve all reported errors:

```sh
composer lint -- <changed-files>
npm run typecheck:php -- <changed-files>
```

If the checkout cannot run these commands locally, note that explicitly in the pull request and do not treat syntax checks alone as validation.

## Proposed

A patch or pull request has been submitted, but it has not been merged upstream.

| Change | Repository | Upstream issue / PR | Status note |
| --- | --- | --- | --- |
| Translations API: expose installer chooser label and page title | [`wordpress.org`](https://github.com/WordPress/wordpress.org) | [Meta Trac #8557](https://meta.trac.wordpress.org/ticket/8557) · [PR #1569](https://github.com/WordPress/wordpress.org/pull/1569) | [Issue #7](https://github.com/sagnis/upstream-work/issues/7) · API change awaiting upstream review. |
| Localize installer chooser label and page title | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67255](https://core.trac.wordpress.org/ticket/67255) · [PR #17192](https://github.com/WordPress/wordpress-develop/pull/17192) | [Issue #5](https://github.com/sagnis/upstream-work/issues/5) · Corresponding Core patch; awaiting upstream review. |
| Pass the inferred type to the `the_generator` filter | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67266](https://core.trac.wordpress.org/ticket/67266) · [PR #17224](https://github.com/WordPress/wordpress-develop/pull/17224) | [Issue #1](https://github.com/sagnis/upstream-work/issues/1) · Regression tests added; awaiting upstream review. |
| Guard missing plugin update response keys | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #67267](https://core.trac.wordpress.org/ticket/67267) · [PR #17225](https://github.com/WordPress/wordpress-develop/pull/17225) | [Issue #3](https://github.com/sagnis/upstream-work/issues/3) · Regression test added; awaiting upstream review. |
| Filter site table prefixes for legacy multisite layouts | [`wordpress-develop`](https://github.com/WordPress/wordpress-develop) | [Core Trac #51779](https://core.trac.wordpress.org/ticket/51779) · [PR #17226](https://github.com/WordPress/wordpress-develop/pull/17226) | [Issue #6](https://github.com/sagnis/upstream-work/issues/6) · Filter and legacy-prefix regression test added; awaiting upstream review. |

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
