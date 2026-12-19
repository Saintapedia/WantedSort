# Changelog

## 1.0.3 — 2026-12-18

### Fixes

- MediaWiki 1.47 compatibility: only call the deprecated `Database::getCacheSetOptions()` on cores older than 1.47 (it is a no-op there)
- PHP 8.4: pass the `$escape` argument to `fputcsv()` explicitly (same value as the old default, so the CSV output is unchanged)

### Changed

- Special:Version links to [Extension:WantedSort](https://www.mediawiki.org/wiki/Extension:WantedSort) on mediawiki.org instead of the GitHub repository
- Tested on MediaWiki 1.43 and 1.47

### Install pin

```bash
git clone --branch v1.0.3 --depth 1 \
  https://github.com/Saintapedia/WantedSort.git WantedSort
```

## 1.0.2 — 2026-08-14

### Fixes

- `DumpWantedSort --namespace`: non-integer input (e.g. `--namespace Category`) now exits with a clear error instead of silently querying NS_MAIN
- `DumpWantedSort --limit`: same `ctype_digit` guard; non-integer input now gives a clear error

### Install pin

```bash
git clone --branch v1.0.2 --depth 1 \
  https://github.com/Saintapedia/WantedSort.git WantedSort
```

## 1.0.1 — 2026-08-14

### Security (from 1.0.0 post-release)

- CSV formula-injection hardening (`WantedSortCsv::formulaSafe`)
- Web export rate limit via `pingLimiter('wantedsort-export')` / `$wgRateLimits['wantedsort-export']`

### Features

- **CLI:** `maintenance/DumpWantedSort.php` (`csv` / `tsv` / `wiki`)

### Fixes / cleanup

- Namespace labels use **content language** consistently (form, table, CSV, CLI)
- Shared `WantedSortQuery` (special page + dump; one GROUP BY implementation)
- Shared `WantedSortCsv` helpers
- `getLimitOptions()` / `LIMIT_OPTIONS`; remove unused `MAX_LIMIT`
- Align CLI CSV main-namespace label with web export (`blanknamespace`)

### Install pin

```bash
git clone --branch v1.0.1 --depth 1 \
  https://github.com/Saintapedia/WantedSort.git WantedSort
```

## 1.0.0 — 2026-08-13

Final stable feature release (filter/sort/pagination, login-gated CSV export, cache, miser caps, default namespace). Prefer **v1.0.2** for all fixes.
