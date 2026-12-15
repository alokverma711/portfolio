# Alok Verma — Portfolio

An interactive 3D WebGL portfolio built with Three.js: an architectural atrium scene, particle-morphing project sculptures, spatial camera transitions, and an integrated About/Contact view.

**Live:** https://m-yself.vercel.app

---

## About

- **Name:** Alok Verma
- **Role:** Designer & Full-Stack Developer
- **Location:** Bhopal, IN
- **Email:** alokverma072005@gmail.com
- **Links:** [GitHub](https://github.com/alokverma711) · [LinkedIn](https://www.linkedin.com/in/alok-verma-5253b3330/) · [X](https://x.com/AlokVerma711)

---

## Featured Projects

| Slot | Project | Focus | Link |
|---|---|---|---|
| 1 | **ORCA** | Multi-agent maritime intelligence (SIH 2026 · Python, LangGraph, FastAPI) | [repo](https://github.com/alokverma711/ORCA) |
| 2 | **CodeSphere** | Turn a GitHub repo into an interactive code map (React, Node.js, PostgreSQL) | [repo](https://github.com/alokverma711/CodeSphere-2.0) |
| 3 | **Sketch** | Personal Three.js sketches and shader studies (Three.js, GLSL) | [demo](https://sketch-threejs-six.vercel.app/) |
| 4 | **Solar.S** | A solar system modeled to real astronomical scale (Three.js, WebGL) | [demo](https://space-rouge-one.vercel.app) |

---

## Local Preview

Zero build step required:

```sh
python3 serve.py
```

Open `http://localhost:8779/`. Pass a port to override: `python3 serve.py 5000`.

---

## Structure

| Path | Purpose |
|---|---|
| `portfolio.config.json` | **Single source of truth** for identity, about page, and the 4 projects |
| `scripts/apply-config.mjs` | Applies `portfolio.config.json` to the HTML, JS bundles, SVGs, and SEO files |
| `media/` | Still images for each of the 4 project showcases (`s1.webp`, `s1.sm.webp`) |
| `models/atrium/` | 3D GLB scene, vegetation, and baked lightmaps |
| `favicon.svg`, `projects/Bynar logo.svg` | "AV" monogram (drives the 3D sculpture for slot 3) |
| `serve.py` | Local static SPA server (`python3 serve.py [port]`, default `8779`) |

To update content, edit `portfolio.config.json`, then run:

```sh
node scripts/apply-config.mjs
```

---

## Deploy

This is a static SPA. Deploy the root directory directly to **Vercel**, **Netlify**, **Cloudflare Pages**, or **GitHub Pages** (with SPA fallback to `index.html`).

---

## Credits & License

- Template tooling and configuration scripts are licensed under the [MIT License](./LICENSE).
- Original 3D atrium design, WebGL scene, and 3D assets by Brice Deguigne (`bricelab.dev`).
