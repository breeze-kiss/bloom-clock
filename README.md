# Bloom Clock

A one-touch orbit timing arcade game. A seed circles a sleeping core; tap when it enters the glowing arc, keep the chain alive, and choose a new growth every five blooms.

- Single HTML file, no build step, no dependencies, no external assets.
- Desktop keyboard/mouse and mobile touch are both supported.
- High score, total runs, total blooms, selected palette and muted preference are saved locally.
- Play by opening `bloom-clock.html` directly, or use the GitHub Pages entry `index.html`.
- Online build: https://breeze-kiss.github.io/bloom-clock/
- Source repository: https://github.com/breeze-kiss/bloom-clock

## Why this game for the one-week task

The internship asks for a complete, playable web game with a clear idea, not a large systems-heavy project. Public market signals favor short sessions and lightweight progression:

- Hypercasual games continued to gain downloads and engagement, while hybridcasual showed stronger revenue growth in recent market reports. [PocketGamer.biz](https://www.pocketgamer.biz/what-happened-to-hypercasual-the-markets-evolution-over-the-past-year/)
- Puzzle and casino categories still account for most casual-game revenue, and arcade/puzzle hybrids remain a common high-performing direction. [AppMagic](https://appmagic.rocks/research/casual-report-2025)
- HTML5 web-game releases grew rapidly, making a dependency-free browser build easier to distribute and review. [GameLook](http://www.gamelook.com.cn/2025/08/575685/)

Bloom Clock deliberately uses one core input. Its depth comes from timing quality, chain scoring, timer pressure and a short roguelike growth choice every five blooms. This avoids stacking unrelated systems such as crafting, building, inventory and multiple enemies, which would increase bug surface and testing time in one week.

## Controls

| Input | Action |
| --- | --- |
| Tap / click / Space / Enter | Attempt the current bloom |
| P / Esc / Pause button | Pause or resume |
| `1` `2` `3` on the upgrade screen | Choose an upgrade |
| Mobile touch | Tap anywhere on the game board |

## Rules

- The seed travels around the core. The wide glowing arc is the successful timing window.
- The narrower inner mark is a **Perfect** hit and awards more points.
- An early or late tap breaks the current chain, but does not immediately remove a life.
- If the small countdown ring reaches zero, one life is lost unless a shield is available.
- A shield absorbs a timeout without breaking the chain.
- Every five successful blooms opens a three-choice upgrade screen.
- The orbit gradually speeds up and the timing window narrows.
- There are three lives at the start; Extra Seed and Bark Shield upgrades can increase survival.

## Upgrade pool

| Upgrade | Effect | Maximum level |
| --- | --- | --- |
| Wider Light | Timing arc becomes 16% wider per level | 4 |
| Slow Orbit | Seed speed decreases by 8% per level | 4 |
| Golden Nectar | Score gain increases by 20% per level | 5 |
| Extra Seed | Gain one life and increase maximum lives | 2 |
| Bark Shield | Gain one shield | 2 |
| Resonance | Chain bonus grows faster | 4 |

If every upgrade is maxed, the third choice becomes an instant 250-point Star Dust reward.

## Scoring

The first successful bloom gives 10 points, or 20 for Perfect. The chain multiplier grows with consecutive hits:

```text
score gain = base points × (1 + min(chain - 1, 25) × (0.04 + resonance level × 0.008))
           × (1 + golden nectar level × 0.2)
```

A run ends when all lives are lost. The best score and unlocked palettes are stored in `localStorage`.

## Technical implementation

- Native HTML, CSS and JavaScript in one file.
- Canvas 2D rendering with device-pixel-ratio scaling and responsive resize handling.
- Fixed visual state plus frame-based movement; delta time is clamped to avoid large jumps after tab switching.
- Procedural background, orbit rings, petals, particles, ripples, floating score text and screen shake.
- Web Audio sound effects are synthesized at runtime and start only after a user gesture.
- `prefers-reduced-motion` reduces particles and screen shake.
- Pause automatically triggers when the tab is hidden.
- No network requests, CDN libraries, fonts, images or audio files are required.

## Local run

Double-click `bloom-clock.html`.

Alternatively, from the project folder:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080/`.

## Deployment

For GitHub Pages, publish the folder contents and use `index.html` as the root entry. `index.html` is a copy of the playable file. The source archive excludes `.git` and temporary deployment files.

## Version

**v1.0** — first complete deliverable: menu, tutorial, mobile and keyboard input, scoring, chain, timer, lives, shields, upgrades, pause, game-over stats, palette unlocks, local save and synthesized audio.
