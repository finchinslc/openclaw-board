# Release Process

This document describes how to release new versions of OpenClaw Board.

## Overview

OpenClaw Board follows a dual-repo model:
- **openclaw-board** (this repo): Full application code, features, active development
- **openclaw-board-installer**: Minimal installation CLI (published to npm as `openclaw-board-installer`)

All releases, changelog, and version tracking happen here in the main board repo.

## Semantic Versioning

We follow [Semantic Versioning](https://semver.org/):
- **MAJOR** (1.0.0 → 2.0.0): Breaking changes, database migrations that require manual intervention
- **MINOR** (0.1.0 → 0.2.0): New features, backward compatible
- **PATCH** (0.1.0 → 0.1.1): Bug fixes, backward compatible

## Pre-Release Checklist

- [ ] All features/fixes merged to `main`
- [ ] Database migrations tested (if applicable)
- [ ] Docker build succeeds
- [ ] CHANGELOG.md updated with new version section
- [ ] README.md updated if needed
- [ ] Version bumped in `package.json`

## Release Steps

### 1. Update CHANGELOG.md

Move `[Unreleased]` section to a new version:

```markdown
## [0.2.0] - 2026-02-15

### Added
- New feature here

### Fixed
- Bug fix here
```

### 2. Bump Version

Update `package.json`:
```bash
npm version minor  # or patch/major
```

This automatically:
- Updates version in package.json
- Creates a git commit
- Creates a git tag

**Or manually:**
```json
{
  "version": "0.2.0"
}
```

### 3. Commit and Tag

```bash
git add .
git commit -m "Release v0.2.0"
git tag -a v0.2.0 -m "Version 0.2.0 - Feature summary"
git push origin main
git push origin v0.2.0
```

### 4. Create GitHub Release

1. Go to: https://github.com/finchinslc/openclaw-board/releases
2. Click **"Draft a new release"**
3. Select tag: `v0.2.0`
4. Release title: `Version 0.2.0 - Feature Summary`
5. Description: Copy from CHANGELOG.md
6. Add screenshots/GIFs if significant UI changes
7. Click **"Publish release"**

### 5. Build and Push Docker Image (Optional)

If publishing to Docker Hub:
```bash
docker build -t finchinslc/openclaw-board:0.2.0 .
docker tag finchinslc/openclaw-board:0.2.0 finchinslc/openclaw-board:latest
docker push finchinslc/openclaw-board:0.2.0
docker push finchinslc/openclaw-board:latest
```

### 6. Update Installer (If Needed)

The installer repo rarely needs updates. Only update if:
- Installation process changes
- New environment variables required
- CLI commands change

The installer already pulls from this repo, so new features are automatically available.

### 7. Announce

Post announcements in:
- OpenClaw Discord (#showcase or appropriate channel)
- Twitter/X with #OpenClaw hashtag
- Reddit (if significant)
- Personal channels

## Hotfix Process

For urgent bug fixes:

1. Create hotfix branch from tagged release:
   ```bash
   git checkout -b hotfix-0.2.1 v0.2.0
   ```

2. Fix bug, update CHANGELOG (add `[0.2.1]` section)

3. Bump to patch version:
   ```bash
   npm version patch
   ```

4. Merge back to main:
   ```bash
   git checkout main
   git merge hotfix-0.2.1
   git push origin main
   git push --tags
   ```

5. Create GitHub release for hotfix

## Database Migrations

If a release includes database schema changes:

1. Document migration steps in CHANGELOG
2. Test migration on a copy of production data
3. Provide rollback instructions
4. Consider it a MAJOR version if breaking

**Example:**
```markdown
## [2.0.0] - 2026-03-01

### Breaking Changes
- Database schema updated. Run `npx prisma migrate deploy` before starting.
- Backup your database before upgrading.

### Migration Steps
1. Stop the board: `docker compose down`
2. Backup: `pg_dump -U postgres openclaw_board > backup.sql`
3. Pull latest: `git pull origin main`
4. Migrate: `npx prisma migrate deploy`
5. Restart: `docker compose up -d`
```

## Post-Release

- [ ] Verify Docker image works
- [ ] Test fresh installation via installer
- [ ] Monitor GitHub issues for problems
- [ ] Update docs if needed

## Version History

See [CHANGELOG.md](./CHANGELOG.md) for complete version history.

## Questions?

If unsure about version numbering:
- **Breaking change / DB migration?** → MAJOR
- **New feature?** → MINOR
- **Bug fix only?** → PATCH

When in doubt, be conservative (smaller bump).
