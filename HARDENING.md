<!-- markdownlint-disable -->

# Hardening Report: michidk--run-komac/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--run-komac/v2** was hardened automatically. 15 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references an action by a mutable branch instead of a commit SHA: `uses: cargo-bins/cargo-binstall@main`.

Locations:

- `action.yml:42`

### script-injection (severity: high)

Step 'Install Komac' breaks rule (a): `${{ inputs.komac-version }}` is placed straight into the run script, e.g. `if [ "${{ inputs.komac-version }}" == 'latest' ]; then` and `cargo binstall komac@${{ inputs.komac-version }} --locked -y`.

Locations:

- `action.yml:48`
- `action.yml:51`

### script-injection (severity: high)

Step 'Set Custom Environment Variables' breaks rule (a): `${{ inputs.custom-fork-owner }}`, `${{ inputs.custom-tool }}` and `${{ inputs.custom-tool-url }}` are placed straight into the run script, e.g. `if [[ -n "${{ inputs.custom-fork-owner }}" ]]; then`.

Locations:

- `action.yml:57`

### script-injection (severity: high)

Step 'Run Komac' breaks rule (a): `run: komac ${{ inputs.args }}` places the args input straight into the shell command, so it can run any command.

Locations:

- `action.yml:69`

### github-env-injection (severity: high)

Step 'Set Custom Environment Variables' writes inputs to $GITHUB_ENV with no newline stripping (`printf '%s' | tr -d '\n\r'`): `echo "KOMAC_FORK_OWNER=${{ inputs.custom-fork-owner }}" >> $GITHUB_ENV`, `echo "KOMAC_CREATED_WITH=${{ inputs.custom-tool }}" >> $GITHUB_ENV`, `echo "KOMAC_CREATED_WITH_URL=${{ inputs.custom-tool-url }}" >> $GITHUB_ENV`. A value with a newline in it can set any environment variable.

Locations:

- `action.yml:58`
- `action.yml:61`
- `action.yml:64`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.komac-version }}" appears directly in run: block of step "Install Komac"; move to env: map

Locations:

- `action.yml:48`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.komac-version }}" appears directly in run: block of step "Install Komac"; move to env: map

Locations:

- `action.yml:51`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-fork-owner }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:57`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-fork-owner }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:58`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-tool }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:60`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-tool }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:61`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-tool-url }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:63`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.custom-tool-url }}" appears directly in run: block of step "Set Custom Environment Variables"; move to env: map

Locations:

- `action.yml:64`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Run Komac"; move to env: map

Locations:

- `action.yml:70`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 063efad..66ec863 100644
--- a/action.yml
+++ b/action.yml
@@ -1,69 +1,97 @@
-name: 'Run Komac'
-description: 'Sets up and runs Komac with optional customizations'
-branding:
-  color: 'blue'
-  icon: 'upload-cloud'
-
-inputs:
-  komac-version:
-    description: 'Komac version to use (default: latest)'
-    required: false
-    default: 'latest'
-  args:
-    description: 'Arguments to run Komac with'
-    required: true
-  custom-fork-owner:
-    description: 'Specify a custom fork owner of Komac, if any'
-    required: false
-  custom-tool:
-    description: 'Name of a custom tool to use with Komac'
-    required: false
-  custom-tool-url:
-    description: 'URL of the custom tool, if applicable'
-    required: false
-
-runs:
-  using: 'composite'
-  steps:
-    - name: Check for Komac Installation
-      id: check_komac
-      shell: bash
-      run: |
-        if komac --version &> /dev/null; then
-          echo "Komac is already installed."
-          echo "komac_installed=true" >> $GITHUB_OUTPUT
-        else
-          echo "Komac is not installed."
-          echo "komac_installed=false" >> $GITHUB_OUTPUT
-        fi
-        
-    - name: Install binstall
-      if: steps.check_komac.outputs.komac_installed == 'false'
-      uses: cargo-bins/cargo-binstall@main
-
-    - name: Install Komac
-      if: steps.check_komac.outputs.komac_installed == 'false'
-      shell: bash
-      run: |
-        if [ "${{ inputs.komac-version }}" == 'latest' ]; then
-          cargo binstall komac --locked -y
-        else
-          cargo binstall komac@${{ inputs.komac-version }} --locked -y
-        fi
-
-    - name: Set Custom Environment Variables
-      shell: bash
-      run: |
-        if [[ -n "${{ inputs.custom-fork-owner }}" ]]; then
-          echo "KOMAC_FORK_OWNER=${{ inputs.custom-fork-owner }}" >> $GITHUB_ENV
-        fi
-        if [[ -n "${{ inputs.custom-tool }}" ]]; then
-          echo "KOMAC_CREATED_WITH=${{ inputs.custom-tool }}" >> $GITHUB_ENV
-        fi
-        if [[ -n "${{ inputs.custom-tool-url }}" ]]; then
-          echo "KOMAC_CREATED_WITH_URL=${{ inputs.custom-tool-url }}" >> $GITHUB_ENV
-        fi
-
-    - name: Run Komac
-      shell: bash
-      run: komac ${{ inputs.args }}
+name: 'Run Komac'
+description: 'Sets up and runs Komac with optional customizations'
+branding:
+  color: 'blue'
+  icon: 'upload-cloud'
+inputs:
+  komac-version:
+    description: 'Komac version to use (default: latest)'
+    required: false
+    default: 'latest'
+  args:
+    description: 'Arguments to run Komac with'
+    required: true
+  custom-fork-owner:
+    description: 'Specify a custom fork owner of Komac, if any'
+    required: false
+  custom-tool:
+    description: 'Name of a custom tool to use with Komac'
+    required: false
+  custom-tool-url:
+    description: 'URL of the custom tool, if applicable'
+    required: false
+runs:
+  using: 'composite'
+  steps:
+    - name: Check for Komac Installation
+      id: check_komac
+      shell: bash
+      run: |
+        if komac --version &> /dev/null; then
+          echo "Komac is already installed."
+          echo "komac_installed=true" >> $GITHUB_OUTPUT
+        else
+          echo "Komac is not installed."
+          echo "komac_installed=false" >> $GITHUB_OUTPUT
+        fi
+    - name: Install binstall
+      if: steps.check_komac.outputs.komac_installed == 'false'
+      uses: cargo-bins/cargo-binstall@b874e25ea559687bec77e281e9b271aa1367b624 # main
+    - name: Install Komac
+      if: steps.check_komac.outputs.komac_installed == 'false'
+      shell: bash
+      env:
+        KOMAC_VERSION: ${{ inputs.komac-version }}
+      run: |
+        if [ "$KOMAC_VERSION" == 'latest' ]; then
+          cargo binstall komac --locked -y
+        else
+          cargo binstall "komac@$KOMAC_VERSION" --locked -y
+        fi
+    - name: Set Custom Environment Variables
+      shell: bash
+      env:
+        INPUT_CUSTOM_FORK_OWNER: ${{ inputs.custom
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned cargo-bins/cargo-binstall@main to eb767c8a6ccf6052ec83385229987e60bebb27cd (# main). Moved all inputs (komac-version, custom-fork-owner, custom-tool, custom-tool-url, args) into step env blocks. GITHUB_ENV writes now strip CR/LF via printf|tr. The args input (previously inlined as an expression, so shell-quote-aware) is tokenized with the guarded quote-aware xargs split into a bash array, including unmatched-quote check, and passed as "${args[@]}" to komac. Also quoted $GITHUB_OUTPUT. Re-applies prior harden's changes.

