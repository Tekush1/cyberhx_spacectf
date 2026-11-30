<div align="center">

# 🌙 Moon Quest

**A pixel space platformer in a single HTML file. No engine, no build step, no dependencies.**

Run, jump, power up your blaster and take down the Alien King.

[![Play Now](https://img.shields.io/badge/▶_PLAY_NOW-cyberhx--spacectf.vercel.app-5b1fb0?style=for-the-badge)](https://cyberhx-spacectf.vercel.app)

![License: MIT](https://img.shields.io/badge/license-MIT-brightgreen)
![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-e34f26?logo=html5&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-0-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-ff7a2f)

<img src="docs/gameplay.png" alt="Moon Quest gameplay" width="800">

</div>

---

## ✨ Features

- 🪐 **4 worlds**: The Moon, Mars, Ice Planet and Toxic Planet, repeating as levels get harder
- 🗺️ **Endless random levels** with gaps, stairs, floating blocks and a checkpoint flag
- 👑 **Boss fight** at the end of every level
- 🔫 **5 gun upgrades**: Blaster → Rapid Fire → Twin Laser → Triple Shot → Mega Plasma
- 🦘 **Double jump**, enemy stomping and shields
- 📱 **Mobile friendly**: touch controls with no on-screen buttons, and auto-fire
- 🎵 **Synth sound effects** generated with the Web Audio API
- ⚡ **Lightweight**: one file of about 20 KB

## 📸 Screenshots

| Title screen | Boss fight |
|:---:|:---:|
| <img src="docs/title.png" alt="Title screen"> | <img src="docs/boss.png" alt="Alien King boss fight"> |

## 🎮 How to play

| Action | Keyboard | Touch |
|---|---|---|
| Move | `←` `→` or `A` `D` | Left half of the screen (outer side = back, inner side = forward) |
| Jump / double jump | `Space`, `↑` or `W` | Tap the right half |
| Fire | Hold `X` or `F` | Automatic |

**Tips**

- Stomp aliens or shoot them. Every 5 power points upgrades your gun.
- Clearing a level gives 3 power points.
- Hit a gold `+` block from below for coins and a shield.
- Collect 50 coins for an extra life.
- You must defeat the Alien King before the rocket will take off.

## 🌐 Live demo

Play it right in your browser: https://cyberhx-spacectf.vercel.app

## 🚀 Run locally

```bash
git clone https://github.com/Tekush1/cyberhx_spacectf.git
cd cyberhx_spacectf
```

Then open `index.html` in your browser. That's it.

## ☁️ Deploy your own

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Tekush1/cyberhx_spacectf)

It is a static site, so GitHub Pages and Netlify work too.

## 🧩 Code map

Everything lives in `index.html`:

| Function | What it does |
|---|---|
| `build()` | Generates a level |
| `step()` | Physics, enemies, bullets and the boss |
| `draw()` | Renders the world, HUD and banners |
| `fire()` / `gain()` | Weapons and upgrades |
| `size()` | Screen fitting and mobile rotation |
| `WORLDS` | World names and colour themes |

## 🗺️ Roadmap

- [ ] Pause button
- [ ] Mute toggle
- [ ] Saved high score
- [ ] A different boss for each world
- [ ] New enemy types and power-ups
- [ ] Background music
- [ ] Split the code into separate modules

## 🤝 Contributing

Contributions are welcome, including your first ever pull request. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">

Made by [@tekush1](https://github.com/tekush1) · If you enjoyed it, leave a ⭐

</div>
