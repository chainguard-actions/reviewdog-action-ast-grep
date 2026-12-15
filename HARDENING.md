<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.71.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.71.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): script.sh is the supporting script that action.yml's run step executes. It passes workflow-controlled inputs to ast-grep and reviewdog as unquoted command arguments: `${INPUT_SG_FLAGS} |` (line 58, from inputs.sg_flags) and `${INPUT_REVIEWDOG_FLAGS} |` (line 68, from inputs.reviewdog_flags). The shellcheck SC2086 directive above does not exempt them, because the exemption only covers unquoted expansion into an array assignment such as NAME=($VAR). To fix this, split each value into an array first (with the shellcheck directive on that line), e.g. `# shellcheck disable=SC2206` then `SG_FLAGS=(${INPUT_SG_FLAGS})`, and pass it as "${SG_FLAGS[@]}". Do the same for the reviewdog flags.

Locations:

- `script.sh:58`
- `script.sh:68`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

I fixed the script-injection finding in script.sh. The sg_flags and reviewdog_flags inputs are no longer passed straight into the commands unquoted. Each one is now split into a bash array first (SG_FLAGS=(${INPUT_SG_FLAGS}) and REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS}), each with a shellcheck SC2206 directive), and the commands receive them as "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}". The arrays split on whitespace and expand globs exactly as upstream's unquoted expansion did, so the arguments the tools get are unchanged. An empty input still adds no argument. Array syntax is safe here because the script has a #!/bin/bash shebang and the composite step runs it with shell: bash. Nothing was run to test the change.

