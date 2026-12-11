# Asset Inventory

Date: December 11, 2026

Reference: `https://app.saturn.credit/`

## Reuse policy

Only original placeholder assets created for this project are included. Saturn materials, Saturn logos, protocol/provider logos, observed token logos, trial font files, social-preview imagery, and marketing photography were not downloaded because the public pages do not establish a reusable license for those materials.

The reference app's Terms page describes Saturn materials and marks names, logos, product names, and designs as protected marks. The visible font files use trial-accent and commercial font names; reuse requires separate licensing confirmation. Therefore, no reference brand assets are copied into this project.

## Directory structure

```text
public/assets/
  images/
  icons/
  logos/
  fonts/
  backgrounds/
```

## Local files

| Filename | Folder | Format | Description | Status |
|---|---|---|---|---|
| `placeholder-logo.svg` | `logos/` | SVG | Neutral temporary brand mark and text placeholder | Created locally; replace with an independently designed brand asset |
| `placeholder-icon.svg` | `icons/` | SVG | Neutral temporary circular UI icon | Created locally; replace as needed |
| `placeholder-image.svg` | `images/` | SVG | Neutral 800×450 temporary image/card placeholder | Created locally; replace with an authorized illustration or photograph |
| `placeholder-background.svg` | `backgrounds/` | SVG | Neutral full-area temporary background | Created locally; replace with an original or licensed background |
| `README.md` | `fonts/` | Markdown | Font licensing and fallback guidance | No font binary copied |

## Publicly accessible assets observed

### Saturn-owned brand and app assets

| Asset | Public location or name | Observed format | Reuse decision |
|---|---|---|---|
| Saturn black logo | `/assets/logos/saturn-blk-logo.svg` | SVG | Not copied; protected brand asset; licensing confirmation required |
| Saturn general logo | `/assets/logos/saturn-logo.svg` | SVG | Not copied; protected brand asset; licensing confirmation required |
| Saturn RGB logo | `/assets/logos/saturn-rgb-logo.svg` | SVG | Not copied; protected brand asset; licensing confirmation required |
| Saturn app favicon | `/icon.svg?icon.11_n0z4pmgl08.svg` | SVG | Not copied; Saturn brand asset |
| Saturn social preview | `/assets/social/saturn-social-preview.png` | PNG | Not copied; potentially reusable only with Saturn authorization |

### Token and network logos

| Asset | Public location or name | Observed format | Reuse decision |
|---|---|---|---|
| Ethereum logo | `/assets/logos/ethereum-logo.svg` | SVG | Not copied; third-party trademark/asset; confirm source license |
| USDC logo | `/assets/logos/usdc-logo.svg` | SVG | Not copied; third-party trademark/asset; confirm source license |
| Zama logo | `/assets/logos/zama.svg` | SVG | Not copied; third-party provider asset; confirm source license |
| Strategy logo | `/assets/logos/strategy-logo.svg` | SVG | Not copied; third-party brand asset; confirm source license |
| Morpho logo | Cloudinary-hosted SVG on the reference app | SVG | Not copied; third-party provider asset; confirm source license |
| Lista logo | Cloudinary-hosted SVG on the reference app | SVG | Not copied; third-party provider asset; confirm source license |

Additional protocol/provider names observed but not accompanied by a directly inventoryable local asset include Saturn, Curve, Pendle, Euler, Strata, PYUSDx, USDat, sUSDat, PT-USDat, srUSDat, jrUSDat, YT-USDat, AUSD, and USDT. Their marks should not be copied or used without independent authorization.

### Fonts

| Font | Observed source | Weights | Reuse decision |
|---|---|---|---|
| Suisse Intl | `SuisseIntl_Regular-s.p.*.woff2`, `SuisseIntl_Medium-s.p.*.woff2` | 400, 500 | Not copied; license and redistribution rights are not publicly established |
| Aeonik Fono Pro Trial | `AeonikFonoProTRIAL_Regular-s.p.*.woff2`, `AeonikFonoProTRIAL_Medium-s.p.*.woff2` | 400, 500 | Not copied; Trial designation and redistribution status require licensing confirmation |
| Arial/system fallbacks | CSS fallback stack | System-dependent | Use only as existing system fallbacks; no binary added |
| Monospace fallbacks | SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, Courier New | System-dependent | Use system fallbacks; no binary added |

### Images, graphics, and UI media

| Asset category | Observed use | Reuse decision |
|---|---|---|
| Marketing photography or editorial artwork | Reference marketing website sections | Not inventoried or downloaded because individual source licenses and original files were not verified |
| TVL, APY, NAV, and reserve charts | Insights pages | Visual rendering is data-driven; no chart image was downloaded |
| Saturn and collateral charts/tables | Insights and Strategy pages | Reimplemented only from project-authored data should use original components |
| Interactive SVGs and icons | App controls, logos, badges, and charts | Individual source files could not be verified as independently reusable; no copies added |

## Duplicates

No duplicate assets were downloaded or created. The placeholder files are distinct by purpose and folder.

## Technical limitations

- A rendered browser/viewport capture was not required for this file setup and was not used to obtain protected assets.
- Cloudinary and external URLs visible on the reference page may be CDN-hosted copies; CDN visibility does not imply reuse authorization.
- The exact marketing-image list and marketing icon inventory could not be established safely from text extraction alone.

## Temporary placeholders

The following placeholders are intentionally neutral and contain no copied Saturn or third-party branding:

- `public/assets/logos/placeholder-logo.svg`
- `public/assets/icons/placeholder-icon.svg`
- `public/assets/images/placeholder-image.svg`
- `public/assets/backgrounds/placeholder-background.svg`

They should be replaced before production with assets you have created or licensed for reuse.
