# Upstream sync

The [Upstream Sync workflow](../.github/workflows/upstream-sync.yml) refreshes the WordPress and Gutenberg version indexes every Monday at 04:17 UTC. You can also run it manually from GitHub Actions or send an `upstream-release` repository dispatch event.

The workflow uses the built-in GitHub token to open or update a pull request from `chore/upstream-indices` when the JSON files change. It requires no AI provider key. Contributors review the release changes and update affected skills separately.

## Run locally

From the repository root, run these commands to refresh and inspect the indexes.

```sh
node shared/scripts/update-upstream-indices.mjs
git diff -- shared/references/
```

The script writes `wordpress-core-versions.json`, `gutenberg-releases.json`, and `wp-gutenberg-version-map.json` in `shared/references/`. If the mapping file reports `table-not-found`, check the [WordPress version guide](https://developer.wordpress.org/block-editor/contributors/versions-in-wordpress/) before drawing conclusions from the empty list.

## Validation

- Check whether the releases affect block, theme, or plugin workflows before updating skill instructions or evaluation scenarios.
- Run `node eval/harness/run.mjs`.
- Optionally validate each changed skill with `skills-ref validate skills/<skill-name>`.

## Canonical sources

The automation should prefer canonical sources and avoid scraping where possible.

- WordPress core releases and API endpoints (official WordPress APIs)
- Gutenberg releases (GitHub releases)
- WordPress developer docs (used for the WP↔Gutenberg mapping when no API exists)

