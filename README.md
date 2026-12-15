<!--
========================================================================================
AEDI - IONITY GLOBAL (PTY) LTD - MASTER OFFICIAL ASSET, METADATA & LICENSE REPOSITORY
Author: Johan Wilhelm van Antwerp | Ionity Global (Pty) Ltd | AEDI | Policy 986 AED
(c) 2018-2026 Antwerp Designs | Ionity Global (Pty) Ltd - All Rights Reserved - TM2
Web: https://www.ionity.today | Ref: https://www.ionity.co.za
========================================================================================
-->

# Ionity Global (Pty) Ltd — Official Digital Asset, Metadata & License Hub

Official public registry for **Ionity Global (Pty) Ltd / Ionity (Pty) Ltd / AEDI** — **6,000+ deduplicated, indexed assets** consolidated from **60 public repositories across all 3 Ionity GitHub organizations & founder account** (`Ionity-Global-Pty-Ltd`, `Ionity-Global`, `Antwerp-Ecosystem-Designs-Ionity`, `AntwerpDesignsIonity`), organized cleanly per classification with a live searchable GitHub Pages directory, full GitHub Wiki, indexable HTML documentation, and machine-readable JSON catalogs. Governed by **Policy 986 AED**.

## Quick Navigation

| Destination | URL |
|---|---|
| **Hosted Asset Directory (GitHub Pages)** | https://ionity-global-pty-ltd.github.io/ionity-assets/ |
| **Indexable Documentation Hub (HTML Wiki)** | https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Home.html |
| **GitHub Wiki** | https://github.com/Ionity-Global-Pty-Ltd/ionity-assets/wiki |
| **Public Repository Ecosystem Map** | https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Repository-Ecosystem.html |
| **Machine-Readable Catalog (`assets.json`)** | https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json |
| **Ecosystem Provenance (`ecosystem-registry.json`)** | https://ionity-global-pty-ltd.github.io/ionity-assets/metadata/ecosystem-registry.json |
| **Digital Business Cards** | https://ionity-global-pty-ltd.github.io/ionity-assets/card/ |
| **AI Discovery Guide (`llms.txt`)** | https://ionity-global-pty-ltd.github.io/ionity-assets/llms.txt |

## Classified Folder Architecture

Every file imported across all 3 Ionity GitHub organizations and founder public repositories was SHA-256 deduplicated (2,388 exact duplicates automatically skipped) and stored per classification:

| Classification Folder | Contents |
|---|---|
| [`brand/`](brand/) | Canonical Ionity Global & AEDI logos, marks, product marks, swatches, design tokens, music & brand clips |
| [`business-pack/`](business-pack/) | Curated 12-folder press & partner kit (logos, marks, favicons, social, team, portfolios, motion, brand system, terminal, vectors, modern formats) |
| [`licenses/`](licenses/) | Consolidated, deduplicated licenses, Policy 986 AED, AED 900 / 990, EULAs, `SECURITY.md`, `PRIVACY.md` & `CITATION.cff` from all public repos ([Index](licenses/INDEX.md)) |
| [`metadata/`](metadata/) | Consolidated manifests, `ionity-metadata` / `Meta-Data-AEDI`, org `.github` profiles, SEO files & [`ecosystem-registry.json`](metadata/ecosystem-registry.json) |
| [`themes/`](themes/) | Ionity CSS design system (`ionity-css-and-theme`), color variables & cross-repo UI themes |
| [`media/images/`](media/images/) | Non-duplicate PNG, JPG, WEBP & AVIF product logos, artwork, banners & screenshots |
| [`media/vectors/`](media/vectors/) | Non-duplicate SVG vector graphics & diagrams |
| [`media/icons/`](media/icons/) | Non-duplicate ICO favicons & Windows/web app icons |
| [`media/motion/`](media/motion/) | Non-duplicate GIF, MP4 & WEBM animations and clips |
| [`media/documents/`](media/documents/) | Non-duplicate PDF & DOCX standards, guides & specifications |
| [`media/fonts/`](media/fonts/) | Non-duplicate typography & font files |
| [`card/`](card/) | Interactive digital business card landing pages, QR codes & vCards for Johan, Ian, Dennis, Robin & William |
| [`Ionity GIF/`](Ionity%20GIF/) | Official animated GIF stickers, WhatsApp/Telegram/Discord packs, emoji sets & Git LFS master archive |
| [`4k Walls/`](4k%20Walls/) | High-resolution 4K Ionity wallpapers & backdrops |
| [`derivatives/`](derivatives/) | 2,980+ web-ready PNG, AVIF, PWA, favicon, ICO, poster & social-platform exports |
| [`ansi/`](ansi/) | ANSI & ASCII terminal art banners, logos & shell scripts |
| [`assets/`](assets/) · [`archives/`](archives/) · [`data/`](data/) · [`process/`](process/) | Core web media, packaged archives, link registries & process briefings |
| [`wiki/`](wiki/) | Complete SEO-indexable HTML & Markdown documentation mirroring the GitHub Wiki |

