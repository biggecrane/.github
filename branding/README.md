# Branding

Approved Bigge chrome **"B"** logo assets for **automated PR comments** from the org's engineering checks (for example Bot Card / engineering-review bots).

GitHub's image proxy only loads public URLs, so these files live in this public `.github` repo and are referenced by raw GitHub URLs after merge.

| File | Size | Intended use |
|------|------|----------------|
| `bigge-chrome-b-56.png` | 56×56 (RGBA) | Display at **28×28** CSS pixels on 2× screens |
| `bigge-chrome-b-512.png` | 512×512 (RGBA) | Source / higher-resolution reference |

Logo files are **approved by Marketing**. Do not replace them with unapproved artwork.

## SWORD pillar icons

Custom Wiz-style line-art glyphs for the **S-W-O-R-D** engineering pillars in automated PR summary comments. These are **not** Marketing logo assets — they are distinct engineering-framework icons (40×40 RGBA, transparent background, displayed at **20×20** CSS pixels on 2× screens). Glyphs sit in a ~32×32 safe area with transparent margin.

| File | Color (Okabe–Ito) | Silhouette |
|------|-------------------|------------|
| `sword-secure.png` | Sky blue `#56B4E9` | Shield with checkmark |
| `sword-documented.png` | Bluish green `#009E73` | Document page with folded corner + text lines |
| `sword-observable.png` | Amber/orange `#E69F00` | Pulse / heartbeat line |
| `sword-repeatable.png` | Reddish purple `#CC79A7` | Circular refresh loop (two curved arrows) |
| `sword-durable.png` | Vermilion `#D55E00` | Isometric cube / sturdy block |

Silhouettes are distinct for color-blind accessibility and stroke contrast is tuned for both GitHub dark (`#0d1117`) and light (`#ffffff`) comment surfaces.

After merge, reference via:

`https://raw.githubusercontent.com/biggecrane/.github/main/branding/<file>`
