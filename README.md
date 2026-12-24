# CatAppsAssets

Public static assets for CatApps.

This repository is intentionally **public** and is the canonical delivery location for static files that must be retrievable without authentication by browsers or external services.

## Scope

Allowed:
- favicons and public application icons
- public images used by CatApps
- static public HTML when a plain unauthenticated file is genuinely required
- other non-secret static assets that must have a stable public HTTPS URL
- non-secret runtime config/data JSON that a CatApp's own (private) repository
  can't serve over plain `raw.githubusercontent.com` because that repository is
  private — mirrored here under `data/<AppName>/...`. The private repo stays the
  editable source (so its own history/comments stay with the app); this is a
  generated delivery copy only, kept in sync by hand or by Claude whenever the
  source file changes. Never hold patient/clinic confidential data or secrets
  here even if the source repo would technically allow it.

Not allowed:
- source code or private application configuration
- credentials, tokens, secrets, private URLs or user data
- patient/clinic confidential data
- files that require access control
- runtime databases or application state

## Layout

- `images/favicons/<AppName>.png` — GAS/web favicons (64×64, canonical)
- `images/favicons/<AppName>.svg` — vector source of the icon (where one exists)
- `images/icons/<AppName>/<AppName>-<size>.png` — the same icon in 32 / 64 / 180 / 192 / 512 px. 32 and 64 keep the rounded corners; 180 (apple-touch-icon), 192 and 512 (web app manifest) are full-bleed squares because iOS/Android apply their own mask
- `images/<category>/...` — other public images
- `html/...` — exceptional public static HTML
- `data/<AppName>/...` — non-secret config/rules JSON mirrored from a private
  app repo for unauthenticated `raw.githubusercontent.com` delivery
- `data/shared/...` — non-secret JSON read by more than one CatApp. Here the file in this
  repository is the editable source

Create new directories only when needed.

## Favicon standard

GAS HtmlService apps use `HtmlOutput.setFaviconUrl()` with a public HTTPS PNG from this repository.

Example:

```js
.setFaviconUrl('https://raw.githubusercontent.com/LoveTheCat/CatAppsAssets/master/images/favicons/LoveLog.png')
```

The asset must be a real PNG and must be safe to expose publicly. Application code remains in each application's own repository.

### 配色のルール（2026-12-24 本人承認、#40）

地の塗り方で用途、色でアプリを示す。新しいアプリは、同じ用途でまだ使っていない色を選ぶ。

| 用途 | 地 | 絵 | 差し色 |
|---|---|---|---|
| 個人用（Cat〜） | アプリの色 | `#ffffff` | `#ffd86b` |
| クリニック用（Fcg〜） | `#ffffff`＋アプリの色の枠 | アプリの色 | `#f0b429` |
| 裏方（認証・配信・管理など） | `#1f3b57` | 白系 | 自由 |

- 個人用：CatMemos `#c77700`、CatNote `#2563c9`、CatJewels `#b8326f`、CatCard `#23854a`、CatHub `#7442c8`、CatMobile `#c8452d`、CatRealEstate `#0e7490`
- クリニック用：FcgOffice `#0b7a7d`、FcgPortal `#1769d2`、FcgBackoffice `#2e7d32`、FcgChatworkEx `#d0342c`、FcgCore `#4a5568`、FcgRecruit `#c96a00`
- 例外：LoveLogは写真。CatGPT（未使用）とFcgDigikarEx（廃止）は旧配色のまま。
- 180/192/512pxは角丸なしの全面塗り。クリニック用は枠を付けず白地にする。
- 16pxで明るいタブと暗いタブに並べ、見分けられることを確かめる。

## Ownership

CatAppsAssets is the SSOT and public delivery surface for CatApps public static assets. CatAppsDoctor is a diagnostic/recovery application and must not be used as a general asset host.

### Asset integrity rules

- Binary assets must be structurally valid before they are committed or referenced by a CatApp. A filename extension and MIME type alone are not validation.
- PNG favicons must pass: PNG signature, IHDR parse, complete chunk-boundary walk, CRC validation for every chunk, terminal IEND with no truncation, successful IDAT zlib/DEFLATE decompression, exact scanline byte-count validation for the declared dimensions/color type, and a complete pixel decode/reload with an independent image decoder. Container-level CRC validity alone is never sufficient. A malformed, truncated, or only partially decodable PNG is rejected even if some viewers can display it.
- Canonical favicon profile: 64×64 px, PNG, 8-bit RGBA (color type 6), non-interlaced. Re-encoding is allowed to reach this profile, but visual content should not be changed merely for encoding normalization.
- For GAS favicons, verify the public raw URL returns the intended file over HTTPS before release. CatRegistry.png is the known-good reference asset for delivery-path diagnostics; it is not a substitute for validating a new asset.
- Asset replacement must preserve the original source separately when recovery is necessary; do not create cache-busting duplicate filenames as a substitute for integrity validation.
