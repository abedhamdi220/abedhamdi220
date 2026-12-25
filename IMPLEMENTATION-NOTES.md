# Implementation Notes

## What to upload

Upload or replace only these files in the profile repository `abedhamdi220/abedhamdi220`:

- `README.md`
- `assets/profile-banner.jpg`

The repository already has an `assets/` directory. Add the banner there; do not delete the existing assets until you have checked whether the portfolio or README still references them.

## What to change manually in GitHub settings

1. Open https://github.com/settings/profile.
2. Update the Bio to the text in `PROFILE-COPY.md`.
3. Keep the current professional portrait; it is already suitable for a hiring-oriented profile.
4. Keep the portfolio website and location fields accurate.

## Pinned repositories

Open the profile, choose **Customize your pins**, apply the order in `PROFILE-COPY.md`, and save. GitHub supports up to six pinned repositories or gists. This is a manual profile setting; changing README files does not reorder pins.

## About the banner

GitHub profile pages do not have a separate cover/banner setting. The supplied banner is intended to appear at the top of the profile README.

## Before committing

```bash
git status --short
git diff --check
git diff -- README.md
```

After uploading, verify:

- The hero image loads on the profile page.
- The README text renders without broken links.
- The GitHub Bio matches the new positioning.
- Pinned repositories are in the intended order.

Suggested commit message:

```text
docs: align profile README with Laravel and Flutter positioning
```
