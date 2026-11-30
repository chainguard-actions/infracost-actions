<!-- markdownlint-disable -->

# Hardening Report: infracost--actions--scan/v5.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions--scan/v5.0.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve image tag' writes REF to $GITHUB_OUTPUT inside a heredoc block. REF comes from inputs.version through the VERSION env var. The heredoc delimiter is built from $RANDOM (`delimiter="ghadelimiter_${RANDOM}_${RANDOM}_${RANDOM}_${RANDOM}"`). $RANDOM is predictable, so it does not count as a random delimiter under this check, and the value is not passed through `printf '%s' ... | tr -d '\n\r'` before the write. The anchored regex/case checks on VERSION do limit what REF can contain, which lowers the real-world risk, but the step still fails the check as written. Fix: make the delimiter from /dev/urandom (e.g. `od -An -N16 -tx1 /dev/urandom | tr -d ' \n'`), or remove newlines from the value and write `ref=$safe` on a single line.

Locations:

- `action.yml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Resolve image tag' step built its GITHUB_OUTPUT heredoc delimiter from $RANDOM. It now uses 16 bytes from /dev/urandom (od -An -N16 -tx1 /dev/urandom | tr -d ' \n'). The heredoc form and the value are unchanged, and the existing checks on VERSION still limit what REF can contain.

