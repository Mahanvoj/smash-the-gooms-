# 💥 SMASH THE GOONS! — 3D Living Comic Action

![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=three.js)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.0-00B4D8?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural_Synth-E91E63?style=for-the-badge)
![Single File](https://img.shields.io/badge/Architecture-Single_HTML_File-FFD60A?style=for-the-badge)

**SMASH THE GOONS!** is a fast-paced, 3D cel-shaded brawler set inside a living Silver-Age comic book. Blast rogue bots with dual ink-blasters, shatter riot shields, deflect enemy projectiles with a 3-hit melee combo, chain **SS-Rank Style Combos**, and battle across 3 distinct comic issues!

### 🎮 [PLAY LIVE ON GITHUB PAGES](https://mahanvoj.github.io/smash-the-goons-/)

---

## ✨ Key Features

* **🎨 Authentic Living Comic Aesthetics:** Custom 4-band stepped cel-shading, Ben-Day halftone textures, watertight inverted-hull ink outlines, dynamic speed lines, and 3D comic onomatopoeia popups (`ZAP!`, `POW!`, `KAPOW!!`, `DEFLECT!!`).
* **⚔️ Fluid Combat & Deflect System:**
  * **Dual Ink-Blasters:** Rapid-fire alternating blasters with smart crosshair target-lock and upgradeable **Turbo Tri-Shot**.
  * **3-Hit Melee Smash & Parry:** Left Hook → Right Cross → 360° Spin Kick that breaks energy shields and **deflects incoming lasers and mortar bombs** right back at enemies!
  * **ZAP-Overdrive Finisher:** Fill the Overdrive meter to unleash a screen-shaking CMYK shockwave with comic-panel border slams.
* **📖 3 Playable Comic Issues (Levels):**
  1. **Issue #1 — Panel Boulevard:** Sunlit city street brawl featuring bouncy `BOING!` Spring Pads and chain-reaction explosive barrels.
  2. **Issue #2 — Neon Rooftops:** Twilight cyber-comic skyline with Updraft Wind Fans and high-altitude **Ring-Out K.O. chasms**.
  3. **Issue #3 — The Ink Factory:** Industrial printing press arena with live Conveyor Belts, slamming Hydraulic Ink Presses (`SQUISH!!`), and a multi-phase boss battle against **Dr. Halftone's Mecha-Press**.
* **🎸 Procedural Web Audio & Funk-Rock BGM:** Zero external audio assets—all sound effects and 3 distinct issue-specific funk-rock soundtracks are synthesized in real time using the Web Audio API.
* **📱 Cross-Platform Controls:** Full desktop mouse/keyboard support (with Pointer Lock) plus responsive on-screen touch controls for mobile devices.

---

## 🕹️ Controls

| Action | Desktop (Keyboard & Mouse) | Mobile / Touch |
| :--- | :--- | :--- |
| **Move** | `W` `A` `S` `D` or `Arrow Keys` | On-screen D-Pad |
| **Jump / 360° Flip** | `Space` (Press twice for double-jump flip) | `JUMP` Button |
| **Dual Blasters** | `Left-Click` or `J` / `Z` | `ZAP!` Button |
| **3-Hit Melee / Deflect** | `Right-Click` or `K` / `X` | `SMASH!` Button |
| **Dash Bash** | `Shift` | `DASH` Button |
| **Panel Finisher (100% OD)** | `F` or `R` | `OVERDRIVE!` Button |
| **Orbit Camera** | `Mouse` or `Q` / `E` | — |
| **Pause / Mute SFX** | `P` (Pause) • `M` (Mute SFX) | Top-right HUD buttons |

---

## 🤖 Enemy Roster

* **Scrap-Goon:** Agile melee and ranged foot soldiers.
* **Hover Zap-Drone:** Airborne sniper drones that telegraph shots with a red targeting laser.
* **Shield Bouncer-Bot:** Heavy units equipped with frontal cyan energy shields—smash them with melee attacks to trigger a **Guard Break**!
* **Boom-Brute:** Armored heavyweights that launch arcing mortar bombs.
* **Boss — Dr. Halftone's Mecha-Press:** A two-phase mechanical monstrosity featuring mortar volleys, jumpable shockwave stomps, a 360° sweeping laser, and an overheat vulnerability window.

---

## 🚀 Running Locally

No build tools, bundlers, or dependencies required! Simply clone the repository and open `index.html` in any modern web browser:

```bash
git clone [https://github.com/Mahanvoj/smash-the-goons-.git](https://github.com/Mahanvoj/smash-the-goons-.git)
cd smash-the-goons-
