# Cloudflare migration workflows

These four workflows run manually in **Fresh-Teacher/remix-of-class-compass-library-69 → Actions**. They do not run on push, deploy the app, or delete objects. Uploads preserve existing objects unless you explicitly select **overwrite**.

## Required GitHub setup

In that repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- `R2_ACCOUNT_ID`: your Cloudflare account ID.
- `R2_ACCESS_KEY_ID`: the access key ID for your R2 S3 API token.
- `R2_SECRET_ACCESS_KEY`: the matching secret access key.

Use a matching key pair authorized for all three existing buckets: `fresh-documents`, `thumbnails`, and `fresh-music`. These are GitHub Actions secrets, not Lovable app secrets. No credentials are copied from another repository. Keep the existing bucket names and public addresses unless you also update the app's resolvers.

## Recommended run order

1. **Migrate Digital Library Documents to Cloudflare R2**: choose `exodus` for only the current Exodus catalog, or `documents` for the external library catalogs. `github-documents` retains the original GitHub document snapshot. Start with `documents=20`, `dry_run=true`. Then turn dry run off for a small upload test. Use the default 10 GB batch cap for larger runs.
2. **Generate PDF Document Covers**: after documents have uploaded, choose the relevant class or `all`, initially with `limit=20`. This reads PDFs from `fresh-documents`, renders page one, and saves WebP covers in `thumbnails`. Missing PDFs are listed in reports, not invented.
3. **Migrate All Images to Cloudflare R2**: select a specific list first, then `all` as needed. Lists include site assets, the pinned Fresh-Teacher Assets media snapshot, music artwork, TV/radio logos, cast photos and lesson thumbnails.
4. **Migrate Fresh Radio Songs to Cloudflare R2**: start with `songs=20`, then larger runs with a GB limit.

Document and cover lists refresh from this repository's current integrated catalogs before each run, including all Exodus entries. Repeating a run skips already stored objects. Wait for a batch to finish before starting the next one. Download the run's **Artifacts** reports to see uploaded, skipped and unavailable sources; a green workflow does not mean every upstream file was accessible.

## Coverage and app cutover

Importing these workflows does not itself upload files or make every image use Cloudflare. Image and song manifests retain their original source snapshots. They are not an exhaustive inventory of every current external poster or image. The `site` list copies actual image files in `public/site-assets`, not `.asset.json` pointers. The `media` list copies its pinned Assets revision; newer images need an updated revision or explicit manifest entry.

The app now checks public Exodus PDF copies first and silently retains the original source when unavailable. Other image categories still require their matching app-side Cloudflare selection after uploads are verified. Never assume an upload completed from the existence of a manifest alone.

## Local checks

From this folder: `bun install --frozen-lockfile`, `bun run test:pdf-thumbnails` (requires `pdftoppm` and `cwebp`), and `node --test migration-coverage.test.mjs`. Refresh manifests with `node build-current-manifests.mjs`. These checks do not upload anything.