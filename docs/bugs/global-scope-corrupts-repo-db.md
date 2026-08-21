# Bug: toggling to `global` scope can corrupt the repo's local `bd` database

**Severity:** high (data-availability / local state corruption)
**Component:** scope handling — `src/bd/mod.rs`, `src/app.rs`
**Affects:** any repo whose `.beads` uses embedded Dolt, when a shared-server global DB is *not* configured

## Summary

Pressing `g` to switch the board to `global` scope runs `bd --global …` with
`BEADS_DOLT_SHARED_SERVER=1` **in the repo's working directory**. When no
shared-server global database exists, this does not fail harmlessly — it
reconfigures the repo's embedded Dolt into shared-server mode, repoints the data
root away from the populated data directory, and leaves subsequent `bd` commands
(both in the board and in a plain terminal) reporting the project database as
missing. The issues are still on disk, but `bd` can no longer find them until the
project is repaired.

## Expected behavior (per README)

> **Scope**: `g` toggles between the window's repo `.beads` and `bd --global`.
> Global requires a bd shared-server database (`BEADS_DOLT_SHARED_SERVER=1`);
> without one the board says so and **stays on repo scope**.
> — `README.md:130`

So with no shared-server DB, pressing `g` should: say so, **stay on repo scope**,
and **not mutate any local state**.

## Actual behavior

1. The board switches to `global` scope and shows an empty list (does **not**
   stay on repo scope).
2. The repo's local `bd` database becomes unreachable. `bd list` — in the board
   *and* in a fresh terminal in that repo — fails with:

   ```
   Error: failed to open database: database "<prefix>" not found on Dolt server …
   ```

   Inspecting `.beads/metadata.json` afterward shows `dolt_mode` flipped from
   `embedded` to `server`, and the served data root repointed to an
   (empty) sibling data directory, stranding the real database.

## Steps to reproduce

1. In a repo with an embedded-Dolt `.beads` and some issues, with **no** bd
   shared-server global DB configured.
2. Confirm `bd list` shows the issues.
3. Open the herdr-beads panel; press `g` to toggle to `global` scope.
4. Board shows an empty/global list.
5. Close the panel and run `bd list` in a terminal in the repo → "database not
   found". The local project is now broken.

## Root cause

Two defects combine:

### 1. The availability check is reactive, and the probe itself is destructive

`src/bd/mod.rs` sets the shared-server env for every `global` call, and never
changes the working directory:

```rust
// src/bd/mod.rs:30-50 (run)
pub fn run(scope: Scope, args: &[&str]) -> Result<String> {
    let mut cmd = Command::new(resolve_bd());
    // … PATH setup …
    if scope == Scope::Global {
        cmd.arg("--global");
        // bd's --global needs shared-server mode; opt in (harmless if unavailable).
        cmd.env("BEADS_DOLT_SHARED_SERVER", "1");   // <-- NOT harmless
    }
    cmd.args(args);
    // no cmd.current_dir(...) → inherits the pane's cwd = the repo
    …
}
```

herdr launches the pane in the repo directory, so this `bd --global` runs with
**cwd inside the repo** *and* `BEADS_DOLT_SHARED_SERVER=1`. `bd` then resolves the
project's `.beads` and (because the env asks for a shared server that doesn't yet
exist) migrates the project's embedded database into shared-server mode. The
"probe" that was meant to detect unavailability is what performs the corruption.

The code only discovers global is unavailable *after* running the command, by
string-matching the error:

```rust
// src/app.rs:81 (reload) — error branch
if self.scope == Scope::Global
    && (first.contains("shared-server") || first.contains("--global"))
{
    self.status_msg =
        "global needs a shared-server bd DB (not configured) - g = repo".into();
}
…
self.beads = Vec::new();
```

### 2. Failure does not revert to repo scope

`toggle_scope` flips scope up front and never rolls back on failure:

```rust
// src/app.rs:614
pub fn toggle_scope(&mut self) {
    self.scope = self.scope.toggled();  // committed before we know global works
    self.reload();                       // on failure, scope stays Global
}
```

So even the message contradicts reality: it says "g = repo" while the board is
parked in `global` with an empty list.

## Proposed fix

Two parts; the first is the data-safety fix and should land regardless.

1. **Isolate `global`/shared-server calls from the repo.** In `bd::run`, when
   `scope == Scope::Global`, set `cmd.current_dir(<neutral dir, e.g. $HOME>)` so
   `--global` operates purely on the global database and can never resolve or
   mutate the project's `.beads`.

2. **Make the check preventive and honor the README.** Add a read-only
   `bd::global_available()` (e.g. `bd --global status`, run from the neutral cwd,
   never mutating). Gate the toggle on it:

   ```rust
   pub fn toggle_scope(&mut self) {
       let target = self.scope.toggled();
       if target == Scope::Global && !bd::global_available() {
           self.status_msg =
               "global needs a shared-server bd DB (not configured) — staying on repo".into();
           return; // stay on repo; touch nothing
       }
       self.scope = target;
       self.reload();
   }
   ```

## Recovery (for anyone already hit)

The data is not lost — it is still in `.beads/issues.jsonl` (and the original Dolt
data dir). Repair by rebuilding the project database from the JSONL export:

```sh
bd dolt stop
bd init --from-jsonl --reinit-local --prefix <prefix> --skip-agents --skip-hooks --non-interactive
bd list   # issues restored
```

## Upstream note

Arguably `bd` itself should not silently re-provision a project's local embedded
store into shared-server mode just because `BEADS_DOLT_SHARED_SERVER=1` is set in
the environment of a `--global` invocation. Worth a companion report upstream to
`bd`; the plugin-side fix above (isolating cwd) avoids triggering it regardless.
