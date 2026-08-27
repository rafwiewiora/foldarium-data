# Foldarium data releases

Versioned public data and preserved research artifacts used by
[Foldarium](https://github.com/rafwiewiora/foldarium).

The application repository intentionally tracks the production code rather
than historical prototypes and bulk molecular files. This repository provides
immutable releases for users who need those datasets.

## Legacy public data v1

The [`legacy-public-v1`](https://github.com/rafwiewiora/foldarium-data/releases/tag/legacy-public-v1)
release preserves 1,504 files that were previously tracked by Foldarium:

- the legacy static/SQLite app and full-size quiz manifests;
- CAMEO training-similarity demo structures;
- Runs-n-Poses benchmark demo structures;
- the crystal-aligned Runs-n-Poses research export.

Download and verify:

```bash
curl -LO https://github.com/rafwiewiora/foldarium-data/releases/download/legacy-public-v1/foldarium-legacy-public-v1.tar.gz
echo "b58bc1c0fd297c1a46fe85b7c28eedc19f1b93a8ec51ab189763d10e681f5484  foldarium-legacy-public-v1.tar.gz" | shasum -a 256 -c -
tar -xzf foldarium-legacy-public-v1.tar.gz
cd foldarium-legacy-public-v1
shasum -a 256 -c MANIFEST.sha256
```

## Licensing

This repository does not apply one blanket license to upstream structures,
metadata, or prediction outputs. See [DATA_TERMS.md](DATA_TERMS.md) and each
release's provenance document before redistribution or scientific use.
