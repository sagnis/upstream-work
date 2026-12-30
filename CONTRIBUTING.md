# Upstream work process

The GitHub Issues record ideas and investigations. The README ledger lists only ideas with an upstream patch or pull request.

## Before pursuing a Core idea

1. Search WordPress Core Trac for recent and related tickets.
2. Check existing Core patches and pull requests.
3. Record the duplicate check on the source issue.
4. Do not file a duplicate; use the existing ticket when appropriate.

## Before opening a pull request

Implement the smallest upstream-generic change and add focused regression tests. Run the relevant checks locally:

```sh
composer lint -- <changed-files>
npm run typecheck:php -- <changed-files>
```

For Core changes, run the full PHPStan suite when practical:

```sh
npm run typecheck:php
```

If local dependencies or infrastructure prevent a check, state that in the pull request. Syntax checks alone are not sufficient validation.

## Lead with a generic use case

Always try to frame and justify an upstream issue, patch, or pull request around a **generic, non-Sagnis-specific use case** whenever a real one exists — stock WordPress, default prefixes, default configuration, and ordinary users of the upstream project.

- Verify the generic case empirically before claiming it (minimal reproduction on the unmodified upstream release or `trunk` commit, with run links or logs).
- Lead titles, problem statements, and impact arguments with that generic case. Mention Sagnis only as supplementary context or test coverage (for example, linking internal tracking), not as the reason upstream should care.
- Keep the change itself upstream-generic and free of Sagnis-specific conditions or hooks.
- If a defect only manifests under Sagnis-specific layouts and no genuine generic case exists, say so plainly rather than inventing or overstating one, and describe the exact layout conditions needed to reproduce.

## Status workflow

- Keep investigation-only ideas in Issues; do not add them to the ledger.
- Add an idea to **Proposed** after submitting an upstream patch, pull request, or patch-bearing forum report (including WordPress.org support forum topics with an inline patch).
- Move it to **Accepted** after upstream merges it.
- Move it to **Rejected** when upstream explicitly declines, closes, or the proposal is withdrawn.
- Move it to **Stalled** after 30 days without upstream action when no productive follow-up remains.
- Return a stalled entry to **Proposed** when upstream activity resumes or a useful next step becomes available.
