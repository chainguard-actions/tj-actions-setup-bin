<!-- markdownlint-disable -->

# Hardening Report: tj-actions--setup-bin/v1.2.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--setup-bin/v1.2.3** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'setup-bin-go' (action.yml) runs go-install.sh, which writes a value derived from the untrusted input `inputs.repository` to $GITHUB_OUTPUT without first stripping newlines. The offending line is: echo "binary_path=$TMPDIR/$INPUT_REPOSITORY" >> "$GITHUB_OUTPUT". The only processing is `basename`, which does not remove embedded newlines. A repository value containing '\n' could therefore inject extra key=value lines into the step outputs. Fix: run the value through printf '%s' ... | tr -d '\n\r' right before the write.

Locations:

- `go-install.sh:117`
- `action.yml:49`

### github-env-injection (severity: high)

Step 'setup-bin-rust' (action.yml) runs rust-install.sh, which writes BINARY_PATH to $GITHUB_OUTPUT without first stripping newlines. The offending line is: echo "binary_path=$BINARY_PATH" >> "$GITHUB_OUTPUT". BINARY_PATH is built from the untrusted input `inputs.repository` (through basename of INPUT_REPOSITORY and a find -name lookup), and no printf '%s' ... | tr -d '\n\r' step comes before the write.

Locations:

- `rust-install.sh:318`
- `action.yml:36`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dec5d80..8c8c430 100644
--- a/action.yml
+++ b/action.yml
@@ -1,5 +1,5 @@
 name: Setup Binary Packages
-description:  GitHub Action to install Go/Rust binaries
+description: GitHub Action to install Go/Rust binaries
 author: tj-actions
 inputs:
   token:
@@ -23,15 +23,30 @@ inputs:
     description: "Add v to the version if it doesn't have it"
     required: false
     default: true
-
 outputs:
   binary_path:
     description: 'Path to the installed binary'
     value: ${{ steps.setup-bin-rust.outputs.binary_path || steps.setup-bin-go.outputs.binary_path }}
-
 runs:
   using: 'composite'
   steps:
     - run: |
         bash $GITHUB_ACTION_PATH/rust-install.sh
       id: setup-bin-rust
@@ -57,7 +72,6 @@ runs:
         INPUT_REPOSITORY_OWNER: ${{ inputs.repository-owner }}
         INPUT_REPOSITORY: ${{ inputs.repository }}
         INPUT_VERSION: ${{ inputs.version }}
-
 branding:
   icon: arrow-down-circle
   color: white

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed go-install.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/go-install.sh b/go-install.sh
index 5cb673f..22813ec 100644
--- a/go-install.sh
+++ b/go-install.sh
@@ -109,5 +109,6 @@ fi
 # Make the binary executable
 chmod +x "$TMPDIR"/"$INPUT_REPOSITORY"
 
-# Return the binary path
-echo "binary_path=$TMPDIR/$INPUT_REPOSITORY" >> "$GITHUB_OUTPUT"
+# Return the binary path (sanitize INPUT_REPOSITORY to prevent newline injection)
+safe_repository=$(printf '%s' "$INPUT_REPOSITORY" | tr -d '\n\r')
+echo "binary_path=$TMPDIR/$safe_repository" >> "$GITHUB_OUTPUT"

```

Locations:

- `go-install.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed rust-install.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/rust-install.sh b/rust-install.sh
index a88f381..02be4c6 100755
--- a/rust-install.sh
+++ b/rust-install.sh
@@ -324,5 +324,6 @@ echo "Found binary: $BINARY_PATH"
 # Make the binary executable
 chmod +x "$BINARY_PATH"
 
-# Return the binary path
-echo "binary_path=$BINARY_PATH" >> "$GITHUB_OUTPUT"
+# Return the binary path (sanitize to prevent newline injection into GITHUB_OUTPUT)
+safe_binary_path=$(printf '%s' "$BINARY_PATH" | tr -d '\n\r')
+echo "binary_path=$safe_binary_path" >> "$GITHUB_OUTPUT"

```

Locations:

- `rust-install.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

go-install.sh and rust-install.sh now strip newlines from the binary path (printf '%s' ... | tr -d '\n\r') before writing it to $GITHUB_OUTPUT. Each value is captured on its own line first, not inside another function's argument. I re-applied the earlier action.yml changes that I could see: whitespace and blank-line cleanup. I also quoted "$GITHUB_ACTION_PATH/..." in both run steps. The earlier action.yml patch was cut off in the request, so any other changes it made could not be seen or re-applied. Nothing was run or tested.

