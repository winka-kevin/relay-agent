---
name: winka-eng-sync-template
description: Pull the latest template updates from the upstream dev-template-repository into this downstream project. Uses three-way merge (old template → new template → local) to preserve local customizations while applying template changes.
argument-hint: "optional: --staging flag and/or upstream repo URL"
---

# Sync Template

Pull and apply the latest template updates from the upstream dev-template-repository into this project. Uses stored sync state for three-way comparison so that local customizations are preserved while template infrastructure changes are applied cleanly.

## Prerequisites

This skill is designed to run in **downstream projects** that were created from the dev-template-repository. It should NOT be run in the template repository itself.

## Check Arguments

**Branch selection.** Parse `$ARGUMENTS` for a `--staging` token:
- If present → set `$UPSTREAM_BRANCH=staging`. Use this for early-preview / dogfooding template updates that haven't been merged to `production` yet.
- If absent → default `$UPSTREAM_BRANCH=production`. This is the stable, reviewed source and should be the default for most syncs.

Strip the `--staging` token from `$ARGUMENTS` before applying the URL-detection logic below so it isn't mistaken for an upstream URL.

**Upstream URL detection.** If the remaining `$ARGUMENTS` contains a repo URL, use it as the upstream source. Otherwise, attempt to detect the template repository:
1. Check git remotes for a `template` remote: `git remote get-url template 2>/dev/null`
2. If no `template` remote exists, ask the user for the upstream template repository URL

Surface the resolved values back to the user before fetching:

```
Syncing from: <upstream-url> @ $UPSTREAM_BRANCH
```

## Workflow Steps

### 1. Fetch Template

Add a temporary remote, fetch the template's `$UPSTREAM_BRANCH` (resolved in "Check Arguments" — defaults to `production`, `staging` when the `--staging` flag is passed), then immediately remove the remote. The fetched refs remain available for the duration of this skill invocation.

**Pre-fetch safety check** — make sure `template/$UPSTREAM_BRANCH` is not a real working branch the user owns:
```bash
# If template/$UPSTREAM_BRANCH exists AND has commits NOT in any tracked remote, abort
if git show-ref --verify --quiet "refs/heads/template/$UPSTREAM_BRANCH"; then
  if ! git for-each-ref --contains "refs/heads/template/$UPSTREAM_BRANCH" refs/remotes/ | grep -q .; then
    echo "ERROR: A local branch named 'template/$UPSTREAM_BRANCH' exists with commits not tracked by any remote."
    echo "Rename it before running this skill: git branch -m template/$UPSTREAM_BRANCH my-other-name"
    exit 1
  fi
fi
```

**Pre-fetch cleanup:**
```bash
# Remove any stale local or remote-tracking branches named template/$UPSTREAM_BRANCH
git branch -D "template/$UPSTREAM_BRANCH" 2>/dev/null || true
git update-ref -d "refs/remotes/template/$UPSTREAM_BRANCH" 2>/dev/null || true
```

**Fetch from remote:**
```bash
git remote add template <upstream-url>
git fetch template "$UPSTREAM_BRANCH:refs/heads/template/$UPSTREAM_BRANCH"
git remote remove template
```

The fetched branch is stored as a local tracking branch `refs/heads/template/$UPSTREAM_BRANCH` to avoid ambiguous ref resolution issues.

**CRITICAL: Validate the fetch immediately**
```bash
NEW_COMMIT=$(git rev-parse "refs/heads/template/$UPSTREAM_BRANCH")
# Verify the commit is NOT from local history (sanity check)
if git merge-base --is-ancestor HEAD "$NEW_COMMIT"; then
  echo "ERROR: Fetched commit appears to be from local history, not template!"
  exit 1
fi
```

Store `$NEW_COMMIT` in a variable and use it explicitly throughout the sync (do NOT use the ambiguous `template/$UPSTREAM_BRANCH` ref).

### 2. Load Sync State

