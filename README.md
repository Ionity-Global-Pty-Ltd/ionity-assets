<!--
========================================================================================
AEDI - IONITY GLOBAL - OFFICIAL ASSET REPOSITORY 2026
Author: Johan Wilhelm van Antwerp | Ionity (Pty) Ltd | AEDI | Policy 986 AED
(c) 2018-2026 Antwerp Designs | Ionity (Pty) Ltd - All Rights Reserved - TM2
Web: https://www.ionity.today | Ref: https://www.ionity.co.za
========================================================================================
-->

# Ionity Global — Official Digital Asset Directory

Official public digital asset directory for **Ionity Global (Pty) Ltd / Ionity (Pty) Ltd / AEDI** — **5,352 indexed assets** including brand logos, marks, icons, favicons, PWA & social media derivatives, animated sticker & emoji packs, 4K wallpapers, digital business cards, music, video, ANSI terminal art, design tokens, portfolios, and a machine-readable JSON catalog. Governed by **Policy 986 AED**.

## Browse & Host Links

- **Hosted Asset Directory (GitHub Pages):** https://ionity-global-pty-ltd.github.io/ionity-assets/
- **Machine-Readable Catalog (`assets.json`):** https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json
- **JSON Schema (`assets.schema.json`):** https://ionity-global-pty-ltd.github.io/ionity-assets/assets.schema.json
- **AI Discovery Guide (`llms.txt`):** https://ionity-global-pty-ltd.github.io/ionity-assets/llms.txt
- **Digital Business Cards:** https://ionity-global-pty-ltd.github.io/ionity-assets/card/
- **Documentation (Indexable HTML):** https://ionity-global-pty-ltd.github.io/ionity-assets/wiki/Home.html
- **Upstream Mirror:** https://github.com/Ionity-Global/ASSETS-IONITY-2026-

| Collection | Highlights |
|---|---|
| [`brand/`](brand/) | Official primary & white logos, AEDI marks, product marks, swatches, design tokens (CSS/JSON/TS/SCSS/YAML), brand clips & music |
| [`business-pack/`](business-pack/) | Curated 12-folder press & partner pack (logos, marks, favicons, social, team, portfolios, motion, brand system, terminal, vectors, modern formats) |
| [`card/`](card/) | Interactive digital business card landing pages & vCards for Johan, Ian, Dennis, Robin & William |
| [`Ionity GIF/`](Ionity%20GIF/) | Official animated GIF stickers, WhatsApp/Telegram/Discord packs, emoji sets & master archive |
| [`4k Walls/`](4k%20Walls/) | High-resolution 4K Ionity wallpapers & backdrops |
| [`derivatives/`](derivatives/) | 2,980+ web-ready PNG, AVIF, PWA, favicon, ICO, poster & social-platform exports |
| [`assets/`](assets/) | Core web media, videos, audio, licenses & EULA files |
| [`ansi/`](ansi/) | ANSI & ASCII terminal art banners, logos & shell scripts |
| [`wiki/`](wiki/) | Full indexable HTML & Markdown documentation |

| Doc | |
|---|---|
| [Asset Catalog](wiki/Asset-Catalog.md) | Folder map, categories, formats, URL patterns, `assets.json` contract |
| [Brand and Licensing](wiki/Brand-and-Licensing.md) | Colours, logo rules, Policy 986 AED, License AED 900 / AED 990, Apache / MIT / CC sections |
| [IoT](wiki/IoT.md) | The related Ionity edge AI / AIoT / industrial IoT ecosystem |
| [SEO and Indexing](wiki/SEO-and-Indexing.md) | Keywords, metadata, structured data, sitemap / robots / llms.txt |
| [Official Links](wiki/Official-Links.md) | Verified identity and link registry |

## Using an asset

1. Browse or search the [hosted asset directory](https://ionity-global-pty-ltd.github.io/ionity-assets/) by filename, collection, category, or format (supports Grid & Table views, Lightbox inspector, and dark/light/checkerboard logo backgrounds).
2. Click any asset to inspect dimensions and preview media, then copy its **Raw URL**, **Pages URL**, **Markdown**, or **HTML snippet**, or download directly.
   - Raw pattern: `https://raw.githubusercontent.com/Ionity-Global-Pty-Ltd/ionity-assets/main/<path>`
   - Pages pattern: `https://ionity-global-pty-ltd.github.io/ionity-assets/<path>`
3. Review [Brand and Licensing](wiki/Brand-and-Licensing.md), [LICENSE](LICENSE) and `License-Ionity Global.txt` before publishing or redistributing an asset.

Files above GitHub's 100 MB limit (currently `Ionity GIF/Ionity-Stickers-Emojis-ALL.zip`) are stored with Git LFS (`git lfs install` before cloning if you need them; direct download uses `media.githubusercontent.com`).

## Updating the catalog

After adding, moving or removing files, regenerate the index and commit `assets.json` with your changes:

```console
node scripts/generate-catalog.mjs
```

## AI and agent access

Agents should retrieve `assets.json` and filter its `assets` array. Each record contains `id`, `name`, `path`, `collection`, `category`, `format`, `bytes`, `raw_url`, `pages_url`, and `github_url`; the contract is described by [assets.schema.json](assets.schema.json). Start from [`llms.txt`](llms.txt).

## Identity

Johan Wilhelm van Antwerp · Founder, Technical Lead & Architect — Ionity Global (Pty) Ltd · ORCID [0009-0005-7181-0347](https://orcid.org/0009-0005-7181-0347) · Centurion, Gauteng, South Africa · info@ionity.today · +27 646 999 877

**Ionity** here refers exclusively to www.ionity.today. Ionity Global (Pty) Ltd is not affiliated with the European EV charging company operating at ionity.com.

---
*(c) 2018-2026 Antwerp Designs | Ionity Global (Pty) Ltd — All Rights Reserved — TM2 · Policy 986 AED · License AED 900 · CC BY-NC-SA 4.0 where stated · Building Tomorrow, Today.*
