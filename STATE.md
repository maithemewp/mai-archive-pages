# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

1.4.6 is released: the shared PHP guard (`php-guard.php`), plus the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (31 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored.

## Next

Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke: a local Herd site symlinks this plugin. Homepage and a category archive return 200 with no new Mai or PUC lines in its `debug.log`.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- No test suite and no npm build. PHPStan is the only automated check besides the guard.
- The baseline holds real return-type bugs worth a look someday, such as `has_string()` declared `string` but returning bool, and `get_create_new_archive_page_url()` declared `void` but returning a string.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