Check for `.template-sync-state` in the project root:

- **If it exists**, read it. The format is:
  - Line 1: `commit:<full-sha>` — the template commit hash from the last sync
  - Remaining lines: file paths that were in the template at last sync
- **If it does not exist**, this is the **first sync**. Fall back to two-way comparison (Step 3a). Set `old_commit` to `null`.

Extract:
- `old_commit` — the commit hash from line 1 (or `null` if first sync)
- `old_file_list` — the set of file paths from the remaining lines (or empty set if first sync)

### 3. Enumerate Template Files

List **all** files in the template repository's `$UPSTREAM_BRANCH` branch using the stored commit hash (NOT the ambiguous ref):
```bash
git ls-tree -r --name-only "$NEW_COMMIT"
```

**Validate template structure** to ensure we fetched the actual template (not a local branch):
```bash
# Check that the template contains the expected .claude/ directory structure
if ! git show "$NEW_COMMIT":.claude/rules/behavioral.md > /dev/null 2>&1; then
  echo "ERROR: Fetched commit does not contain expected template structure (.claude/rules/behavioral.md)"
  exit 1
fi
```

This validates that we're working with the actual template, not a stale local branch.

Exclude files that are project-specific and should never be synced:
- `.git/` directory
- Files listed in the project's `.template-sync-exclude` file (per-project sync-exclusion — see below)

**Apply the `.template-sync-exclude` mechanism:**

1. Read `.template-sync-exclude` from the project root (one path per line; `#` comments and blank lines are ignored).
   - **If it is absent, create it with the default contents below, then apply it.** This is self-healing: every existing downstream gets the file on its next sync, with no manual migration.
     ```
     # Files seeded once from the template at clone, then owned per-project. Never re-synced.
     # Substance lives in .claude/rules/ (synced) and is indexed in file-paths.md (synced).
     CLAUDE.md
     README.md
     ```
2. Build `exclude_set` = the paths listed in the file **plus `.template-sync-exclude` itself** (always self-excluded — it is per-project sync config and must never be synced).
3. Remove every path in `exclude_set` from the enumerated template file list **before** categorization (Step 4).

### 4. Compare Files

#### 4a. First Sync (no sync state) — Two-Way Comparison

When `old_commit` is `null`, fall back to simple two-way comparison (current template vs local). This is the same behavior as pre-three-way-merge syncs.

For each file in the template:
1. Read the template version: `git show "$NEW_COMMIT":<file-path>`
2. Compare with the local version (if it exists)
3. Categorize:
   - **New** — exists in template but not locally
   - **Updated** — exists in both but content differs
   - **Unchanged** — exists in both and is identical

Skip removal detection on first sync (no baseline to compare against).

#### 4b. Subsequent Syncs (sync state exists) — Three-Way Comparison

When `old_commit` is available, perform three-way comparison using three versions of each file:
- **Old template**: `git show <old_commit>:<file-path>` (template at last sync)
- **New template**: `git show "$NEW_COMMIT":<file-path>` (template now)
- **Local**: current file on disk

**Honor `exclude_set` here too:** before computing the union below, remove every path in `exclude_set` (built in Step 3) from `old_file_list`. Otherwise an excluded file that was present in the old baseline (e.g. a `CLAUDE.md` recorded by a pre-exclusion sync) would be absent from the new template list and mis-categorized as **Removed (suggest deletion)**.

For each file in the **union** of the new template file list and the old file list:

1. Read all three versions (old template, new template, local). Any version may not exist.
2. Categorize based on what changed:

