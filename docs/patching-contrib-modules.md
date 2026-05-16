# Patching composer-managed Drupal contrib modules

This document describes the workflow for producing a durable patch against a Drupal contrib module that was installed by Composer. The patch is delivered via [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches) and re-applied automatically on every `composer install`. The component-instance naming patch for Canvas (`patches/canvas-3527952-name-component-instances.patch`) is the worked example throughout, but the workflow generalizes to any contrib module installed by Composer.

The intent is to support both the original production of this patch and its eventual regeneration against a newer Canvas release. The companion `architecture.md` describes the code the patch contains.

## Why a non-standard workflow

The natural instinct — "edit the module, `git diff > patch`, done" — does not work in this setup, for two reasons.

**Composer-managed contrib modules are gitignored at the project level.** In a project scaffolded from `drupal/recommended-project` or similar, `/web/modules/contrib/` is excluded from version control. The project repository tracks the dependency declaration in `composer.json`; the module's files are restored on every `composer install`. As a result, `git diff` against the project repository never reports changes inside the module — they fall in the gitignored region.

**Drupal contrib modules distributed via Packagist do not ship with their own `.git` directory.** The tarball Composer extracts contains source files only. So `git diff HEAD` *inside* the module directory has no `HEAD` to diff against — there is no repository there.

Both problems are solved by initializing a temporary, local-only git repository *inside* the vendored module. The first commit is the pristine tarball-as-shipped; each subsequent commit represents one phase of development; the patch is the diff from the first commit to the final commit. The repository exists only on the developer's machine and is disposable.

## The workflow

### 1. Initialize a local git repo inside the vendored module

After `composer install` has placed the module on disk:

```bash
cd web/modules/contrib/canvas
git init -b main
git config user.email "you@example.com"
git config user.name  "Your Name"
```

The branch name is local-only and not pushed anywhere. The user identity is set per-repo so this disposable history does not inherit a global identity that could later confuse audit trails on the *project* repository.

The module's own `.gitignore` is reused as-is. For Canvas 1.3.2 it already excludes `node_modules/` and explicitly un-ignores `ui/dist/` (which the published tarball ships with). No additional `.gitignore` rules are required.

### 2. Commit the pristine baseline

```bash
git add -A
git commit -m "Pristine drupal/canvas 1.3.2 baseline"
```

This commit's SHA is the patch base for every subsequent `git diff`. Note it — `git log --oneline` will show it from now on, but reference it explicitly in scripts and documentation.

### 3. Develop in phases, one commit per phase

The implementation is broken into phases matching the architecture (read path, write path, UI input, bundle rebuild) and each phase is committed separately on the local `main` branch. Concretely, for this patch:

```
6a7955c Phase 4: Rebuild ui/dist with the Phase 1–3 changes baked in
2387db1 Phase 3: UI input — Layer name field above the component prop form
3a2d1f3 Phase 2: Write path — setComponentName reducer + autosave plumbing
a2612d0 Phase 1: Read path — honor optional instance name in getDisplayNameForNode
b0a1513 Pristine drupal/canvas 1.3.2 baseline (vendored snapshot)
```

Phase commits serve two purposes. Each phase is an independent verification boundary — type-check and tests run against the working tree after each commit, so a regression is attributed to the phase that introduced it. And each phase is a revert point, in case a later phase needs to be reworked without losing earlier progress.

### 4. Run type-check and tests at every phase boundary

Inside the module's `ui/` directory:

```bash
npm run type-check    # tsc --noEmit --pretty
npm test              # vitest run
```

Both should report clean before the phase is committed. Failures in unrelated tests indicate that the phase has introduced a regression, not the test itself. For the current patch the baseline is 338 passing tests; the post-patch state is 355 (17 added across two new test files, zero regressions).

### 5. Build the production bundle

The patch must include the rebuilt `ui/dist/assets/index.js` so that `composer install` is sufficient to get a working feature — consumers should not be required to run an `npm` build chain in production.

```bash
cd web/modules/contrib/canvas
npm install --workspaces --include-workspace-root
cd ui
npm run build
```

`npm run build` for Canvas runs the full pipeline: `tsc --noEmit`, `vite build`, then the Astro hydration build under `packages/astro-hydration/`. The workspace install at the project root is required because the Astro build depends on tools (`tsdown`, `astro`) that live in a sibling workspace; an `npm install` inside `ui/` alone leaves those bins missing.

Commit the rebuilt bundle as the final phase. Verify the bundle contains the expected changes:

```bash
grep -c "Layer name" ui/dist/assets/index.js                     # expect 1
grep -c "setComponentName" ui/dist/assets/index.js               # expect 1
grep -c "canvas-component-instance-name" ui/dist/assets/index.js # expect 1
```

### 6. Generate the patch

From inside the module directory:

```bash
git diff <pristine-sha>..HEAD \
  -- ':!packages/astro-hydration/dist' \
  > /absolute/path/to/project/patches/canvas-<issue>-<short-name>.patch
```

The output path is the project's `patches/` directory, not the module's. Use an absolute path; the relative path from inside the module is awkward.

The exclusion `':!packages/astro-hydration/dist'` is important. The Astro build writes a generated hydration UID into `packages/astro-hydration/dist/index.html` that differs on every rebuild; including this hunk in the patch would make the patch fail to apply against any subsequent rebuild of the same Canvas source. The hunk has no functional content related to the patched feature.

### 7. Add the patch to composer.json

Under `extra.patches.drupal/canvas`:

```json
"extra": {
    "patches": {
        "drupal/canvas": {
            "Allow Content Creator to name component instances - https://www.drupal.org/project/canvas/issues/3527952": "patches/canvas-3527952-name-component-instances.patch"
        }
    }
}
```

