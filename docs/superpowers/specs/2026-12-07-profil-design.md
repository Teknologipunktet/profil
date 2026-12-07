# Profil — canonical brand reference

**Date:** 2026-12-07
**Status:** Approved

## Intent

Teknologipunktet's software currently duplicates the same brand files and
restates the same visual rules. `teknologipunktet.no` and `oms` carry
byte-identical logos, favicons, and Roboto Mono files, and each app's
`DESIGN.md` describes the same core system in its own words.

`Teknologipunktet/profil` is the public, canonical reference for the company's
identity: who the company is, how it looks, and the actual asset files.
It is a reference first, not a package. Future software can copy from it or
later build automation against it.

## Goals

- One public place to read the company profile, visual rules, palettes, and
  typography.
- One canonical copy of the shared assets: logo, favicons, images, and fonts.
- Machine-readable tokens and web-ready CSS variables so the rules can be
  applied without re-deriving them from prose.
- Safe to publish: no secrets, customer data, internal endpoints, or private
  configuration.

## Non-goals

- No npm/Go package, no build step, no generated pipeline, no automatic sync
  into consuming repositories.
- No preview site or component library.
- No app-specific configuration such as `site.webmanifest`, routes, or
  deployment settings.
- No marketing copy, pricing, testimonials, or fabricated proof.

## Constraints

- The repository is public. Everything committed must already be public or
  safe to publish.
- Norwegian company facts and Norwegian-only brand voice are durable; the
  repository's own documentation may be written in English.
- Brand assets are not open source. Public visibility does not grant reuse
  rights. Roboto Mono remains under the SIL Open Font License.
- The existing app design documents are binding sources. The canonical theme
  distils their shared core rather than inventing a new look.

## Approaches considered

1. **Consumable package** — compile tokens and ship a versioned package that
   apps import. Keeps everything in lockstep but needs a distribution
   mechanism for the current Go/Tailwind stack.
2. **Docs-only reference** — prose and links, no asset copies. Lowest
   maintenance, but the duplicate files and drift remain.
3. **Canonical reference with copied assets and tokens** — chosen. Plain files,
   no build step, direct copies of the real assets, plus human and
   machine-readable theme definitions.

## Decisions

- Repository: public `Teknologipunktet/profil`, default branch `main`.
- Layout:
  - `README.md` — purpose, canonical status, usage, public-safety and rights.
  - `PROFILE.md` — company identity, facts, language, voice, operator.
  - `profile.json` — the public facts as data.
  - `THEME.md` — the shared visual system, palette, type, shape, depth,
    status colours, and do/don't rules.
  - `tokens/tokens.json` — colours, type scale, radii, spacing.
  - `tokens/theme.css` — CSS custom properties and `.dark` surface mapping.
  - `assets/logos/logo.png`
  - `assets/icons/` — favicon set and platform icons.
  - `assets/images/august.jpg`, `assets/images/default-profile.svg`
  - `assets/fonts/Roboto_Mono/` — both variable fonts, `OFL.txt`, `README.txt`.
- The site's design system is the brand core. OMS's denser layouts and extra
  status colours are documented as product variants, not blended into a false
  single spec.
- Excluded: `site.webmanifest` (the two apps differ and it is app config),
  generated test screenshots, app code, customer data, internal endpoints,
  credentials, pricing.
- Rights: a plain copyright notice in the README; no reuse licence for brand
  assets; the font licence ships beside the font files.
- The portrait and public contact details are included because they are
  already published on `teknologipunktet.no`.
- A short design note lives under `docs/superpowers/` and is committed with
  the repository.

## Left to the builder

- Exact wording and section order of the documents.
- The precise token set, as long as it matches the existing design documents.
- CSS variable naming, using a consistent brand prefix.
- Asset filenames inside their folders, preserving enough of the original
  names to make provenance obvious.
- Commit and repository metadata (description, topics).

## Success criteria

- A reader can identify the company, its voice, the palette, the typeface, and
  the asset set without opening another repository.
- Every shared asset in the two current apps has one canonical copy here.
- `tokens.json` and `theme.css` agree with `THEME.md`.
- Nothing secret, private, or fabricated is present.
- The repository is public and the initial commit is pushed.
