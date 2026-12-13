# Quran Lens — Mushaf page data

This repository holds the verified Mushaf page files that the Quran Lens app
downloads on demand. It contains **data only**: page artwork, page sidecar
files and checksums. It has no application source code, no accounts, no
analytics and no user data.

Source artwork: King Fahd Glorious Quran Printing Complex (KFGQPC), Madani
Mushaf, 1441 AH, Hafs, 604 pages. The files are copied byte for byte from the
verified source pack. No page is edited, resized, recoloured, repaired,
re-typed or regenerated.

## Releases

Three immutable releases, 604 stored ZIP files each, 1,812 assets in total.

| Release tag | Platform | Asset names | ZIP contents | Assets | Total bytes |
| --- | --- | --- | --- | ---: | ---: |
| `mushaf-v1-reading-android` | Android | `reading-001.zip` … `reading-604.zip` | `page.json`, `base.webp`, `mid.webp` | 604 | 401,496,506 |
| `mushaf-v1-reading-ios` | iOS | `reading-001.zip` … `reading-604.zip` | `page.json`, `base.png`, `mid.png` | 604 | 843,074,266 |
| `mushaf-v1-detail` | Android and iOS | `detail-001.zip` … `detail-604.zip` | `page.json`, `detail/0-0.png` … `detail/2-3.png` | 604 | 1,416,275,803 |
| **Total** | | | | **1,812** | **2,660,846,575** |

ZIP files use stored (uncompressed) entries. Base images are 768 × 1098, mid
images are 1532 × 2190, and the 12 detail tiles form a 4096 × 5856 page.

Download URL pattern:

```text
https://github.com/idontknow321a-prog/quranlens-mushaf-data/releases/download/<tag>/<asset>
```

The app verifies each ZIP byte length and SHA-256 before it extracts it, then
verifies every extracted file against its bundled page index.

## Checksums

- `SHA256SUMS-mushaf-v1-reading-android.txt`
- `SHA256SUMS-mushaf-v1-reading-ios.txt`
- `SHA256SUMS-mushaf-v1-detail.txt`

Each line is `<sha256>  <asset name>`. The same values are pinned inside the
Quran Lens app, so a changed release asset fails verification on the device.

Source and pack pins:

| Item | SHA-256 |
| --- | --- |
| Source archive `1441-mushaf-hafs-ai.zip` | `c2fa8d93a7c4f689b58eb32756e1ae56cd1b7ce4826f63e09723be8b092224fb` |
| Full audit manifest | `8f7c1fcd9fed309ea691715423152860112dd17954e59b496d0f9dbbbe2ac7af` |
| Compact page index | `4e31ef8e315255003d5df5572c6f21b73b2eec2ffb0d00f4060672b90b1a0f9b` |
| Page mapping | `438014c3763ac9a6cadfd208a1c0140c7eb50dc5682dd836e61e9d938069a7d3` |

## Rights and attribution

- KFGQPC rights page: <https://dm.qurancomplex.gov.sa/rights>. The published
  terms permit free digital use in software, websites, media and
  publications, inside and outside Saudi Arabia. Commercial paper printing
  and the import of physical Mushafs for sale in Saudi Arabia remain
  restricted. **Do not print this artwork for sale or import printed copies
  for sale in Saudi Arabia.**
- Page numbers only: quran-svg `mushafs/hafs/kfqc`, CC BY 4.0,
  <https://github.com/quran-ws/quran-svg>. No Quranic text is included in this
  repository beyond the page sidecar layout data that the app already pins.
- See [NOTICE.md](NOTICE.md) for the full attribution.

This is an engineering record, not legal advice.

## Updates

Release tags are immutable. A new pack version gets a new tag
(`mushaf-v2-…`); published assets are never replaced. The Quran Lens app pins
the hashes of the current version.
