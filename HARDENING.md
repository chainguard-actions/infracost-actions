<!-- markdownlint-disable -->

# Hardening Report: infracost--actions/v5.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **infracost--actions/v5.0.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses action references pinned to mutable tags rather than full 40-char commit SHAs: 'uses: actions/checkout@v4' (line 25), 'uses: infracost/actions/setup@v3' (line 32), 'uses: actions/checkout@v4' (line 46).

Locations:

- `action.yml:25`
- `action.yml:32`
- `action.yml:46`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned all three action references in action.yml to full commit SHAs and kept the tag as a trailing comment. Both actions/checkout@v4 uses now point to 11d5960a326750d5838078e36cf38b85af677262, and infracost/actions/setup@v3 now points to e9d6e6cd65e168e76b0de50ff9957d2fe8bb1832. The SHAs came from lookup_action_sha. Nothing else was changed and the edit has not been run or tested.

