---
name: k8s-rebase
description: Rebase a Go project to a new Kubernetes version by bumping all k8s.io/* dependencies, running codegen, updating version references, and fixing build breakage with antagonistic review.
argument-hint: "<version> (e.g., 1.36.0)"
user-invocable: true
allowed-tools: Bash, Read
---

# Kubernetes Rebase

Automates the k8s dependency rebase for Go projects that consume
`k8s.io/*` packages. Phases 0-3 (mechanical) run via script.
Phase 4 (build validation and fixups) is agent-guided.

**Arguments:** $ARGUMENTS

---

## Phase 0-3: Mechanical Rebase

```bash
#!/bin/bash
set -euo pipefail
REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null)
[ -z "$REPO_ROOT" ] && echo "ERROR: Not in a git repo" && exit 1
SCRIPT=$(find "$HOME/.claude" -name "k8s-rebase.sh" -path "*/k8s-rebase/scripts/*" 2>/dev/null | head -1)
[ -z "$SCRIPT" ] && echo "ERROR: k8s-rebase.sh not found" && exit 1
exec bash "$SCRIPT" $ARGUMENTS
```

Exit 0: already at target. Exit 1: error. Exit 2: proceed to Phase 4.

---

## Phase 4: Build Validation and Fixups

### Step 1: Validate

```bash
SCRIPT=$(find "$HOME/.claude" -name "k8s-rebase-validate.sh" -path "*/k8s-rebase/scripts/*" 2>/dev/null | head -1)
[ -n "$SCRIPT" ] && bash "$SCRIPT" || make 2>&1 | tee /tmp/rebase-build.log
```

Exit 0: done. Exit 1: read `.rebase-tmp/summary.txt`.

Fix errors from ALL modules — not just go-controller.
Conformance and e2e errors are commonly missed.

If summary contains `## CODEGEN FAILURE`, fix the codegen script
(e.g. remove dropped flags), re-run codegen, commit, re-validate.

### Step 2: Fix errors

```bash
cat .rebase-tmp/summary.txt
[ -f .rebase-tmp/new-gates.txt ] && cat .rebase-tmp/new-gates.txt
PATTERNS=$(find "$HOME/.claude" -name "k8s-rebase-patterns.md" -path "*/k8s-rebase/docs/*" 2>/dev/null | head -1)
[ -n "$PATTERNS" ] && cat "$PATTERNS"
```

**Priority 1: Fix the code.** API changes, type mismatches, renamed
functions, deprecated imports. When converting types, read the FULL
struct definition and map ALL fields. **NEVER** suppress lint
analyzers or skip test files.

**Priority 2: Fix test infrastructure.** Resource leaks, outdated
fakes, missing cleanup.

**Priority 3 (last resort): Configure test environment.** Only for
upstream k8s limitations (e.g., fake clientsets). Requires TODO
comment with upstream issue URL.

Create separate `--signoff` commits per fix category.

**Proactive scans** — run before relying on lint:
```bash
grep -rn 'golang.org/x/exp/' --include='*.go' . | grep -v vendor
grep -rn 'reflect\.Ptr\b' --include='*.go' . | grep -v vendor
grep -rn 'FieldsV1\.Raw\b' --include='*.go' . | grep -v vendor
```
Fix every occurrence (see patterns doc for replacements and
import placement rules). After migrating x/exp, run
`go mod tidy && go mod vendor` to remove it (use a container
with `--userns=keep-id` if local Go is too old).

**Feature gates** — for each gate in `.rebase-tmp/new-gates.txt`:
1. Check patterns doc for a known fix — apply immediately.
2. If no pattern, test with a 3m timeout (enabled vs disabled).
3. If disabling is needed: add gate AND ALL dependents to
   `hack/test-go.sh` AND EVERY test file with WatchListClient.
   Find files: `grep -rl 'WatchListClient' --include='*_test.go' --include='*_suite_test.go' . | grep -v vendor`
   Use each file's mechanism (os.Setenv, t.Setenv, or SetFromMap).
   Add dependents to ALL files, not just SetFromMap files.
   In `init()` functions, use `panic()` not `t.Fatalf()`.

### Step 3: Mandatory checks

Run ALL of these before proceeding. Fix any failures.

**A. Version references:**
```bash
grep -rn "v1\.OLD_MINOR" --include='*.sh' --include='*.yml' --include='*.yaml' --include='*.md' --include='Makefile*' --include='Dockerfile*' . | grep -v vendor | grep -v '\.git/'
grep -rn "\b1\.OLD_MINOR\b" --include='*.md' docs/ | grep -v vendor
grep -rn "golang.*OLD_GO\|GO_VERSION.*OLD_GO" --include='*.yml' --include='*.yaml' --include='Makefile*' --include='Dockerfile*' . | grep -v vendor | grep -v '\.git/'
```
**KIND image:** Check if `kindest/node:v1.NEW_MINOR.0` exists
(`docker manifest inspect`). If NOT: revert `K8S_VERSION` in CI
workflows, test scripts, and `contrib/` back to the previous
version (the Phase 3 script updates them, but CI breaks without
the image). Keep the update only in docs. The code rebase is
correct regardless.

**B. golangci-lint version** — must support the new Go version.
The Phase 3 script bumps `hack/lint.sh` but the bump can fail
silently. If lint.sh still has the old version, bump it manually
to the latest. CI test.yml must match:
```bash
grep 'VERSION=' go-controller/hack/lint.sh | head -1
grep 'version:' .github/workflows/test.yml | head -3
```

**C. Deprecated AddToScheme** — find which vendored packages
now mark AddToScheme as deprecated, then fix ALL callers:
```bash
# 1. Which vendored packages have deprecated AddToScheme?
grep -rl 'Deprecated.*Install' go-controller/vendor/ --include='*.go' | sed 's|go-controller/vendor/||; s|/[^/]*$||' | sort -u
# 2. For each package: find ALL source files that import it
#    and call .AddToScheme — replace with .Install
#    (check ALL modules, not just go-controller — the same
#    package may be imported under different aliases)
```

**D. Nilness dead code** — look for `if err != nil` after calls
that don't return an error. If `err` was already checked and
nothing reassigned it, the block is dead code — remove it.

**E. Lint clean** — zero warnings. Check gci section config
if import ordering warnings persist.

**F. Uncommitted files:**
```bash
git status --short -- . ':!.rebase-tmp' | grep -v '^\?'
```

### Step 4: Antagonistic review

```bash
REVIEW=$(find "$HOME/.claude" -name "k8s-rebase-review.sh" -path "*/k8s-rebase/scripts/*" 2>/dev/null | head -1)
if [ -n "$REVIEW" ]; then
  COMMIT=$(git rev-parse HEAD)
  bash "$REVIEW" "$COMMIT" "PASTE_THE_ORIGINAL_ERROR_FROM_SUMMARY"
fi
```

If REJECT: revert, retry with feedback. After 2 cycles, flag
for human review.

### Step 5: Done

```bash
rm -rf .rebase-tmp/
```
