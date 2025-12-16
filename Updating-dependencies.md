## Updating dependencies

As **ugnext** makes extensive use of third-party packages, you may occasionally need to update dependencies for security patches, bug fixes, or new functionality.

### 1) Check what’s outdated

From the project root, run:

```bash 
bun outdated
```

This prints a table of packages ugnext depends on that have newer versions available. You’ll typically see two “newer version” columns:

- **Update**: the version Bun will select if you run `bun update` (usually constrained by the version ranges in `package.json`, e.g. `^1.2.3`).
- **Latest**: the newest version published upstream (may be outside your allowed range and may include breaking changes).

### 2) Decide the type of update

Typically:

- **Patch/minor updates** (e.g. `1.2.3 → 1.2.4` or `1.2.3 → 1.3.0`) are lower risk and are usually safe to apply routinely.
- **Major updates** (e.g. `1.x → 2.x`) can include breaking changes and should be handled intentionally:
  - read the upstream changelog / release notes,
  - update code where needed,
  - expect to adjust configuration and tests.

### 3) Apply updates

#### A. Update within existing version ranges (recommended default)

This updates dependencies to the newest versions allowed by the existing ranges in `package.json`:

```bash 
bun update
```

This will update `bun.lock` accordingly.

#### B. Update specific packages

If you want to update only one (or a few) packages:

```bash 
bun update <package-name>
```

You can list multiple packages as well:

```bash 
bun update <package-a> <package-b>
```

#### C. Adopt a newer major (or otherwise out-of-range) version

If `bun outdated` shows a **Latest** that you want to adopt but it is outside the current semver range, you generally need to update the version range in `package.json` first, then update the lockfile:

1. Edit `package.json` to allow the desired version (for example, change `^1.2.3` to `^2.0.0`).
2. Run:

   ```bash
   bun update <package-name>
   ```

### 4) Verify the update

After updating dependencies, verify the project still builds and tests pass:

```bash 
bun install --frozen-lockfile
bun run build
```

### 5) Commit and open a PR

Include both files in your commit:

- `package.json` (if version ranges changed)
- `bun.lock`

In your PR description, call out:

- which dependencies were updated (especially majors),
- any code/config changes required,

### Troubleshooting / tips

- **Keep updates small**: smaller PRs are easier to review and bisect if something breaks.
- **Prefer “Update” first**: start with what `bun update` can safely take within existing ranges; evaluate “Latest” upgrades separately.
- **If CI fails unexpectedly**: re-run locally, check changelogs for breaking changes, and confirm no accidental lockfile drift (use `bun install --frozen-lockfile` to validate).