| Old Template | New Template | Local | Category | Action |
|:---:|:---:|:---:|---|---|
| — | exists | — | **New** | Create locally |
| same | same | same | **Unchanged** | Skip |
| A | B | A | **Safe update** | Local matches old template (no local customization) → full replace with new template |
| A | A | B | **Local-only** | Template didn't change, only local edits → skip (no template update to apply) |
| A | B | C (different lines) | **Smart merge** | Both changed on different lines → auto-merge via `git merge-file` |
| A | B | C (same lines) | **Conflict** | Both changed same lines → show conflict markers, user decides per-hunk |
| exists | — | exists | **Removed** | Was in template previously, removed upstream → suggest deletion |
| exists | — | — | **Removed (already gone)** | Treat as Unchanged (no action needed) |
| — | exists | exists | **Updated** (or Unchanged) | File is new to sync state but exists locally — compare new template vs local |

**How to determine Smart merge vs Conflict:**

Write the three versions to temporary files and run:
```bash
git merge-file -p <local-tmp> <old-template-tmp> <new-template-tmp>
```

- Exit code `0`: clean merge → **Smart merge** (use the merged output)
- Exit code `1`: conflicts → **Conflict** (output contains conflict markers)
- Exit code negative: error → treat as **Conflict** and flag to user

### 5. Show Sync Plan

Display the sync plan grouped by status. Always use this exact format:

```markdown
## Template Sync Plan

**Template:** <upstream-url> @ $UPSTREAM_BRANCH (<short-sha>)
**Local branch:** <current-branch>
**Previous sync:** <old-short-sha> (or "first sync")
**Files scanned:** <total file count>

---

### New (<count>)

Files from the template that do not exist locally.

1. `<file-path>` — <brief description of the file's purpose>
   - <detail about the file's content or role>

### Safe Update (<count>)

Files where local matches old template (no local customization) — safe to replace entirely.

1. `<file-path>` — <summary of what changed in template> (+N −N lines)
   - <specific change 1>
   - <specific change 2>

### Smart Merge (<count>)

Files where both template and local changed, but on different lines — auto-mergeable.

1. `<file-path>` — <summary of template changes> (+N −N lines)
   - Template changes: <what the template changed>
   - Local preserves: <what local customizations are kept>

### Conflict (<count>)

Files where both template and local changed the same lines — requires manual resolution.

1. `<file-path>` — <summary of conflicting changes>
   - Template wants: <what the template changed>
   - Local has: <what the local version has>
   - Conflict on lines: <line range(s)>

### Removed (<count>)

Files that were previously synced from the template but have been removed upstream.

1. `<file-path>` — <reason if detectable, e.g., "replaced by new-file.md", otherwise "removed from template">
   - <context about what replaces it or why it was removed>

### Local-Only (<count>)

Files where only the local version changed (template unchanged since last sync) — no action needed.

1. `<file-path>` — local customizations preserved, template unchanged

---

**Summary:** <N> new · <N> safe update · <N> smart merge · <N> conflict · <N> removed · <N> local-only · <N> unchanged (not shown)
```

**Formatting rules:**
- Always show all sections (New, Safe Update, Smart Merge, Conflict, Removed, Local-Only) even if a section has zero items — display "(none)" under the heading in that case
- On first sync (two-way mode), only show New, Updated, Unchanged sections (the original format) since three-way categories don't apply
- Always include the count in parentheses after each section heading
- Always use numbered lists for files (not bullets) so users can reference files by number when selecting
- Always include a change description after the `—` dash for each file
- Always include sub-bullets under each file describing the specific adjustments or details
- Unchanged and Local-Only files are NOT listed in detail — only their counts appear in the Summary line

Wait for user approval before applying changes. The user can:
- **Approve all** — apply all changes
- **Select files** — choose which files to update/merge/remove
- **Abort** — cancel the sync

For **Conflict** files specifically, the user can:
- **Accept template** — overwrite local with template version
- **Keep local** — skip the template change
- **Manual merge** — the skill writes the conflict-marked file, user resolves manually

### 6. Apply Updates

For each approved file, based on its category:

