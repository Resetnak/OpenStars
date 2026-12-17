# Changelog

## 1.0.2 (2026-12-18)

- An empty or shifted traffic answer no longer zeroes stored days. Days GitHub leaves out count
  as zero only from the first day it returned, and days outside the 14-day window are never
  written. Before, one empty answer zeroed the oldest day for good, and so did a run that
  crossed midnight UTC.
- One unreadable `traffic.json` no longer stops every repository: that repository is skipped
  and reported, the others are saved.
- Release download counts include every release, not only the newest 100.
- The `views_14d`, `clones_14d` and `stars` outputs are empty when the first tracked repository
  failed, instead of carrying another repository's numbers.

## 1.0.1 (2026-09-07)

- Marketplace name is now "OpenStars Traffic History"; `openstars` alone collides with an existing GitHub organization. The `uses:` path is unchanged.
- `scripts/seed.mjs`: seed the data branch from a CSV in the OpenStars/RepoMeter format.

## 1.0.0 (2026-09-06)

- Daily collection of views, clones, referrers, popular paths and repository metadata.
- Optional release asset download counts (`releases: true`).
- Orphan data branch with `traffic.json`, `traffic.csv`, `badge.svg`, `sparkline.svg` and a generated report.
- Multi-repository tracking from a single workflow.
- Idempotent merges: GitHub's revisions are applied, unchanged data produces no commit.
- Zero runtime dependencies.
