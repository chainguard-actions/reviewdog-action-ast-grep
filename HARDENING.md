<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.70.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.70.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): script.sh, which action.yml runs as its main step, expands two workflow-controlled inputs without quotes as command arguments: `${INPUT_SG_FLAGS} |` (line 59, from inputs.sg_flags) and `${INPUT_REVIEWDOG_FLAGS} |` (line 68, from inputs.reviewdog_flags). The `# shellcheck disable=SC2086` comment sits above the whole pipeline, but these are inline command-argument expansions, not array assignments, so the array-assignment exemption does not cover them. Hardened fix that keeps the whitespace-separated list behaviour: before the pipeline, assign each to an array with a directive, e.g. `# shellcheck disable=SC2086,SC2206` followed by `SG_FLAGS=(${INPUT_SG_FLAGS})` and `REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS})`. Then pass them as "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}".

Locations:

- `script.sh:59`
- `script.sh:68`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

script.sh (bash): before the pipeline, INPUT_SG_FLAGS and INPUT_REVIEWDOG_FLAGS are now each assigned unquoted into an array (SG_FLAGS=(${INPUT_SG_FLAGS}), REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS})), with shellcheck disable=SC2086,SC2206 on each line. The ast-grep and reviewdog commands now take "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}". Each value is still split on whitespace and globbed the same way upstream's unquoted expansion did, and an empty value adds no argument. The pipe that feeds reviewdog on stdin is unchanged. Nothing was run to test this.