1. **New** — create the file with the template version using the Write tool
2. **Safe update** — replace the file with the new template version using the Write tool
3. **Smart merge** — write the auto-merged content (output of `git merge-file -p`) using the Write tool
4. **Conflict (accept template)** — replace with the new template version using the Write tool
5. **Conflict (manual merge)** — write the conflict-marked content using the Write tool, inform the user which files need manual resolution
6. **Removed** — delete the file locally (after user confirmation)
7. **Local-only** — no action (skip)
8. **Unchanged** — no action (skip)

### 7. Save Sync State

After applying changes, save the current sync state for future three-way comparison:

Record the current template commit hash and file list:
```
commit:$NEW_COMMIT
<file-path-1>
<file-path-2>
...
```

**Omit `exclude_set` paths** (built in Step 3) from the recorded file list, so the three-way baseline stays consistent with the exclusion. This prevents an excluded file from re-appearing as **Removed** on the next sync.

Write this to `.template-sync-state` in the project root. This file should be committed alongside the synced changes so that future syncs have a baseline for three-way comparison.

### 8. Cleanup Fetched Refs

Remove the temporary local branch we created for the fetch:
```bash
git branch -D "template/$UPSTREAM_BRANCH"
```

This prevents stale branches from accumulating and causing ambiguous ref issues in future syncs.

### 9. Post-Sync

After applying changes:
- Run `git status --short` to show what changed
- If any **Conflict (manual merge)** files were written, list them prominently and remind the user to resolve the conflict markers before committing
- Do NOT auto-commit — leave committing to the user
- Suggest: `Review the changes, then run /winka-eng-commit to commit the template sync.`

## Sync State File

The `.template-sync-state` file is the key to three-way merge. It stores:
- The template commit hash at the time of last sync (line 1)
- The complete list of template files at that point (remaining lines)

This allows future syncs to reconstruct the "old template" version of any file using `git show <old_commit>:<file-path>`, enabling three-way comparison without storing file contents.

**First sync**: No `.template-sync-state` exists → two-way comparison is used → state file is created after sync completes.

**Subsequent syncs**: `.template-sync-state` exists → three-way comparison is used → state file is updated after sync completes.

## Important Notes

- This skill enumerates **all files** from the template repository — no manifest file is needed
- The skill does NOT push to remote — only local file changes
- Do NOT auto-commit or push — leave that to the user
- Three-way merge via `git merge-file` handles most cases where both template and local changed the same file
- For true conflicts (same lines changed), the skill shows conflict markers and lets the user decide per-file
- The `.template-sync-state` file must be committed to preserve the sync baseline across sessions
- `.template-sync-exclude` (project root) lists per-project files seeded once from the template and never re-synced (default: `CLAUDE.md`, `README.md`). It is always self-excluded (never synced itself) and is auto-created with the default contents if missing. See Step 3.
- This skill is the sole mechanism for syncing template updates — downstream repos pull on demand

## Safeguards Against Fetching Wrong Commit

**Problem:** Git ref names can be ambiguous. If both a local branch and a remote-tracking branch have the same name, `git rev-parse template/$UPSTREAM_BRANCH` may resolve to the wrong one, causing the skill to use a stale local commit instead of the actual fetched template commit.

**Solution:** This skill implements four safeguards:

1. **Pre-fetch cleanup** — Delete any stale `template/$UPSTREAM_BRANCH` branches before fetching to start with a clean state
2. **Explicit commit storage** — Capture the fetched commit hash immediately after fetch into a `$NEW_COMMIT` variable, then use this variable explicitly throughout the sync (never use the ambiguous `template/$UPSTREAM_BRANCH` ref)
3. **Template structure validation** — After fetching, verify the commit contains the expected template structure (`.claude/rules/behavioral.md`) to ensure we fetched the actual template, not a local branch
4. **Post-sync cleanup** — Delete the temporary local branch after the sync completes to prevent future ambiguity

These safeguards ensure that even if stale refs or branches exist, the skill always works with the correct template commit.

## Arguments

$ARGUMENTS
