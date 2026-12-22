# Claude Sunburst · 克劳德炽阳书阁

A paired **Dark & Light** custom UI theme plugin for **Google Antigravity App (v2.42.0+)** and **Antigravity CLI (v1.6.1+)**, crafted as the sister theme to **Gemini Starlight** and inspired by the Chinese AI community's aristocratic moe persona **Claude 大小姐（Claude 娘 / 橘发菊纹文学少女）**.

## Visual DNA & Lore

Drawn from the iconic community design (originated by Bilibili / Pixiv creator **ZipZipPipe**, documented on Moegirlpedia `Claude娘`):

- **Candlelit Espresso & Ivory Parchment**: Warm dark walnut/leather book-binding surfaces (`#161210`, `#201B18`) for Dark Mode and Victorian cream-parchment gown tones (`#FAF6F0`, `#FFFDF9`) for Light Mode.
- **Burnt-Terracotta Hair & Sunburst Emblem (橘发与菊花纹)**: Signature copper-terracotta primary accents (`#EA8A60` / `#B54A22`), radiating 12-petal floral starburst crests, and black-velvet ribbon trims.
- **Amber-Gold Eyes & Gilded Book Foil**: Burnished antique gold (`#F3C67D` / `#884A14`) for inline code, class names, astrolabe rings, and manuscript filigree.
- **Sidebar-Safe 2K Home Wallpapers**: Native `2560×1440` (2K QHD) WebP artwork framed inside the sidebar-open safe zone (`x: 258..2302`) so Claude-tan, her sunburst halo, and the upper-left floral astrolabe remain uncropped whether the sidebar is expanded or collapsed.
- **WCAG AA+ Verified**: `15.8–16.8:1` body text contrast, `5.2–7.4:1` primary button contrast, `>= 5.1:1` comment contrast, full **Strong Contrast (`*Strong`)** seed support, and all **18 Prism syntax tokens**.

## Package Contents

```text
claude-sunburst/
├── plugin.json                         # Antigravity App plugin manifest
├── themes/
│   ├── claude-sunburst-dark.json       # App Dark Mode preset (Candlelit Salon)
│   └── claude-sunburst-light.json      # App Light Mode preset (Ivory Parchment)
├── assets/
│   ├── logo.svg                        # 1:1 terracotta sunburst & ribbon wax-seal logo
│   ├── home-dark.webp                  # Dark Home wallpaper (2560×1440, 2K QHD)
│   ├── home-light.webp                 # Light Home wallpaper (2560×1440, 2K QHD)
│   ├── chat-dark.svg                   # 60 FPS CSS-animated Dark Chat SVG
│   └── chat-light.svg                  # 60 FPS CSS-animated Light Chat SVG
└── cli-themes/
    ├── claude-sunburst-dark.json       # Antigravity CLI Dark color scheme
    └── claude-sunburst-light.json      # Antigravity CLI Light color scheme
```

## Installation

### Antigravity App (v2.42.0+)

#### Option A: One-line `agy` CLI install
```bash
agy plugin install https://github.com/wuqs-net/agy-theme-sunburst
```

#### Option B: Clone directly into global plugins folder

**Windows (PowerShell):**
```powershell
git clone https://github.com/wuqs-net/agy-theme-sunburst.git "$HOME\.gemini\config\plugins\claude-sunburst"
```

**macOS / Linux:**
```bash
git clone https://github.com/wuqs-net/agy-theme-sunburst.git ~/.gemini/config/plugins/claude-sunburst
```

Then open **Plugins > Installed > Claude Sunburst** and click **Apply**.

### Antigravity CLI (`agy` v1.6.1+)

Import directly from GitHub inside `agy`:

```text
/theme import https://github.com/wuqs-net/agy-theme-sunburst/blob/main/cli-themes/claude-sunburst-dark.json
/theme import https://github.com/wuqs-net/agy-theme-sunburst/blob/main/cli-themes/claude-sunburst-light.json
```

Or copy `cli-themes/claude-sunburst-*.json` into `~/.gemini/antigravity-cli/themes/` and run `/theme`.

## Attribution & Disclaimer

- Fan-inspired community theme; **not** an official Anthropic or Google product or endorsement.
- Character concept reference: community persona **Claude 娘（Claude 大小姐）** popularized by **ZipZipPipe** and documented on Moegirlpedia. All bundled wallpapers, vector graphics, and palettes in this plugin are freshly generated / handcrafted for non-commercial personal theme customization.
- Code and configuration files are released under the [MIT License](LICENSE).
