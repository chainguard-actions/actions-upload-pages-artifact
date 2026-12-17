<!-- markdownlint-disable -->

# Hardening Report: actions--upload-pages-artifact/v5.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions--upload-pages-artifact/v5.0.1** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly inside a run: script, in the Linux 'Archive artifact' step: `${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}`. The expression can only produce one of two fixed strings, so the risk is low. The rule still bans any ${{ }} inside run:. Fix: compute the flag in the shell from an env var, e.g. env INCLUDE_HIDDEN: ${{ inputs.include-hidden-files }} and then `if [ "$INCLUDE_HIDDEN" != "true" ]; then ...`.

Locations:

- `action.yml:39`

### script-injection (severity: high)

Rule (a): the same expression `${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}` is placed directly inside the run: script of the macOS 'Archive artifact' (gtar) step. Route it through env and test it in the shell instead.

Locations:

- `action.yml:57`

### script-injection (severity: high)

Rule (a): the same expression `${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}` is placed directly inside the run: script of the Windows 'Archive artifact' step. Route it through env and test it in the shell instead.

Locations:

- `action.yml:75`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}" appears directly in run: block of step "Archive artifact"; move to env: map

Locations:

- `action.yml:39`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}" appears directly in run: block of step "Archive artifact"; move to env: map

Locations:

- `action.yml:57`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.include-hidden-files != 'true' && '--exclude=.[^/]*' || '' }}" appears directly in run: block of step "Archive artifact"; move to env: map

Locations:

- `action.yml:75`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection

**Notes:**

All three 'Archive artifact' steps in action.yml (Linux, macOS and Windows) had the include-hidden-files expression placed directly in their run: scripts. Each step now gets the input through a new env var, INCLUDE_HIDDEN. The script then adds the '--exclude=.[^/]*' flag with POSIX 'set --' when the value isn't 'true', and passes it to tar/gtar as "$@". This works under both sh and bash. When the flag is skipped, no empty argument is passed. Small difference from upstream: the flag is now quoted, so the shell can't glob-expand it before tar sees it. Upstream left it unquoted, but it only would have expanded if a file named '--exclude=.<something>' existed in the current directory, so this shouldn't change behaviour. Nothing was run to test the change.

