<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.71.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.71.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): unquoted shell expansion of workflow-controlled input in script.sh, the supporting script that action.yml runs. INPUT_SG_FLAGS (from inputs.sg_flags) and INPUT_REVIEWDOG_FLAGS (from inputs.reviewdog_flags) are expanded unquoted straight into command arguments: `  ${INPUT_SG_FLAGS} |` (line 58) and `    ${INPUT_REVIEWDOG_FLAGS} |` (line 68). The shellcheck SC2086 directive sits on a direct command expansion, not on an array assignment, so the exemption does not apply. Fix: split each one into an array, e.g. `# shellcheck disable=SC2206` followed by `SG_FLAGS=(${INPUT_SG_FLAGS})`, then pass "${SG_FLAGS[@]}". Do the same for the reviewdog flags.

Locations:

- `script.sh:58`
- `script.sh:68`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

script.sh: INPUT_SG_FLAGS and INPUT_REVIEWDOG_FLAGS are now split into bash arrays with an unquoted assignment (SG_FLAGS=(${INPUT_SG_FLAGS}), with a shellcheck SC2206 disable comment), and passed to the commands as "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}". This splits on whitespace and expands globs exactly as upstream's unquoted expansion did. An empty input gives no arguments. reviewdog still reads its input from the pipe because no xargs is used. The script runs under bash (#!/bin/bash) and does not use set -u, so arrays are safe here, including an empty array on bash 3.2. I didn't run the script or any tests.

