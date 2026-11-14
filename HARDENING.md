<!-- markdownlint-disable -->

# Hardening Report: infracost--actions/scanner/v0.2.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions/scanner/v0.2.10** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references actions by tag instead of a full 40-character commit SHA: 'uses: actions/checkout@v4' (Checkout base branch step), 'uses: infracost/actions/setup@v3' (Setup Infracost step), and 'uses: actions/checkout@v4' (PR branch checkout step). Pin each to a commit SHA, with the tag in a trailing comment.

Locations:

- `action.yml:26`
- `action.yml:33`
- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f0f5977..33c8f9d 100644
--- a/action.yml
+++ b/action.yml
@@ -1,7 +1,6 @@
 # This is a placeholder action, see https://github.com/infracost/actions/ for the Infracost actions and examples of how to use them.
 name: Infracost Actions
 description: See cloud cost estimates and FinOps best practices for Terraform in pull requests.
-
 author: infracost
 branding:
   icon: trending-up
@@ -20,19 +19,34 @@ inputs:
 runs:
   using: "composite"
   steps:
     # Checkout the branch you want Infracost to compare costs against, most commonly the target branch.
     - name: Checkout base branch
       uses: actions/checkout@v4
       with:
         ref: '${{ github.event.pull_request.base.ref }}'
-
     # Install the Infracost CLI, see https://github.com/infracost/actions/tree/master/setup
     # for other inputs such as version, and pricing-api-endpoint (for self-hosted users).
     - name: Setup Infracost
       uses: infracost/actions/setup@v3
       with:
         api-key: ${{ inputs.api_key }}
-
     # Generate an Infracost output JSON from the comparison branch, so that Infracost can compare the cost difference.
     - name: Generate Infracost cost estimate baseline
       shell: bash
@@ -40,11 +54,8 @@ runs:
         infracost breakdown --path=examples/terraform-directory/code \
                             --format=json \
                             --out-file=/tmp/infracost-base.json
-
-
     # Checkout the PR branch with your infrastructure changes.
     - uses: actions/checkout@v4
-
     - name: Run Infracost
       shell: bash
       run: |
@@ -52,7 +63,6 @@ runs:
                             --format=json \
                             --compare-to=/tmp/infracost-base.json \
                             --out-file=/tmp/infracost.json
-
     - name: Post Infracost comment
       shell: bash
       env:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned actions/checkout@v4 (used twice) to 11d5960a326750d5838078e36cf38b85af677262 and infracost/actions/setup@v3 to e9d6e6cd65e168e76b0de50ff9957d2fe8bb1832, keeping each tag in a trailing comment. The previous harden's diff was partly cut off. What it shows is the same pins plus removed blank lines, which have no security effect, so I left the blank lines alone. The comment-posting step already reads its values from env: variables instead of inline ${{ }} expressions. The expression in the checkout step's with: block is not a shell context, so it can't be used for injection.

