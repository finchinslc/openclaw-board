# Dual-Repo Release Model

## Architecture

OpenClaw Board uses a dual-repo model optimized for ease of development and distribution:

### Board Repo (this repo: `openclaw-board`)
- **Purpose:** Active development, features, bug fixes
- **Contains:** Full application code, Docker setup, database schema, documentation
- **Releases:** Version tags, GitHub releases, CHANGELOG
- **Users:** Pull directly from this repo (git clone or Docker)

### Installer Repo (`openclaw-board-installer`)
- **Purpose:** Installation automation, user onboarding
- **Contains:** Minimal CLI tool for setup/management
- **Published:** npm package (`openclaw-board-installer`) for `npx` usage
- **Updates:** Rarely (only when install logic changes)
- **Distribution:** `npx openclaw-board-installer`

## Why This Model?

**Benefits:**
- ✅ Iterate on features without republishing installer to npm
- ✅ Clear separation: install logic vs application code
- ✅ Users always get latest features from board repo
- ✅ Installer stays stable and lightweight
- ✅ Version control where it matters (features, not install scripts)
- ✅ Easy to test: clone repo directly vs full install flow

**Trade-offs:**
- Two repos to manage (but installer rarely changes)
- Users need git + Node.js + Docker (acceptable for dev tool)

## Workflow

### For Feature Development (Most Common)

1. **Develop in board repo** (`~/openclaw-board`)
   ```bash
   # Make changes
   git add .
   git commit -m "Add new feature"
   ```

2. **Update CHANGELOG.md** with changes

3. **Release when ready** (see [RELEASE.md](./RELEASE.md))
   ```bash
   npm version minor
   git push origin main --tags
   # Create GitHub release
   ```

4. **Installer automatically pulls latest** — no action needed!

### For Installer Changes (Rare)

Only update installer repo when:
- Install process changes (new dependencies, setup steps)
- CLI commands change (add/remove commands)
- Bug in installation logic
- Need to update which branch/tag installer pulls

**Example installer changes:**
- Adding new environment variables to setup
- Changing Docker Compose config during install
- Adding new CLI commands (status, logs, etc.)

**Process:**
```bash
cd ~/openclaw-board-installer
# Make changes
npm version patch
npm publish
git push origin main --tags
```

## User Installation Flow

1. User runs: `npx openclaw-board-installer`
2. Installer checks prerequisites (Node.js, Docker, Git)
3. Installer clones this board repo
4. Installer sets up database, environment, Docker
5. Installer starts board via Docker Compose
6. User accesses board at `http://localhost:3000`

## Current State

**Board Repo:** ✅ Set up with CHANGELOG, versioning, release docs

**Installer Repo:** Already exists separately at `~/openclaw-board-installer`
- Published to npm as `openclaw-board-installer`
- Users install via: `npx openclaw-board-installer`
- Pulls from this board repo

## Release Coordination

### When to Release Board Only
- New features (boards views, task management, UI)
- Bug fixes
- Performance improvements
- Documentation updates

**Action:** Release board, installer automatically uses new version

### When to Release Both
- Installation process changes
- New environment requirements
- CLI command changes

**Action:**
1. Release board first
2. Update installer to reference new board version (if pinning)
3. Publish installer to npm

## Next Steps

1. ✅ Board repo ready to release (this is done)
2. 🔲 Create v0.1.0 GitHub release when ready
3. 🔲 Verify installer still works with current board state
4. 🔲 Test full install flow from scratch

## Questions?

See:
- [RELEASE.md](./RELEASE.md) — How to create releases
- [CHANGELOG.md](./CHANGELOG.md) — Version history
- [README.md](./README.md) — User-facing docs
