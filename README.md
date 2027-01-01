<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-dark.svg">
    <img src="./docs/assets/logo-light.svg" alt="CaptchaKraken" width="140" height="140">
  </picture>
</p>

<h1 align="center">CaptchaKraken</h1>

<p align="center">
  <b>A captcha solver for browser automation.</b><br>
  Hand it a page: it finds the captcha, reads it with a vision model, and clicks, drags or types through to a token.
</p>

## Models

| Model | Size | Runs on | Live solves | Stills solved |
|---|---|---:|---:|
| **Abyss V3** (our best) | – | hosted API, every account | **87%** | **92%** |
| **Midnight V2** (self-hosted default) | 4B | 8 GB GPU | 74% | 78% |
| **Twilight V2** | 2B | 8 GB GPU | 75% | 76% |
| **Sunlight V2** (`fetch` skips it for now) | 0.8B | 8 GB GPU | 68% | 58% |

Measured 2026-12-27 with CaptchaKraken 5.4.1 (beta), every model on the same puzzles. **Live solves**: the client solving 179 kinds of captcha in a real browser, one attempt each, on pages rebuilt from real captures, so a point or two is noise. **Stills solved**: the model alone on 1,313 captured boards, one answer each. Results by type of puzzle: captchakraken.com/benchmarks.

## Watch it work

<table>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/island_never_visited.webp" width="200" alt="The island the animal never visited, solved live"><br><sub><b>The island the animal never visited</b> · 30/36 · 29.9 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/icon_different.webp" width="200" alt="The icon that is different, moving, solved live"><br><sub><b>The icon that is different, moving</b> · 6/6 · 46.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/jumps_highest.webp" width="200" alt="The character who jumps highest, solved live"><br><sub><b>The character who jumps highest</b> · 34/34 · 31.6 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/fix_the_pattern.webp" width="200" alt="Drag the piece that fixes the pattern, solved live"><br><sub><b>Drag the piece that fixes the pattern</b> · 1/1 · 32.5 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/x_inside_both_shapes.webp" width="200" alt="Drag the X inside both shapes, solved live"><br><sub><b>Drag the X inside both shapes</b> · 28/30 · 23.1 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/segments_complete_line.webp" width="200" alt="Drag the segment that completes the line, solved live"><br><sub><b>Drag the segment that completes the line</b> · 27/30 · 7.9 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/astronaut_to_spaceship.webp" width="200" alt="Drag the astronaut to the spaceship, solved live"><br><sub><b>Drag the astronaut to the spaceship</b> · 14/19 · 13.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/drag_icon_where_it_fits.webp" width="200" alt="Drag the icon to where it fits, solved live"><br><sub><b>Drag the icon to where it fits</b> · 16/16 · 9.8 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/scattered_scene_hot_cold.webp" width="200" alt="Drinks that can be hot or cold, solved live"><br><sub><b>Drinks that can be hot or cold</b> · 37/37 · 14.5 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/rings_not_linked.webp" width="200" alt="The rings not linked to the circle, solved live"><br><sub><b>The rings not linked to the circle</b> · 30/36 · 29.9 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/foods_eaten_hot.webp" width="200" alt="Foods usually eaten hot, solved live"><br><sub><b>Foods usually eaten hot</b> · 27/30 · 7.9 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/identical_elements.webp" width="200" alt="The elements that are identical, solved live"><br><sub><b>The elements that are identical</b> · 37/37 · 14.3 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/animal_icon_different.webp" width="200" alt="The animal icon that is different, solved live"><br><sub><b>The animal icon that is different</b> · 14/19 · 13.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/partly_blocked_by_line.webp" width="200" alt="The animal partly blocked by a line, solved live"><br><sub><b>The animal partly blocked by a line</b> · 14/19 · 13.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/two_matching_shapes.webp" width="200" alt="The two matching shapes, solved live"><br><sub><b>The two matching shapes</b> · 14/19 · 13.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/grid_animal_can_fly.webp" width="200" alt="Grid: the animal that can fly, solved live"><br><sub><b>Grid: the animal that can fly</b> · 2/2 · 7.4 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/grid_moves_like_example.webp" width="200" alt="Grid: animals that move like the example, solved live"><br><sub><b>Grid: animals that move like the example</b> · 4/4 · 8.7 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/grid_fits_in_pocket.webp" width="200" alt="Grid: what fits in a pocket, solved live"><br><sub><b>Grid: what fits in a pocket</b> · 3/11 · 24.3 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/boards/grid_made_of_wood.webp" width="200" alt="Grid: objects made of wood, solved live"><br><sub><b>Grid: objects made of wood</b> · 5/5 · 7.1 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_shuffle.webp" width="200" alt="DingXiang shuffled tiles, solved live"><br><sub><b>DingXiang shuffled tiles</b> · 6/6 · 5.9 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/geetest_iconcrush.webp" width="200" alt="GeeTest icon crush, solved live"><br><sub><b>GeeTest icon crush</b> · 6/6 · 6.1 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/geetest_gobang.webp" width="200" alt="GeeTest gobang, solved live"><br><sub><b>GeeTest gobang</b> · 6/6 · 6.3 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/yidun_iconclick.webp" width="200" alt="Icons in order (NetEase Yidun), solved live"><br><sub><b>Icons in order (NetEase Yidun)</b> · 6/6 · 7.8 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/yidun_pictureclick.webp" width="200" alt="Characters in order (NetEase Yidun), solved live"><br><sub><b>Characters in order (NetEase Yidun)</b> · 6/6 · 7.7 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/yidun_word_order.webp" width="200" alt="NetEase Yidun word order, solved live"><br><sub><b>NetEase Yidun word order</b> · 3/3 · 15.3 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/yidun_spatial_reasoning.webp" width="200" alt="NetEase Yidun spatial reasoning, solved live"><br><sub><b>NetEase Yidun spatial reasoning</b> · 3/3 · 5.8 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_space.webp" width="200" alt="DingXiang 3D shapes, solved live"><br><sub><b>DingXiang 3D shapes</b> · 6/6 · 3.7 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_difference.webp" width="200" alt="DingXiang odd one out, solved live"><br><sub><b>DingXiang odd one out</b> · 6/6 · 4.1 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_font.webp" width="200" alt="DingXiang font, solved live"><br><sub><b>DingXiang font</b> · 6/6 · 4.7 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_area.webp" width="200" alt="DingXiang largest area, solved live"><br><sub><b>DingXiang largest area</b> · 6/6 · 5.1 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/recaptcha_4x4.webp" width="200" alt="reCAPTCHA 4×4, solved live"><br><sub><b>reCAPTCHA 4×4</b> · 14/14 · 6.6 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/recaptcha_3x3.webp" width="200" alt="reCAPTCHA 3×3, solved live"><br><sub><b>reCAPTCHA 3×3</b> · 20/22 · 6.5 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/recaptcha_3x3_fade.webp" width="200" alt="reCAPTCHA 3×3 dynamic, solved live"><br><sub><b>reCAPTCHA 3×3 dynamic</b> · 4/4 · 18.7 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/geetest_abstract_grid.webp" width="200" alt="GeeTest abstract image grid, solved live"><br><sub><b>GeeTest abstract image grid</b> · 3/3 · 37.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/tencent_slide.webp" width="200" alt="Tencent slide jigsaw, solved live"><br><sub><b>Tencent slide jigsaw</b> · 6/6 · 6.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/geetest_slide.webp" width="200" alt="GeeTest slide jigsaw, solved live"><br><sub><b>GeeTest slide jigsaw</b> · 6/6 · 7.7 s</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/dingxiang_jigsaw.webp" width="200" alt="DingXiang tilted jigsaw, solved live"><br><sub><b>DingXiang tilted jigsaw</b> · 6/7 · 12.5 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/dingxiang_rotate.webp" width="200" alt="DingXiang rotate (WIP), solved live"><br><sub><b>DingXiang rotate (WIP)</b> · 6/18 · 11.2 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/human_press_and_hold.webp" width="200" alt="HUMAN press and hold, solved live"><br><sub><b>HUMAN press and hold</b> · 3/3 · 31.5 s</sub></td>
    <td align="center" valign="top" width="25%"><img src="./docs/assets/demo/takes/funcaptcha_claw_machine.webp" width="200" alt="FunCaptcha claw machine (WIP), solved live"><br><sub><b>FunCaptcha claw machine (WIP)</b> · 6/13 · 9.5 s</sub></td>
  </tr>
