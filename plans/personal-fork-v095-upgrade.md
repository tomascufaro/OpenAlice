# Personal fork upgrade to v0.95.0

**Status:** In progress. The upgrade target is upstream `v0.95.0` (`1fc28526`). The current fork was inspected at `97466ead`.

Use the existing `personal/openalice` branch and preserve its Git history. The
upgrade carries forward on-demand Reddit research as the only fork feature.

References: [Local runtime](../docs/local-runtime.md), [Data locations](../docs/data-locations.md), and the [upstream release](https://github.com/TraderAlice/OpenAlice/releases/tag/v0.95.0). Use the target tag's migration inventory to verify startup.

## Execution and verification

- [x] Check the current branch, working diff, and target tag. Upstream and the fork both changed the RSS collector, archive, CLI wiring, and startup. The two uncommitted Reddit feed definitions are in scope.
- [ ] Record the pre-upgrade state, then integrate the pinned tag locally into `personal/openalice` with the Reddit port on top of the upstream tree. Preserve unrelated local files.
- [ ] Carry forward `refreshRedditSignals`, `redditSignals`, and `alice rss refresh-reddit`. Check that periodic collection skips Reddit even if a saved feed is enabled, explicit refresh reports per-feed failures, and the query can filter the resulting archive by subreddit and ticker. Verify both tools appear in the running instance.
- [ ] Run type checks, the project test suite, and a browser smoke with an isolated `OPENALICE_HOME`. The daily home migration is a separate cutover.
