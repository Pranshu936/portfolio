# Pranshu Kumar — Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-Visit_Site-111111?style=for-the-badge&logo=github&logoColor=white)](https://pranshu936.github.io/portfolio/)
[![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?style=for-the-badge&logo=css&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)](https://developer.mozilla.org/docs/Web/JavaScript)

A cinematic personal portfolio for **Pranshu Kumar** — Software Engineer, backend builder, and AI application developer.

**[Explore the live website →](https://pranshu936.github.io/portfolio/)**

The experience combines a scroll-driven visual portfolio with an interactive developer terminal, letting visitors explore the work in the format that feels right to them.

---

## Choose Your Experience

### 01 — Visual Portfolio

A richly animated website featuring:

- Scroll-linked section transitions
- A fluid WebGL hero
- An interactive 3D character
- 3D laptop and terminal transition
- Project showcase ring
- Physics-powered technical skill toolbox
- Ambient, opt-in Web Audio
- Responsive navigation and reduced-motion support

### 02 — Developer Terminal

Boot the PK-1100 laptop and explore Pranshu's profile through a custom terminal interface.

```text
ls
cd projects
cat
resume
github
linkedin
help
```

The terminal includes a virtual résumé-based filesystem and quick commands for the portfolio's important links.

---

## About

Pranshu is studying:

- **B.Tech in Computer Science** at Parul University
- **BS in Data Science** at IIT Madras

His work sits at the intersection of **backend systems, AI applications, RAG pipelines, and full-stack development** — with particular experience building secure MCP integrations and connecting AI agents to real-world tools.

---

## Highlights

| Metric | Value |
| --- | ---: |
| B.Tech CGPA | 8.54 |
| IIT Madras CGPA | 7.04 |
| DSA problems solved | 1400+ |
| Projects worked on | 60+ |

---

## Featured Work

- **Pandas Docs Assistant** — RAG chatbot using FAISS, QLoRA fine-tuned Mistral-7B, and Gradio
- **vsf-mcp** — MCP server for authenticated ServiceNow VSF access using OAuth 2.0 and PKCE
- **Brain OS** — AI knowledge and memory system with semantic search and contextual retrieval
- **Study Room** — Real-time study platform built with Django and SQLite
- **Agentic SDLC** — AI-assisted test generation, coverage estimation, scans, and test-data workflows

---

## Technology Toolbox

**Languages**

`Python` `Java` `C++` `C` `JavaScript` `HTML & CSS`

**Frameworks**

`FastAPI` `Django` `Flask` `Gradio`

**AI & Data**

`MCP` `RAG` `FAISS` `QLoRA` `PyTorch` `scikit-learn` `Pandas` `NumPy` `Matplotlib`

**Databases & Tools**

`PostgreSQL` `MySQL` `MongoDB` `SQLite` `Jupyter` `OAuth 2.0`

---

## Built With

- **HTML5, CSS3, and modern JavaScript**
- **GSAP + ScrollTrigger** for timeline and scroll choreography
- **Lenis** for smooth scrolling
- **Three.js** for the WebGL scenes and 3D elements
- **Matter.js** for interactive physics
- **Web Audio API** for optional generative ambience
- **Web3Forms** for the contact form

All third-party libraries are loaded from CDNs. The site has no framework or build step.

---

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Pranshu936/portfolio.git
cd portfolio
```

Start a local static server:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Project Structure

```text
.
├── index.html       Main visual portfolio
├── styles.css       Portfolio layout and animations
├── main.js          Navigation, motion, and section behavior
├── hero-gl.js       WebGL hero shader
├── character.js     Interactive 3D character
├── laptop.js        3D laptop experience
├── crack.js         Laptop-screen crack effect
├── audio.js         Generative ambient audio
├── terminal.html    Developer terminal page
├── terminal.js      Terminal commands and virtual filesystem
├── terminal.css     Terminal styling
└── assets/          Images, social preview, and resume.pdf
```

---

## Deployment

The portfolio is deployed with **GitHub Pages** from the `main` branch.

After pushing changes:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

GitHub Pages will publish the updated site at:

**https://pranshu936.github.io/portfolio/**

---

## Editing

- Update portfolio copy and links in `index.html`
- Update terminal commands and profile files in `terminal.js`
- Replace the downloadable résumé at `assets/resume.pdf`
- Update styles in `styles.css` and `terminal.css`
- Add or adjust scroll and interaction behavior in `main.js`

---

## Accessibility & Performance

- Honors `prefers-reduced-motion`
- Includes keyboard and skip-navigation support
- Provides a static fallback when JavaScript or GSAP is unavailable
- Uses CSS poster fallbacks when WebGL is unavailable
- Caps WebGL pixel ratios and pauses off-screen or hidden-tab canvases
- Lazy-loads portfolio images

---

## Connect

- **Portfolio:** [pranshu936.github.io/portfolio](https://pranshu936.github.io/portfolio/)
- **GitHub:** [@Pranshu936](https://github.com/Pranshu936)
- **LinkedIn:** [pranshu-kumar-iitm](https://www.linkedin.com/in/pranshu-kumar-iitm)
- **Email:** [ipranshukumar26@gmail.com](mailto:ipranshukumar26@gmail.com)