</table>

Live solves with the pointer drawn in, idle time cut. Each caption is solved/attempts and median solve time for the recording run the clip comes from.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [CaptchaKraken-x64.7z](../../releases) | Extract → launch CaptchaKraken |
| **Linux x64** | [CaptchaKraken-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [CaptchaKraken-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Usage

```typescript
import { chromium } from 'playwright';
import { CaptchaKrakenSolver } from 'captchakraken';
const page = await (await chromium.launch()).newPage();
await page.goto('https://www.google.com/recaptcha/api2/demo');
await new CaptchaKrakenSolver().solve(page);
```

```python
from playwright.sync_api import sync_playwright
from captchakraken import PageSolver
with sync_playwright() as p:
    page = p.chromium.launch().new_page()
    page.goto("https://www.google.com/recaptcha/api2/demo")
    print(PageSolver().solve(page).is_solved)
```

```python
from playwright.async_api import async_playwright
from captchakraken import AsyncPageSolver
async with async_playwright() as p:
    page = await (await p.chromium.launch()).new_page()
    await page.goto("https://www.google.com/recaptcha/api2/demo")
    print((await AsyncPageSolver().solve(page)).is_solved)
```

### In an AI agent

OpenClaw, Hermes, Claude Code or any agent that drives a Chromium can hand CaptchaKraken that browser: it attaches over CDP, solves the captcha in the tab, and detaches, leaving the agent on the solved page. Add the MCP server and the agent gets a `solve_captcha` tool.

Or run the same solve from a shell, where `--url-contains` picks the tab when several are open:

```bash
npx -y -p captchakraken@5.5.0 -p playwright-core@1.66.0 captchakraken attach --cdp http://127.0.0.1:9222 --url-contains login
```

In code, `solveOverCdp(cdpUrl)` (TypeScript, with `playwright-core`) and `solve_over_cdp(cdp_url)` (Python, with the `attach` extra) do the same.

## Credits

Pointer paths come from cursory by Vinyzu, played through myuri and its TypeScript port `@jwriter20/myuri` on cursory-js. All are LGPL-3.0-or-later and installed as ordinary dependencies; see NOTICE. The models are fine-tuned from Qwen3.5 (0.8B, 2B and 4B).

## License

LGPL-3.0-only. Use it lawfully and within the terms of the sites you automate.
