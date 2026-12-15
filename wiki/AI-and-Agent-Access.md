# AI, LLM & Automated Pipeline Access Guide

## Machine-Readable Endpoints

| Endpoint | URL |
|---|---|
| AI Entry Point (`llms.txt`) | https://ionity-global-pty-ltd.github.io/ionity-assets/llms.txt |
| Complete Catalog (`assets.json`) | https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json |
| JSON Schema 2020-12 | https://ionity-global-pty-ltd.github.io/ionity-assets/assets.schema.json |
| 35-Repo Provenance Manifest | https://ionity-global-pty-ltd.github.io/ionity-assets/metadata/ecosystem-registry.json |
| XML Sitemap | https://ionity-global-pty-ltd.github.io/ionity-assets/sitemap.xml |

## JavaScript Example

```js
const catalog = await fetch('https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json').then(r => r.json());
const svgLogos = catalog.assets.filter(a => a.collection === 'brand' && a.format === 'svg');
console.log(svgLogos.map(a => a.pages_url));
```

## curl + jq Example

```bash
curl -s 'https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json' | jq '.counts'
```

---
*Ionity Global (Pty) Ltd · AEDI · Policy 986 AED · (c) 2018–2026 Antwerp Designs — All Rights Reserved — TM2 · [Hosted Directory](https://ionity-global-pty-ltd.github.io/ionity-assets/) · Not affiliated with ionity.com.*
