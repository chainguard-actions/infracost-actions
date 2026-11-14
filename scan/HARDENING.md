<!-- markdownlint-disable -->

# Hardening Report: infracost--actions--scan/scanner/v0.2.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions--scan/scanner/v0.2.10** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Determine version' writes VERSION, which comes from inputs.version, to $GITHUB_OUTPUT twice (as 'version' and 'tag'). It does this through write_output, which uses a heredoc delimiter built from $RANDOM: delimiter="ghadelimiter_${RANDOM}_${RANDOM}_${RANDOM}_${RANDOM}". $RANDOM is not a cryptographically secure source, so the delimiter can be guessed. The value is also not passed through printf '%s' | tr -d '\n\r' first. A crafted version input could therefore end the block early and inject extra outputs. Fix: build the delimiter from /dev/urandom, openssl rand or uuidgen, or strip newlines from the value.

Locations:

- `action.yml:39`
- `action.yml:55`
- `action.yml:56`

### github-env-injection (severity: high)

Step 'Derive context' writes REPO_URL, which comes from inputs.repo-url, to $GITHUB_OUTPUT through write_output. The heredoc delimiter is built from $RANDOM (delimiter="ghadelimiter_${RANDOM}_..."), which is predictable, and the value is not sanitized with tr -d '\n\r'. The 'repo-url' output can be broken out of to inject other outputs.

Locations:

- `action.yml:96`
- `action.yml:110`

### github-env-injection (severity: high)

Step 'Download scanner' writes an environment variable inherited from the calling process to $GITHUB_PATH without the printf '%s' | tr -d '\n\r' sanitization: echo "${RUNNER_TEMP}" >> $GITHUB_PATH. Under this check's rules, a composite action treats an env var it did not set itself as workflow-controlled. Strip newlines before the write and quote "$GITHUB_PATH".

Locations:

- `action.yml:83`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scan/action.yml b/scan/action.yml
index c69bdbc..4f9b702 100644
--- a/scan/action.yml
+++ b/scan/action.yml
@@ -1,6 +1,5 @@
 name: "Infracost Scan"
 description: "Scan infrastructure code and upload baseline cost data to the Infracost dashboard."
-
 inputs:
   api-key:
     description: "Infracost API key for authentication."
@@ -22,10 +21,26 @@ inputs:
     description: "GitHub API token used to download the scanner binary."
     required: false
     default: ${{ github.token }}
-
 runs:
   using: composite
   steps:
     - name: Determine version
       id: version
       shell: bash
@@ -56,7 +71,6 @@ runs:
         fi
         write_output "version" "$VERSION"
         write_output "tag" "scanner/v${VERSION}"
-
     - name: Download scanner
       shell: bash
       env:
@@ -83,7 +97,6 @@ runs:
         tar -xzf "${RUNNER_TEMP}/${ARCHIVE}" -C "$RUNNER_TEMP"
         chmod +x "$DEST"
         echo "${RUNNER_TEMP}" >> $GITHUB_PATH
-
     - name: Derive context
       id: context
       shell: bash
@@ -110,7 +123,6 @@ runs:
         fi
 
         write_output "repo-url" "$REPO_URL"
-
     - name: Run scanner
       shell: bash
       env:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

Both write_output helpers in action.yml ('Determine version' and 'Derive context') now build the heredoc delimiter from /dev/urandom (od -An -N16 -tx1) instead of $RANDOM. They also strip \n and \r from the value before writing it; the values are single-line (version, tag, repo-url), so this changes nothing in normal use. In 'Download scanner', RUNNER_TEMP is now sanitized with tr -d '\n\r' before it is written to $GITHUB_PATH, and "$GITHUB_PATH" is quoted. The prior-fix diff only removed blank lines and had no security content, so nothing needed to be re-applied for it.

