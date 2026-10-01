# `.github`

Org-level GitHub metadata for **[Avee Health](https://avee.health)**.

This repository is public **only** so that GitHub can render the organization profile — it holds no
application code.

## Contents

| Path | What it is |
|---|---|
| `profile/README.md` | The organization profile page shown at [github.com/aveehealth](https://github.com/aveehealth). |
| `profile/assets/banner-{light,dark}.svg` | Theme-aware banner. Embeds the official logo paths from the website's `avee-logo.svg`. |
| `profile/assets/panda-storefront.jpg` | Mascot photo shown under the banner. Downscaled to 1000px JPEG to keep the page light. |

## Editing the profile

`profile/README.md` renders on the org page as soon as it lands on the default branch.

Two things to know before changing it:

- **This page is public and indexed.** Every other Avee repository is private; keep it that way by
  keeping internal architecture, hostnames, and repo names off this page.
- **Images use absolute `raw.githubusercontent.com` URLs**, not relative paths. Relative image paths
  are unreliable when a README is rendered on the org profile rather than in the repo.

## Regenerating the banners

The banners are generated rather than hand-edited, so the two themes cannot drift apart. Run:

```sh
./scripts/gen-banner.sh
```

The logo is embedded as path data, so it needs no fonts. The tagline deliberately lives in the
README as markdown rather than as SVG `<text>` — the viewer's browser rasterizes the SVG with
whatever fonts it happens to have, which makes SVG text unreliable and unselectable.
