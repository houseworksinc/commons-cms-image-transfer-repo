# Commons CMS Image Transfer Repo

**Purpose:** Temporary public repository used for transferring image assets to the [Directus CMS](https://cms.houseworksinc.co) instance.

## Why This Exists

The Directus `files.import` API requires a publicly accessible URL to fetch files from. Since the main `common-cms-service` repository is private, images cannot be imported directly. This repo serves as a temporary staging area:

1. Images are pushed here from the private repo
2. Directus imports them using the raw GitHub URLs
3. Images are deleted from this repo after successful import

## Important

- **Do NOT store sensitive data here** — this repo is public
- **Files are ephemeral** — they should be deleted after Directus import completes
- **This repo is managed by automation** — manual changes may be overwritten

## Maintained By

House Works Inc. — CMS Operations
