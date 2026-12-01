<!-- markdownlint-disable -->

# Hardening Report: michidk--run-komac/v2.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--run-komac/v2.1.0** was hardened automatically. 15 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite step uses a branch ref instead of a full commit SHA: `uses: cargo-bins/cargo-binstall@main`.

Locations:

- `action.yml:42`

### script-injection (severity: high)

Rule (a): the 'Install Komac' step puts `${{ inputs.komac-version }}` directly into the run script: `if [ "${{ inputs.komac-version }}" == 'latest' ]; then` and `cargo binstall komac@${{ inputs.komac-version }} -y`.

Locations:

- `action.yml:48`
- `action.yml:51`

### script-injection (severity: high)

Rule (a): the 'Set Custom Environment Variables' step puts `${{ inputs.custom-fork-owner }}`, `${{ inputs.custom-tool }}` and `${{ inputs.custom-tool-url }}` directly into the run script, e.g. `if [[ -n "${{ inputs.custom-fork-owner }}" ]]; then`.

Locations:

- `action.yml:57`
- `action.yml:60`
- `action.yml:63`

### script-injection (severity: high)

Rule (a): the 'Run Komac' step puts `${{ inputs.args }}` directly into the run script: `run: komac ${{ inputs.args }}`.

Locations:

- `action.yml:69`

### github-env-injection (severity: high)

The 'Set Custom Environment Variables' step writes inputs straight into $GITHUB_ENV with no `printf '%s' ... | tr -d '\n\r'` step: `echo "KOMAC_FORK_OWNER=${{ inputs.custom-fork-owner }}" >> $GITHUB_ENV`, and the same for KOMAC_CREATED_WITH (inputs.custom-tool) and KOMAC_CREATED_WITH_URL (inputs.custom-tool-url). A value containing a newline can add any environment variable it likes.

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
index 1fc4784..3f57bb7 100644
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
-          cargo binstall komac -y
-        else
-          cargo binstall komac@${{ inputs.komac-version }} -y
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
+      uses: cargo-bins/cargo-binstall@f8162f41a8ea5ec653c5cba967cc1b2d89c867c5 # main
+    - name: Install Komac
+      if: steps.check_komac.outputs.komac_installed == 'false'
+      shell: bash
+      env:
+        KOMAC_VERSION: ${{ inputs.komac-version }}
+      run: |
+        if [ "$KOMAC_VERSION" == 'latest' ]; then
+          cargo binstall komac -y
+        else
+          cargo binstall "komac@$KOMAC_VERSION" -y
+        fi
+    - name: Set Custom Environment Variables
+      shell: bash
+      env:
+        CUSTOM_FORK_OWNER: ${{ inputs.custom-fork-owner }}
+        CUSTOM_TOOL: ${{ i
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned cargo-bins/cargo-binstall to the main SHA eb767c8a6ccf6052ec83385229987e60bebb27cd. Moved every inputs.* expression into step env: blocks. Values written to GITHUB_ENV now have newlines stripped with tr -d '\n\r'. inputs.args is split into words the way upstream's inline expression was, honouring quotes (xargs split with an unmatched-quote check), then passed as a bash array. Normalised CRLF line endings to LF.

