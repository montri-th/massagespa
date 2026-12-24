# Verification record — release 0.1.0 (2026-12-24)

## Automated

- `npm test`: 129 pass, 0 fail (run 2026-12-24 on the generated repository).
- `check-new-demo.mjs` of the demo hub: every check passes (files, shell, discovery, languages, versions, identity, trend, trend-files, hygiene, budget).
- Data: the count of the page's default cohort (385) equals the rows of the export that pass the count rule and name a province; the export's SHA-256 is `6509be6b35bf48187e132027c0feb076291b23bdcd1d638427aa9417d3abeaaa`.

## Rendered locally

Rendered on 2026-12-24 from the files of this release in headless Chromium (Playwright). The basemap's tile host cannot be reached from the build machine, so the base map was blank and only the page's own layers drew.

| View | Ready after |
|---|---|
| Thai, light theme, 1440 × 900 | 1.9 s |
| English, dark theme, 1440 × 900 | 1.6 s |
| Thai, light theme, 393 × 740 | 1.5 s |
| English, dark theme, 393 × 740 | 1.3 s |
| Thai, Bangkok opened by its address (`?at=BKK`), 1440 × 900 | 1.2 s |

- In all five views the page became ready (slowest 1.9 s) with no console error, no failed request for one of its own files, no sideways scroll, no clipped text, no text smaller than 12 px and no notice of a missing file; the map canvas and the area context chart were on the page.
- English pages: `window.__citymeterI18n.missing` was empty. Neighbourhood names stay Thai on the English page (the central neighbourhood registry has no English names); the language link reads “ไทย”.
- The first finding of the Thai overview read: “ข้อค้นพบแรก 8% ของแบรนด์อยู่ใน 3 ย่านนี้ ป่าตอง · เพลินจิต–วิทยุ · พร้อมพงษ์ 11 จาก 134 แบรนด์ · 15 จาก 385 สาขา แบรนด์เฉพาะย่านมากที่สุด: ท่าแพ–เมืองเก่าเชียงใหม่ 4/4 ดูทุกย่าน เปรียบเทียบย่าน”.
- Not covered by this local render: the base map, 3D buildings and map labels (they need the tile host), touch gestures, and browsers other than Chromium.

## Live

Not recorded here yet: the byte check against the live page and the walk of the live page are written into this file after the release is published.

## Not checked

- Whether each outlet is open today (no field visit).
- Browsers other than Chromium.
- The English names of brands and shops (they stay as their sources write them).