## Documentation

| Guide | Topics |
|---|---|
| [Home](wiki/Home.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Home.html)) | Hub overview, brand identity, navigation map & citation |
| [Asset Catalog](wiki/Asset-Catalog.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Asset-Catalog.html)) | Classification taxonomy, formats, URL contracts & `assets.json` schema |
| [Repository Ecosystem](wiki/Repository-Ecosystem.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Repository-Ecosystem.html)) | All 60 public Ionity Global & AEDI repositories across all 3 orgs audited & linked |
| [Brand and Licensing](wiki/Brand-and-Licensing.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Brand-and-Licensing.html)) | Brand colors, logo usage rules, Policy 986 AED, AED 900/990 & consolidated licenses |
| [AI and Agent Access](wiki/AI-and-Agent-Access.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/AI-and-Agent-Access.html)) | Programmatic access via `assets.json`, `ecosystem-registry.json` & `llms.txt` |
| [IoT Ecosystem](wiki/IoT.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/IoT.html)) | Ionity Edge AI, AIoT, hardware & industrial IoT stack |
| [SEO and Indexing](wiki/SEO-and-Indexing.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/SEO-and-Indexing.html)) | Schema.org JSON-LD `@graph`, Open Graph, sitemap, robots & brand disambiguation |
| [Official Links](wiki/Official-Links.md) ([HTML](https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Official-Links.html)) | Verified identity, ORCID, domains & social channels |

## Updating the Catalog

After adding, moving or removing files, regenerate `assets.json` and commit with your changes:

```console
node scripts/generate-catalog.mjs
```

Files over GitHub's 100 MB limit (currently `Ionity GIF/Ionity-Stickers-Emojis-ALL.zip`) are stored via Git LFS (`git lfs install` before cloning; direct downloads use `media.githubusercontent.com`).

## Identity & Disambiguation

**Johan Wilhelm van Antwerp** · Founder, CEO & Lead Architect — **Ionity Global (Pty) Ltd** · ORCID [0009-0005-7181-0347](https://orcid.org/0009-0005-7181-0347) · Centurion, Gauteng, South Africa · [ionity.today](https://www.ionity.today) · [ionity.co.za](https://www.ionity.co.za) · info@ionity.today · +27 646 999 877

**Ionity** here refers exclusively to **Ionity Global (Pty) Ltd** (`www.ionity.today` / `www.ionity.co.za`) in South Africa. Ionity Global (Pty) Ltd is **not affiliated** with the European EV charging company at `ionity.com`.

---
*(c) 2018-2026 Antwerp Designs | Ionity Global (Pty) Ltd — All Rights Reserved — TM2 · Policy 986 AED · License AED 900 · CC BY-NC-SA 4.0 where stated · Building Tomorrow, Today.*
