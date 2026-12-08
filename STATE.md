# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.4.5 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (31 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-archive-pages` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-archive-pages check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke: a local Herd site symlinks this plugin. Homepage and a category archive return 200 with no new Mai or PUC lines in its `debug.log`.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- No test suite and no npm build. PHPStan is the only automated check besides the guard.
- The baseline holds real return-type bugs worth a look someday, such as `has_string()` declared `string` but returning bool, and `get_create_new_archive_page_url()` declared `void` but returning a string.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
