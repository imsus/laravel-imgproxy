# Implementation

How `/implement-spec` runs parallel work on this machine and repo.

## Parallel limit

**Max implementer subagents at once**: 1. Measured on 8 CPU cores and 16 GB memory; each implementer runs Pest and PHPStan (about 1 GB). The machine could take more, but this repo does not use worktrees, so implementers run one after another in this checkout.

## Worktrees

**Created by**: none. Work happens in this checkout (`~/personal/laravel-imgproxy/main`) on a feature branch.

**Prepare the checkout with**: `composer install` and `pnpm install`, once.

**Remove with**: nothing to remove; delete the feature branch after its PR merges.
