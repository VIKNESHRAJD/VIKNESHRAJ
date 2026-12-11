# Beyond the Known — Vikneshraj D

An original, immersive portfolio inspired by cinematic particle storytelling and interactive constellations. Version 2.0.0. Static HTML, CSS and JavaScript; no dependency installation or API key required.

## Run locally

Extract the ZIP, open Terminal in the extracted folder, and run:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. Stop with Ctrl+C.

## Deploy on GitHub Pages

Copy `index.html`, `style.css`, `app.js`, `.nojekyll` and `README.md` to the root of your `vikneshrajd.github.io` repository. Commit and push. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`. For an existing website, save a backup branch first.

## Customize

- `app.js`: project content, research and skills, guide responses, story slides and generated point clouds.
- `index.html`: biography, conference details and email links.
- `style.css`: typography, responsive layout and colors.

## Limitations

The animated abstract brain is procedural, not a portrait of Vikneshraj. The 3D scene uses perspective projection on Canvas 2D, not WebGL/Three.js; it works without a graphics library. Narration uses the browser's installed speech synthesis voices (not the owner's recorded voice). The guide is a local keyword-based FAQ, not an LLM. GitHub data is public and may be limited by API availability. No private API keys, analytics, or conversation storage are included. Conference details are as supplied; DOI/publication status not independently verified. Review skill and project descriptions before publication.
