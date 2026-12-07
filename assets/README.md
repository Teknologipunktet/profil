# Assets

Every file here is a byte-for-byte copy of a file already used by
Teknologipunktet's software. Do not edit or re-export these files in place;
when the brand changes, replace the file here first, then propagate it to the
consuming applications.

## Logos and icons

| Path | Source | Notes |
| --- | --- | --- |
| `logos/logo.png` | `teknologipunktet.no/web/assets/png/logo.png`; identical copy in `oms/assets/png/logo.png` | 256×256 PNG, circular TP monogram. No vector master exists yet. |
| `icons/favicon-16x16.png` | `teknologipunktet.no/web/assets/icons/` | Browser favicon. |
| `icons/favicon-32x32.png` | same | Browser favicon. |
| `icons/favicon.ico` | same | Legacy favicon. |
| `icons/apple-touch-icon.png` | same | Apple touch icon. |
| `icons/android-chrome-192x192.png` | same | Android/Chrome icon. |
| `icons/android-chrome-512x512.png` | same | Android/Chrome icon. |

## Images

| Path | Source | Notes |
| --- | --- | --- |
| `images/august.jpg` | `teknologipunktet.no/web/assets/jpg/august.jpg` | 384×384 portrait of August Justinus Gran, already published on the public site. |
| `images/default-profile.svg` | `oms/assets/svg/default-profile.svg` | Neutral avatar placeholder authored for OMS. |

## Fonts

`fonts/Roboto_Mono/` contains the variable normal and italic fonts, the upstream
`README.txt`, and `OFL.txt` (SIL Open Font License 1.1). The family is loaded
from these files; do not substitute another typeface.

## Not included

- `site.webmanifest` — the two apps have different manifests; it is app
  configuration, not a shared brand asset.
- Generated test screenshots and app code.
