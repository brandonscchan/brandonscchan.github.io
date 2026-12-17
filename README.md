# Brandon S.C. Chan — Personal Website

Static academic homepage for **Brandon S.C. Chan** (Department of Economics, Yale University).

## Usage

- **Edit content:** update [`index.html`](index.html) and [`css/style.css`](css/style.css).
- **Preview locally:** `python3 -m http.server 8000` and open <http://localhost:8000>.
- **Publish:** `git add -A && git commit -m "Publish academic website" && git push`

## Structure

```text
.
├── index.html         Static homepage and JSON-LD scholarly metadata
├── css/style.css      Editorial layout and typography styles
├── images/            Portrait (portrait.jpg) and BC favicons
├── files/cv.pdf       Curriculum Vitae
├── papers/            Working paper PDFs
├── llms.txt           Concise LLM summary index
├── llms-full.txt      Technical summary for AI assistants
├── robots.txt         Crawler directives
├── sitemap.xml        XML sitemap
└── .nojekyll          GitHub Pages static-site marker
```
