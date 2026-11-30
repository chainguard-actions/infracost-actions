<!-- markdownlint-disable -->

# Hardening Report: infracost--actions--diff/v5.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions--diff/v5.0.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve image tag' writes REF, which is built from the workflow-controlled `inputs.version` (passed in as env VERSION), to $GITHUB_OUTPUT. The write uses a heredoc, but the delimiter is `ghadelimiter_${RANDOM}_${RANDOM}_${RANDOM}_${RANDOM}`. Under this check, $RANDOM is not a secure random source, so the delimiter does not count as random. The value also does not go through the required `printf '%s' ... | tr -d '\n\r'` step. The case/regex validation of VERSION does limit what REF can contain in practice. Still, the write pattern fails the check as written. Fix: build the delimiter from /dev/urandom (e.g. `delimiter="ghadelimiter_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"`), or strip newlines from the value with printf '%s' | tr -d '\n\r' right before the write.

Locations:

- `action.yml:56`
- `action.yml:62`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml's 'Resolve image tag' step, I changed write_output to build the heredoc delimiter from /dev/urandom (od -An -N16 -tx1) instead of $RANDOM. Before writing to $GITHUB_OUTPUT, it now also removes newlines from the value with printf '%s' | tr -d '\n\r'. This is safe because the value is always a single-line image ref, so the output does not change. The step keeps 'set -euo pipefail', so if od fails the step still stops.

