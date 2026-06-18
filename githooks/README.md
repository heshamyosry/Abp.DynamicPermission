# Git hooks (shared)

These hooks are committed to the repo and activated via `core.hooksPath` so the
whole team gets the same gates (unlike `.git/hooks`, which is per-clone and not
version-controlled).

## One-time setup (every clone)

```bash
git config core.hooksPath githooks
```

> Tip: run this once after cloning. CI agents do a fresh checkout without this
> config, so the hooks never run in the pipeline — they only protect local pushes.

## Hooks

### `pre-push` — full-solution build gate

Auto-detects the root `.sln` and runs `dotnet build <solution> -c Release` before
every push, **aborting the push if it fails**. This is the gate that would have
stopped broken code (a file referencing a deleted type) from reaching a release
branch.

- Builds the **full solution — no shortcuts**.
- It is a *local, advisory* gate — bypassable with `git push --no-verify` or
  `SKIP_BUILD_HOOK=1 git push`. The authoritative gate is server-side (Azure
  DevOps branch policy); this just gives fast feedback before the round-trip.
- Override the build configuration with `HOOK_BUILD_CONFIG=Debug` for a faster
  (but less CI-faithful) check.

This identical hook is installed across all Medverse .NET repos.
