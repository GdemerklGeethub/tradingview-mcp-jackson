# 🔄 Synchronization Guide

## Overview

This fork includes automatic synchronization with the upstream repository (`LewisWJackson/tradingview-mcp-jackson`). This ensures your fork stays up-to-date with improvements and bug fixes.

## Automatic Synchronization

### How It Works

1. **Daily Sync** - GitHub Actions automatically checks for upstream updates daily at 00:00 UTC
2. **Branch Management**:
   - `main` branch receives upstream updates
   - `sync/from-upstream` branch is the staging area for sync operations
   - Your feature branches remain untouched

3. **Update Detection** - The workflow only creates PRs if there are new commits upstream

### The Sync Workflow

File: `.github/workflows/sync-upstream.yml`

```
Daily Check (00:00 UTC)
    ↓
Check if upstream has new commits
    ↓
If yes:
  - Merge into main
  - Update sync/from-upstream
  - Push changes
    ↓
If no:
  - Skip (nothing new)
```

## Manual Synchronization

### Option 1: Trigger Workflow (Recommended)

1. Go to GitHub: https://github.com/GdemerklGeethub/tradingview-mcp-jackson
2. Click **"Actions"** tab
3. Select **"Sync with Upstream"** workflow
4. Click **"Run workflow"** → **"Run workflow"**
5. Wait for completion

### Option 2: Command Line

```bash
# Set up upstream remote (one time)
git remote add upstream https://github.com/LewisWJackson/tradingview-mcp-jackson.git

# Fetch upstream changes
git fetch upstream

# Update your main branch
git checkout main
git merge upstream/main
git push origin main

# Update sync branch
git checkout sync/from-upstream
git merge upstream/main
git push origin sync/from-upstream
```

### Option 3: Rebase Instead of Merge

If you prefer linear history:

```bash
git fetch upstream
git checkout main
git rebase upstream/main
git push origin main --force-with-lease
```

## Managing Conflicts

If upstream changes conflict with your local changes:

### Via GitHub Actions

1. The sync workflow will fail and create a PR
2. Review the conflict in the PR
3. Manually resolve conflicts
4. Commit and push the resolution

### Via Command Line

```bash
# Fetch and attempt merge
git fetch upstream
git checkout main
git merge upstream/main

# If conflicts occur, resolve them:
# 1. Edit conflicted files
# 2. Remove conflict markers
# 3. Keep your changes or theirs

git add .
git commit -m "Resolve merge conflicts with upstream"
git push origin main
```

## Branch Strategy

```
upstream/main
    ↓ (sync daily)
main (YOUR fork)
    ↓
├── feature/your-feature
├── bugfix/something
└── setup/config
    ↓
sync/from-upstream (staging for sync)
```

### Best Practices

1. **Keep main clean** - Only merge from upstream
2. **Feature branches from main** - Always branch from main
3. **Don't commit to sync/from-upstream** - Let the workflow manage it
4. **Test after sync** - Run tests after merging upstream

```bash
# Good: Feature from main
git checkout main
git pull origin main
git checkout -b feature/my-feature
# ... make changes ...

# Bad: Feature from sync branch
git checkout sync/from-upstream  # Don't do this!
git checkout -b feature/my-feature
```

## Checking for Updates

### View Upstream Status

```bash
# Check commits ahead/behind
git fetch upstream
git rev-list --count origin/main..upstream/main  # commits behind
git rev-list --count upstream/main..origin/main  # commits ahead

# See what changed
git log origin/main..upstream/main --oneline
```

### GitHub Interface

1. Go to your fork: https://github.com/GdemerklGeethub/tradingview-mcp-jackson
2. Click **"Sync fork"** button (if it appears)
3. Review upstream changes
4. Click **"Update branch"**

## Contributing Back

If you want to contribute your changes back to upstream:

### Step 1: Create Feature Branch

```bash
git checkout main
git pull origin main  # Get latest (including upstream)
git checkout -b feature/my-improvement
```

### Step 2: Make Changes

```bash
# ... edit files ...
git add .
git commit -m "feat: add my improvement"
git push origin feature/my-improvement
```

### Step 3: Create Pull Request

1. Go to upstream: https://github.com/LewisWJackson/tradingview-mcp-jackson
2. Click **"Pull requests"**
3. Click **"New pull request"**
4. Select **"compare across forks"**
5. Set:
   - Base: `LewisWJackson/tradingview-mcp-jackson` main
   - Compare: `GdemerklGeethub/tradingview-mcp-jackson` feature/my-improvement
6. Add description and create PR

### Step 4: Review & Merge

- Wait for maintainer review
- Address any feedback
- Merge will be done by maintainer
- Your sync workflow will pull the merged code

## Sync Workflow Log

Check recent sync operations:

1. Go to **Actions** tab
2. Click **Sync with Upstream**
3. View run history and logs

Look for:
- ✅ "has_updates=true" → Upstream had new code
- ✅ "has_updates=false" → Already up to date
- ❌ Failure → Check logs for conflict info

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Sync workflow fails | Review logs in Actions tab, resolve conflicts manually |
| Can't push after merge | Use `git push origin main --force-with-lease` |
| Wrong branch synced | Verify `.github/workflows/sync-upstream.yml` branch names |
| Upstream private | Use HTTPS URL if SSH fails |
| Too many conflicts | Consider rebasing: `git rebase upstream/main` |

## References

- [GitHub Sync Fork Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)
- [Git Remote Management](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- [GitHub Actions Workflows](https://docs.github.com/en/actions/using-workflows)

## Schedule

- **Daily Sync**: 00:00 UTC (automatically)
- **Manual Trigger**: Anytime (GitHub Actions → Run workflow)
- **Local Update**: Whenever you want (`git fetch upstream && git merge`)

---

**Last Updated**: 2025-01-15
**Branch**: sync/from-upstream
