<!-- markdownlint-disable -->

# Hardening Report: tj-actions--setup-bin/v1.2.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tj-actions--setup-bin/v1.2.4** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'setup-bin-go' (action.yml line 49) runs go-install.sh, and that script writes a value built from the untrusted input inputs.repository to $GITHUB_OUTPUT without cleaning it first. The script does INPUT_REPOSITORY=$(basename "$INPUT_REPOSITORY") and then echo "binary_path=$TMPDIR/$INPUT_REPOSITORY" >> "$GITHUB_OUTPUT". Nothing removes newlines, so a newline in the input could inject extra output entries. Fix: run the value through printf '%s' ... | tr -d '\n\r' just before the write.

Locations:

- `go-install.sh:118`
- `action.yml:49`

### github-env-injection (severity: high)

Step 'setup-bin-rust' (action.yml line 36) runs rust-install.sh, and that script writes BINARY_PATH to $GITHUB_OUTPUT without cleaning it first. BINARY_PATH comes from a find whose -name pattern uses the untrusted input inputs.repository (via INPUT_REPOSITORY), and it matches file names inside a downloaded archive. The write is echo "binary_path=$BINARY_PATH" >> "$GITHUB_OUTPUT". Nothing removes newlines first. Fix: run the value through printf '%s' ... | tr -d '\n\r' just before the write.

Locations:

- `rust-install.sh:340`
- `action.yml:36`

### script-injection (severity: high)

Rule (b): both composite run steps expand an environment variable without double quotes: 'bash $GITHUB_ACTION_PATH/rust-install.sh' and 'bash $GITHUB_ACTION_PATH/go-install.sh'. The runner sets GITHUB_ACTION_PATH, so the risk is low, but the check says to quote env vars in composite run blocks when in doubt. Fix: quote it as bash "$GITHUB_ACTION_PATH/rust-install.sh" (and the same for go-install.sh).

Locations:

- `action.yml:36`
- `action.yml:49`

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

**Fixes applied:** github-env-injection, script-injection, prior-fix

**Notes:**

Fixed all findings:
- go-install.sh and rust-install.sh: each script now strips newlines and carriage returns from the binary path (printf '%s' ... | tr -d '\n\r') right before writing it to $GITHUB_OUTPUT. A newline in the repository input can no longer add extra output entries. Normal paths come out unchanged.
- action.yml: $GITHUB_ACTION_PATH is now double-quoted in both run steps.
- Previous harden: its script changes are the same newline fix above, so they're back in place. The visible part of its action.yml change only fixed a double space in the description and removed some blank lines. I fixed the description but didn't remove the blank lines, since they make no difference to behaviour. The patch also listed 15 added lines it didn't show, so I couldn't redo those.

I didn't run the action to check these edits.

