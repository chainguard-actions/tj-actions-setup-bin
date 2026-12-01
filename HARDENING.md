<!-- markdownlint-disable -->

# Hardening Report: tj-actions--setup-bin/v1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--setup-bin/v1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

go-install.sh (run by the setup-bin-go step in action.yml) writes a value built from the untrusted input inputs.repository (INPUT_REPOSITORY, only passed through basename) to $GITHUB_OUTPUT with no newline stripping: `echo "binary_path=$TMPDIR/$INPUT_REPOSITORY" >> "$GITHUB_OUTPUT"`. A value containing a newline could add extra output entries. Fix: strip newlines first, e.g. `safe=$(printf '%s' "$TMPDIR/$INPUT_REPOSITORY" | tr -d '\n\r')`, then write `binary_path=$safe`.

Locations:

- `go-install.sh:116`
- `action.yml:51`

### github-env-injection (severity: high)

rust-install.sh (run by the setup-bin-rust step in action.yml) writes BINARY_PATH to $GITHUB_OUTPUT with no newline stripping: `echo "binary_path=$BINARY_PATH" >> "$GITHUB_OUTPUT"`. BINARY_PATH comes from `find -name "$INPUT_REPOSITORY"`, where INPUT_REPOSITORY is the untrusted inputs.repository, so the found file name is controlled by the caller and by the downloaded archive. Fix: write `printf '%s' "$BINARY_PATH" | tr -d '\n\r'` instead of the raw value.

Locations:

- `rust-install.sh:394`
- `action.yml:35`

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
index 5cb673f..c6ab390 100644
--- a/go-install.sh
+++ b/go-install.sh
@@ -110,4 +110,5 @@ fi
 chmod +x "$TMPDIR"/"$INPUT_REPOSITORY"
 
 # Return the binary path
-echo "binary_path=$TMPDIR/$INPUT_REPOSITORY" >> "$GITHUB_OUTPUT"
+safe_binary_path=$(printf '%s' "$TMPDIR/$INPUT_REPOSITORY" | tr -d '\n\r')
+echo "binary_path=$safe_binary_path" >> "$GITHUB_OUTPUT"

```

Locations:

- `go-install.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed rust-install.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/rust-install.sh b/rust-install.sh
index a88f381..d58e78e 100755
--- a/rust-install.sh
+++ b/rust-install.sh
@@ -325,4 +325,5 @@ echo "Found binary: $BINARY_PATH"
 chmod +x "$BINARY_PATH"
 
 # Return the binary path
-echo "binary_path=$BINARY_PATH" >> "$GITHUB_OUTPUT"
+safe_binary_path=$(printf '%s' "$BINARY_PATH" | tr -d '\n\r')
+echo "binary_path=$safe_binary_path" >> "$GITHUB_OUTPUT"

```

Locations:

- `rust-install.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed both github-env-injection findings: go-install.sh and rust-install.sh now strip newlines from the binary path before writing binary_path to $GITHUB_OUTPUT, the same change the previous harden made. Both scripts run their commands as separate lines, so a failing command still stops the script under errexit. The previous action.yml patch only removed blank lines and fixed spacing. Its large hunk showed no added lines, so I couldn't tell what (if anything) it really added. I did not restore the blank lines it removed, because they have no effect. In action.yml I fixed the double space in the description and put quotes around $GITHUB_ACTION_PATH in both script calls. That last change was my own; the previous patch did not make it. Nothing has been run or tested.

