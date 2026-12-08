# Pranshu Kumar — Portfolio

**Live:** https://gouravv015.github.io/pranshu-portfolio/

A portfolio for **Pranshu Kumar**, Software Engineer. Visitors first pick how to explore it:

- **01 — Website:** a cinematic, scroll-driven portfolio.
- **02 — Terminal:** a developer terminal. Boot it by clicking a 3D 1980s-style laptop, then explore Pranshu's résumé with `ls`, `cd` and `cat`.

It's built with plain HTML, CSS and JavaScript modules, with no framework and no build step.

Designed and developed by **Gourav**.

---

## What's inside

| Part | What it does | Code |
|---|---|---|
| **Choose your experience** | The opening screen. The PK-1100, an original 3D laptop, powers on, and your real keyboard types on its screen. | `main.js`, `laptop.js`, `crack.js` |
| **Hero** | A full-screen shader of flowing blue "silk" light that bends toward the cursor. | `hero-gl.js` |
| **Character** | Pranshu as a jelly character you can grab and stretch. He springs back, and his face reacts. | `character.js` |
| **About / Experience / Work** | Scroll-choreographed sections with split-text headings and project cards. | `main.js`, `styles.css` |
| **Toolbox** | Throwable skill blocks with real physics. matter.js loads only when you get close. | `main.js` |
| **Contact** | Closing call to action and links. | `index.html` |
| **Sound** | Optional generative ambient sound and chimes. It's created only after you switch it on. | `audio.js` |
| **Terminal** | A tiny virtual filesystem built from the résumé, as a separate page. | `terminal.html`, `terminal.js`, `terminal.css` |

## Tech

- **GSAP 3.12 + ScrollTrigger:** scroll choreography.
- **Lenis:** the only smooth-scroll engine, wired into ScrollTrigger.
- **three.js 0.160:** the hero shader, the character and the laptop.
- **matter.js 0.19:** the toolbox physics, loaded on demand.
- **Web Audio API:** generative sound, opt-in.

All libraries load from a CDN.

### Accessibility and performance

- Respects `prefers-reduced-motion`.
- If GSAP fails to load, a complete static page is shown.
- WebGL canvases cap their pixel ratio and pause when off-screen or the tab is hidden.
- If WebGL isn't available, a CSS poster image stays in its place.

## Project structure

```
index.html      the portfolio: choice screen and every section
styles.css      portfolio styles
main.js         smooth scroll, choice screen, section motion, toolbox physics
hero-gl.js      hero light-field shader
character.js    the jelly character
laptop.js       the 3D laptop on the choice screen
crack.js        the cracked-LCD effect on the laptop screen
audio.js        ambient sound
terminal.html   the developer terminal page
terminal.js     terminal commands and virtual filesystem
terminal.css    terminal styles
assets/         images, résumé PDF, social preview image
```

## Run it locally

Serve the folder with any static server, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Editing content

- **Website copy:** `index.html`.
- **Terminal files and contact links:** the top of `terminal.js`.
- **Résumé:** replace `assets/Pranshu-Kumar-Resume.pdf`.

## Deploying

GitHub Pages serves the `main` branch root. Push to `main` and the site updates in a minute or two.

## Credits

- GSAP, Lenis, three.js and matter.js belong to their respective authors.
- Content comes from Pranshu's résumé.
