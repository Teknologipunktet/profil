# profil

The canonical public profile, visual theme, color palettes, and brand assets
for **Teknologipunktet AS**.

This repository is the source of truth for the brand layer shared by the
company's software. It is a reference first, not a package. Company projects
may copy what they need; external readers should treat it as the reference and
ask before reusing anything.

## Contents

| Path | Purpose |
| --- | --- |
| [`PROFILE.md`](PROFILE.md) | Company identity, public facts, language, and voice. |
| [`profile.json`](profile.json) | The same public facts as machine-readable data. |
| [`THEME.md`](THEME.md) | The shared visual system and palette rules. |
| [`tokens/tokens.json`](tokens/tokens.json) | Canonical palette, type, shape, and spacing values. |
| [`tokens/theme.css`](tokens/theme.css) | Web-ready CSS variables with light and dark roles. |
| [`assets/`](assets/README.md) | Logos, icons, images, and the Roboto Mono files. |

## How to use it

- Read `PROFILE.md` before writing company copy.
- Read `THEME.md` before designing or styling anything.
- Company projects may copy assets from `assets/`; keep the folder names and
  do not re-export them in place.
- Use `tokens/tokens.json` for values, or `tokens/theme.css` for CSS custom
  properties. The font files live in `assets/fonts/Roboto_Mono/`.

## Canonical, not a package

Applications may compose layouts differently, but they must not invent a
second accent, typeface, or palette. Product-specific variants belong in that
product's own design document and must keep the shared identity intact.

There is intentionally no build step, npm/Go package, preview site, or
automatic sync yet. The repository is a reference that future tooling can
build on.

## Public repository

This repository is public. Never add credentials, secrets, customer data,
internal endpoints, private configuration, or anything that is not
already public or safe to publish. All contact details and the portrait here
are already published on `teknologipunktet.no`; see
[`assets/README.md`](assets/README.md) for provenance.

## Rights

© Teknologipunktet AS. All rights reserved. Public visibility does not grant
permission to reuse the brand assets or copy. No reuse licence is granted.
Roboto Mono is licensed under the SIL Open Font License 1.1; see
[`assets/fonts/Roboto_Mono/OFL.txt`](assets/fonts/Roboto_Mono/OFL.txt).

## Provenance

The assets are byte-for-byte copies of files already used by the company's
applications. The logo is a 256×256 PNG; no vector master exists yet. The
website and OMS keep their own app-specific manifests and design documents.
