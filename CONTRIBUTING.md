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

## Status workflow

- Keep investigation-only ideas in Issues; do not add them to the ledger.
- Add an idea to **Proposed** after submitting an upstream patch or pull request.
- Move it to **Accepted** after upstream merges it.
- Move it to **Rejected** when upstream explicitly declines, closes, or the proposal is withdrawn.
- Move it to **Stalled** after 30 days without upstream action when no productive follow-up remains.
- Return a stalled entry to **Proposed** when upstream activity resumes or a useful next step becomes available.
