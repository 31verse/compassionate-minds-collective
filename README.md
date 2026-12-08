# Compassionate Minds Collective

An editable, six-section, static educational website rebuilt from the design and content developed for the CMC school project. This repository contains the **new rebuild**, not an export of ChatGPT Sites' original project.

## Pages

- **Home** — Compassionate Minds Collective overview
- **Postpartum Support** — A.S.; postpartum warning signs, client-facing learning check, and personalized support-plan worksheet
- **Depression & Anxiety** — Ty’Asia Childs; youth-facing education and infographic
- **Beyond the Feed** — Cody Barrick; teen social-media algorithms, potential mental-health effects, PBS video, digital habits, and research
- **Stress Relief** — Maria Arroyo; stress education for women, infographic, self-reflection and nine-point quiz
- **Provider Resources** — A.S.; culturally responsive maternal mental-health education and podcast

All six sections are routed from one `index.html` with query parameters such as `?page=stress`. Navigation uses a shared stylesheet and shared JavaScript.

## Files

- `index.html` — HTML shell, navigation, accessibility skip link and footer
- `styles.css` — responsive teal and bold editorial styling
- `app.js` — content for each section, route rendering, educational activities, and form behavior
- `assets/*.jpg` — six optimized image assets: CMC logo, midwife photograph, depression infographic, postpartum comparison, postpartum support plan and stress infographic

The images in this repository are optimized JPEG copies of the graphics used in the rebuild. The separate ZIP supplied in ChatGPT may contain higher-resolution source versions.

## Edit a specific page

Open `app.js` and find the matching section/route (`home`, `postpartum`, `depression`, `feed`, `stress`, `providers`). Edit the page content there; all pages use the same navigation and design. Use `styles.css` for shared styles, and put new visuals in `assets/`.

## Run locally

No dependencies or build tools are required. For navigation and link testing, serve this folder over a local HTTP server:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Deploy

This is a static HTML/CSS/JavaScript website suitable for GitHub Pages. In GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**, if available for the repository and plan. GitHub Pages availability for private repositories depends on the account/plan; the repository is currently private.

The original published ChatGPT Sites URL remains separate; pushing code here **does not** update that existing hosted site automatically.

## Important notes

- Educational tools are self-guided and not diagnostic tests. The postpartum knowledge check is a learning activity, not a clinical assessment.
- Verify each external podcast, video, references and resource link before public submission.
- Do not commit personal health information or private form responses.