The key is a human-readable description; convention is `<short summary> - <issue URL>` so that an `ls`-style listing of patches in `composer-patches`' output is informative. The value is the path to the patch file relative to the project root.

Refresh the `composer.lock` content-hash without changing any installed package:

```bash
ddev composer update --lock
```

This is required because `composer.lock` includes a hash of `composer.json`'s contents; without the refresh, `composer install` warns that the lock is out of date.

### 8. Verify the patch

Two verifications are appropriate. The first is fast and strict; the second exercises the production code path.

**`git apply --check`** simulates patch application against the pristine baseline. Use a temporary verification branch off the pristine commit:

```bash
git checkout -b verify-patch <pristine-sha>
git apply --check /absolute/path/to/patches/canvas-<issue>-<name>.patch
```

A clean exit means the patch will apply against the unmodified module. Switch back to `main` and delete the temporary branch when done.

**Real composer install** is the higher-fidelity verification: it runs the actual `patch(1)` tool that production deployments use, after Composer reinstalls the module from Packagist.

```bash
ddev composer install
```

Expected output includes a line:

```
  - Applying patches for drupal/canvas
    patches/canvas-3527952-name-component-instances.patch (Allow Content Creator to name component instances - https://www.drupal.org/project/canvas/issues/3527952)
```

**Important:** `composer install` reinstalls the patched module, deleting `web/modules/contrib/canvas/` (and the local git repo inside it) before re-extracting the tarball. Back up the local `.git` first so the development history is not lost:

```bash
mkdir -p .canvas-patch-dev-backup
tar -czf .canvas-patch-dev-backup/canvas-git-history.tgz \
    -C web/modules/contrib/canvas .git
```

After the verification finishes, restore the local git repo:

```bash
tar -xzf .canvas-patch-dev-backup/canvas-git-history.tgz \
    -C web/modules/contrib/canvas/
```

Add `.canvas-patch-dev-backup/` to the project's `.gitignore`.

### 9. Document the patch

Patches accumulate technical debt. Each patch should have a corresponding entry in a patch inventory (`DOC/core-patches.md` in this project), documenting:

- The patch file path and the upstream issue URL.
- Date added and the affected module version.
- The symptom without the patch.
- What the patch does, in two or three sentences.
- A precise "Remove when" condition — the upstream resolution that would let the patch be deleted.

For a patch whose contents include a rebuilt bundle pinned to a specific module version (as this one does), the inventory should also describe the regeneration workflow, since the next module release will require a new bundle. See `DOC/core-patches.md` entry on this patch for an example.

## Regenerating the patch for a new Canvas release

Most of the patch's body — the rebuilt `ui/dist/assets/index.js` — is keyed to a specific Canvas version. Any new Canvas release ships a different built bundle, and the patch will fail to apply against it. The source-side changes (in `ui/src/`) are smaller and usually re-applyable, but conflicts are possible if upstream has refactored the touched files.

The regeneration workflow:

1. Remove the patch entry from `composer.json`. Delete the patch file from `patches/`. Run `composer install` to get a clean install of the new Canvas version.
2. `cd` into `web/modules/contrib/canvas`. Run `git init -b main`, commit the new pristine baseline.
3. Re-apply the conceptual changes from the previous patch. Either re-do the edits from memory (the changes are small enough that this is feasible — see `architecture.md`) or use the previous patch as a guide: `git apply --3way ../../../../patches/canvas-<old>.patch` will attempt to apply the old patch with three-way merge fallback; conflicts must be resolved by hand.
4. Re-run type-check, tests, and the production build. Confirm the new bundle contains the expected strings.
5. Regenerate the patch with `git diff` and the Astro exclusion, as in step 6 above.
6. Re-add the entry to `composer.json` with an updated description if the issue or version changed.
7. Verify via `git apply --check` and `composer install`, as in step 8.
8. Update the patch inventory entry with the new module version and the date.

The source-side changes for this patch span only six files and approximately 270 source lines; the rebuilt bundle is the bulk of the diff. Expect the regeneration to be straightforward in the absence of upstream refactoring.

## What goes in the local git repository, and what does not

The module's own `.gitignore` (preserved as shipped) determines what is tracked. For Canvas 1.3.2, the tracked set includes:

- All source under `ui/src/` and `packages/`.
- The built bundle `ui/dist/`, which is un-ignored by an explicit negation in the module's `.gitignore`.
- Configuration, documentation, and YAML.

It excludes:

- `node_modules/` at any depth.
- Test output (`/test-results/`, `/playwright-report/`).
- The Astro intermediates outside the published `dist/`.

Build outputs that *are* tracked (i.e., `ui/dist/`) are committed because the published tarball ships them. Build outputs that are *not* tracked (i.e., `node_modules/`) are excluded because they are deterministically restorable from `package-lock.json`. The patch carries the former, not the latter.

## Summary

The workflow can be reduced to:

1. `git init` inside the vendored module; commit the pristine baseline.
2. Develop in phases, one commit each, with type-check and tests run at each boundary.
3. Rebuild the production bundle; commit it as the final phase.
4. `git diff <pristine-sha>..HEAD -- ':!<non-deterministic-paths>' > patches/<name>.patch`.
5. Add the entry to `composer.json` under `extra.patches.<package>` and refresh `composer.lock`.
6. Verify with `git apply --check` and `composer install`.
7. Document the patch and its "remove when" condition in the project's patch inventory.

The local git repository inside the module is local-only, not pushed anywhere, and disposable. It exists solely to make the patch reproducible from a clean baseline. It is backed up before `composer install` only because composer-patches reinstalls the module, which deletes the in-module directory tree.

---

_Last updated: 2026-05-14_
