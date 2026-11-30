<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): script.sh, which the composite step in action.yml runs, expands two workflow-controlled inputs without quotes: `${INPUT_SG_FLAGS}` (from inputs.sg_flags) in the `ast-grep scan` command and `${INPUT_REVIEWDOG_FLAGS}` (from inputs.reviewdog_flags) in the `reviewdog` command. The `# shellcheck disable=SC2086` directive does not exempt these, because the exemption only covers array assignments (NAME=($VAR)). The shell splits these values on whitespace and expands globs in them, so the caller can inject extra arguments. The fix is to collect each list into an array first, with the directive on that line (e.g. `# shellcheck disable=SC2206` then `SG_FLAGS=(${INPUT_SG_FLAGS})`), and pass it as "${SG_FLAGS[@]}". Do the same for the reviewdog flags.

Locations:

- `script.sh:58`
- `script.sh:68`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed script.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/script.sh b/script.sh
index 1712378..33e1373 100755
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

script.sh: collected INPUT_SG_FLAGS and INPUT_REVIEWDOG_FLAGS into bash arrays via unquoted array assignment (same whitespace split + glob as upstream, shellcheck SC2206 directive on each line) and passed them as "${SG_FLAGS[@]}" / "${REVIEWDOG_FLAGS[@]}". Reviewdog stdin pipeline untouched. This re-applies the prior harden's patch exactly. action.yml already passes inputs via env and pins uses: by SHA; no changes needed.

