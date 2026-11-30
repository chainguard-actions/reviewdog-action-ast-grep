<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-ast-grep/v1.70.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-ast-grep/v1.70.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in script.sh, the supporting script run by the composite step in action.yml. Two variables built from workflow inputs are expanded unquoted as command arguments: `${INPUT_SG_FLAGS} |` (from inputs.sg_flags) on the ast-grep scan command, and `${INPUT_REVIEWDOG_FLAGS} |` (from inputs.reviewdog_flags) on the reviewdog command. A '# shellcheck disable=SC2086' comment is present, but the exemption only covers unquoted expansion inside an array assignment (NAME=($VAR)), not direct command arguments. A caller can therefore inject extra arguments through word splitting and wildcard (glob) expansion. Fix: split each value into an array once, e.g. `# shellcheck disable=SC2206` followed by `SG_FLAGS=(${INPUT_SG_FLAGS})`, then pass it as "${SG_FLAGS[@]}". Do the same for the reviewdog flags.

Locations:

- `script.sh:57`
- `script.sh:66`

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

I re-applied the previous harden to script.sh. INPUT_SG_FLAGS and INPUT_REVIEWDOG_FLAGS are each split once into an array with an unquoted assignment (SG_FLAGS=(${INPUT_SG_FLAGS}), REVIEWDOG_FLAGS=(${INPUT_REVIEWDOG_FLAGS})), under '# shellcheck disable=SC2086,SC2206'. The ast-grep and reviewdog commands now get them as "${SG_FLAGS[@]}" and "${REVIEWDOG_FLAGS[@]}". Splitting and glob expansion stay the same as upstream's unquoted expansion, so list inputs still become separate arguments. The script uses #!/bin/bash, so arrays are fine. reviewdog still reads ast-grep's output from the pipe as before. I haven't run anything to test the change.

