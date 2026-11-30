<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.70.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.70.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the action's script.sh (called by the composite run step in action.yml) expands two input-derived env vars without quotes as command arguments: line 58 `${INPUT_SG_FLAGS} |` (from inputs.sg_flags), passed to `ast-grep scan`, and line 68 `${INPUT_REVIEWDOG_FLAGS} |` (from inputs.reviewdog_flags), passed to `reviewdog`. The `# shellcheck disable=SC2086` directive on line 53 does not trigger the exemption, because the exemption only covers unquoted expansion into an array assignment (NAME=($VAR)). These are bare command-argument expansions, so the shell word-splits and glob-expands caller-controlled data. Fix: parse the flags into an array (with the SC2206 directive) and pass it as "${arr[@]}".

Locations:

- `script.sh:58`
- `script.sh:68`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed script.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/script.sh b/script.sh
index 1712378..2200344 100755
--- a/script.sh
+++ b/script.sh
@@ -50,12 +50,17 @@ echo '::endgroup::'
 
 echo '::group:: Running ast-grep with reviewdog 🐶 ...'
 
-# shellcheck disable=SC2086
+# Same whitespace split and glob as upstream's unquoted expansion.
+# shellcheck disable=SC2206
+SG_FLAGS=(${INPUT_SG_FLAGS})
+# shellcheck disable=SC2206
+REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS})
+
 ast-grep scan \
   --config="${INPUT_SG_CONFIG}" \
   --custom-languages "${INPUT_CUSTOM_LANGUAGES}" \
   --json=compact \
-  ${INPUT_SG_FLAGS} |
+  ${SG_FLAGS[@]+"${SG_FLAGS[@]}"} |
   jq -f "${GITHUB_ACTION_PATH}/to-rdjsonl.jq" -c |
   reviewdog \
     -f=rdjsonl \
@@ -65,7 +70,7 @@ ast-grep scan \
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
     -level="${INPUT_LEVEL}" \
-    ${INPUT_REVIEWDOG_FLAGS} |
+    ${REVIEWDOG_FLAGS[@]+"${REVIEWDOG_FLAGS[@]}"} |
   tee "${INPUT_OUTPUT_DIR}/${OUTPUT_FILE_NAME}"
 
 exit_code=${PIPESTATUS[1]}

```

Locations:

- `script.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

script.sh: tokenized INPUT_SG_FLAGS and INPUT_REVIEWDOG_FLAGS via unquoted array assignment (same whitespace split + glob as upstream, SC2206 directive) and pass them as ${ARR[@]+"${ARR[@]}"} to ast-grep scan and reviewdog. Re-applies the previous harden patch exactly. action.yml already passes inputs via env and has pinned uses; no change needed.

