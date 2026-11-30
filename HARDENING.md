<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.70.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.70.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): script.sh, which the composite run step in action.yml calls, expands two workflow-controlled inputs without quotes as command arguments: `${INPUT_SG_FLAGS}` (line 58, from inputs.sg_flags) on the ast-grep command line, and `${INPUT_REVIEWDOG_FLAGS}` (line 68, from inputs.reviewdog_flags) on the reviewdog command line. The `# shellcheck disable=SC2086` comment on line 53 is not covered by the array-assignment exception. That exception only applies to the NAME=($VAR) form, and these are direct expansions into command arguments. Fix: split each flag list into an array first, with the shellcheck directive (e.g. `# shellcheck disable=SC2206` then `SG_FLAGS=(${INPUT_SG_FLAGS})`, and the same for reviewdog), then pass them as "${SG_FLAGS[@]}".

Locations:

- `script.sh:58`
- `script.sh:68`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed script.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/script.sh b/script.sh
index 1712378..170db3e 100755
--- a/script.sh
+++ b/script.sh
@@ -50,12 +50,17 @@ echo '::endgroup::'
 
 echo '::group:: Running ast-grep with reviewdog 🐶 ...'
 
-# shellcheck disable=SC2086
+# Same whitespace split and glob as upstream's unquoted expansion.
+# shellcheck disable=SC2086,SC2206
+SG_FLAGS=(${INPUT_SG_FLAGS})
+# shellcheck disable=SC2086,SC2206
+REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS})
+
 ast-grep scan \
   --config="${INPUT_SG_CONFIG}" \
   --custom-languages "${INPUT_CUSTOM_LANGUAGES}" \
   --json=compact \
-  ${INPUT_SG_FLAGS} |
+  "${SG_FLAGS[@]}" |
   jq -f "${GITHUB_ACTION_PATH}/to-rdjsonl.jq" -c |
   reviewdog \
     -f=rdjsonl \
@@ -65,7 +70,7 @@ ast-grep scan \
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
     -level="${INPUT_LEVEL}" \
-    ${INPUT_REVIEWDOG_FLAGS} |
+    "${REVIEWDOG_FLAGS[@]}" |
   tee "${INPUT_OUTPUT_DIR}/${OUTPUT_FILE_NAME}"
 
 exit_code=${PIPESTATUS[1]}

```

Locations:

- `script.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In script.sh, the two flag inputs are now split into bash arrays before they reach a command line: SG_FLAGS=(${INPUT_SG_FLAGS}) and REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS}), each with a '# shellcheck disable=SC2086,SC2206' directive. The ast-grep and reviewdog command lines then use "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}". This is the same patch the previous harden applied. The unquoted array assignment splits on whitespace and expands globs exactly as upstream's unquoted expansion did, and an empty input gives no argument. I didn't use xargs, so quotes in the values are still treated as plain text, as upstream did. No changes were needed in action.yml. I haven't run the action to test this.

