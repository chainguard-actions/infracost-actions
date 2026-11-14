<!-- markdownlint-disable -->

# Hardening Report: infracost--actions--diff/scanner/v0.2.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions--diff/scanner/v0.2.10** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Determine version' writes VERSION (taken from inputs.version, or from gh release output) and the tag built from it to $GITHUB_OUTPUT using a heredoc. The delimiter is built with $RANDOM (delimiter="ghadelimiter_${RANDOM}_${RANDOM}_${RANDOM}_${RANDOM}"), which is predictable and does not count as a secure random source. Newlines are not stripped either (no printf '%s' | tr -d '\n\r'). A value containing a line equal to the delimiter could add extra outputs. Fix: build the delimiter from /dev/urandom, openssl rand or uuidgen, or strip newlines from the value.

Locations:

- `action.yml:55`
- `action.yml:61`
- `action.yml:72`

### github-env-injection (severity: high)

Step 'Download scanner' runs `echo "${RUNNER_TEMP}" >> $GITHUB_PATH`. RUNNER_TEMP is a process env var the composite action inherits; this script does not set it. It is written to $GITHUB_PATH without the newline strip (printf '%s' "$RUNNER_TEMP" | tr -d '\n\r'), which $GITHUB_PATH always needs because it has no heredoc form.

Locations:

- `action.yml:100`

### github-env-injection (severity: high)

Step 'Derive context' writes untrusted values to $GITHUB_OUTPUT with the write_output heredoc helper. These include inputs.github-owner, github-repo, pr-number, repo-url and pr-status, plus github.event.pull_request.title, user.login and labels. The delimiter is built from $RANDOM (ghadelimiter_${RANDOM}_...), which is predictable and does not count as a secure random source. Newlines are not stripped. An attacker-controlled PR title containing the delimiter line could add arbitrary step outputs, such as mode or pr-status. Fix: use a delimiter from /dev/urandom, openssl rand or uuidgen, or strip newlines.

Locations:

- `action.yml:127`
- `action.yml:133`
- `action.yml:203`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/diff/action.yml b/diff/action.yml
index a18a065..d035209 100644
--- a/diff/action.yml
+++ b/diff/action.yml
@@ -1,6 +1,5 @@
 name: "Infracost Scan"
 description: "Scan infrastructure code for cost changes, post a PR comment, and manage PR status in the Infracost dashboard."
-
 inputs:
   api-key:
     description: "Infracost API key for authentication."
@@ -37,10 +36,26 @@ inputs:
   repo-url:
     description: "Repository URL for source links in comments."
     required: false
-
 runs:
   using: composite
   steps:
     - name: Determine version
       id: version
       shell: bash
@@ -71,7 +86,6 @@ runs:
         fi
         write_output "version" "$VERSION"
         write_output "tag" "scanner/v${VERSION}"
-
     - name: Download scanner
       shell: bash
       env:
@@ -98,7 +112,6 @@ runs:
         tar -xzf "${RUNNER_TEMP}/${ARCHIVE}" -C "$RUNNER_TEMP"
         chmod +x "$DEST"
         echo "${RUNNER_TEMP}" >> $GITHUB_PATH
-
     - name: Derive context
       id: context
       shell: bash
@@ -202,7 +215,6 @@ runs:
         write_output "pipeline-run-id" "$PIPELINE_RUN_ID"
         write_output "mode" "$MODE"
         write_output "pr-status" "$PR_STATUS"
-
     - name: Run scanner
       if: steps.context.outputs.mode == 'scan'
       shell: bash
@@ -246,7 +258,6 @@ runs:
         fi
 
         infracost-scanner "${ARGS[@]}"
-
     - name: Update PR status
       if: steps.context.outputs.pr-status != ''
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed the three output-injection findings in action.yml. I didn't run the action afterwards, so these changes are untested.

- **Output delimiters:** the `write_output` helpers in 'Determine version' and 'Derive context' built their delimiter from `$RANDOM`, which can be guessed. They now use `ghadelimiter_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')`. I kept the heredoc output format and didn't strip newlines, so multi-line values such as the PR title come through as they did upstream. A random delimiter is enough to stop someone adding extra outputs (for example `mode` or `pr-status`).
- **`GITHUB_PATH` write:** 'Download scanner' now removes newlines from `RUNNER_TEMP` with `tr -d '\n\r'` and quotes `"$GITHUB_PATH"` when writing it. That file has no heredoc form, so stripping is the only option.
- **prior-fix:** I couldn't re-apply anything from the previous harden. The patch provided only shows blank lines being removed, and the 16 lines it added under `runs:` aren't in the diff. If that missing part held a security change, it isn't in this version.

