# bulwark-webmail-assets

Unofficial builds of [Bulwark Webmail](https://github.com/bulwarkmail/webmail), licensed under AGPL-3.0.
No source modifications. Each release links to the exact upstream tag and commit it was built from.

Automated pre-built [Bulwark Webmail](https://github.com/bulwarkmail/webmail) archives and SHA-256 checksums for deployment on FreeBSD instances.

## How It Works

- The GitHub Actions workflow (`.github/workflows/check-and-build.yml`) checks for new releases/tags in `bulwarkmail/webmail` on a schedule and supports manual dispatch (`workflow_dispatch`).
- When a new version is detected, it checks out that tag, runs the `npm` build on a Linux runner, and packages the build archive along with a `.sha256` checksum file into a GitHub Release.
- `node_modules` is intentionally excluded from the archive so native dependencies (such as `sharp` against `libvips`) are built natively on the target FreeBSD host.

## FreeBSD Deployment Flow

1. Download the release archive (`bulwark-webmail-<version>.tar.gz`) and its `.sha256` checksum from **Releases**.
2. Verify the SHA-256 checksum before extracting.
3. Extract into the target web directory while preserving local `.env.local` and `data/` state, ensure `www:www` ownership, install/compile native dependencies under `www` (`HOME=/tmp npm install --ignore-scripts=false`), and restart the active PM2 process (`bulwark-webmail`).
