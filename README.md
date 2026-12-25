# Nitrox

The source for [Nitrox](https://nitroxhq.github.io), an independent technology studio making tools that give your time and data back, while making technology feel fun again.

This repository contains the studio website: a small, mostly static site built with plain HTML, CSS, and JavaScript.

## Development

There is no build step or package manager required for the website.

Clone the repository and start a local HTTP server from its root:

```bash
git clone https://github.com/nitroxhq/nitroxhq.github.io.git
cd nitroxhq.github.io
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Use a local server rather than opening `index.html` directly with `file://`: the shared navigation is loaded from `navbar.html` with JavaScript, and browsers restrict that kind of request from local files.

## Project structure

| File or directory | Purpose |
| --- | --- |
| `index.html` | Homepage markup |
| `about.html`, `mission.html` | Studio information |
| `projects.html` | Project directory |
| `community.html` | Community information |
| `navbar.html` | Shared site navigation |
| `styles.css` | Shared styles, design tokens, and navigation |
| `home.css` | Homepage-specific styles |
| `win.css`, `bsod-styles.css` | Blue-screen layout and theme |
| `script.js` | Shared navigation loading and interactions |
| `assets/` | Fonts and other static assets |
| `.dev/DESIGN.md` | Design decisions and visual system notes |
| `.dev/WORKLOG.md` | Development notes and implementation history |

Other standalone pages and their styles/scripts live alongside these files.

## Making changes

- Keep shared navigation changes in `navbar.html` and its related styles/behavior in `styles.css` and `script.js`.
- Put homepage-only presentation in `home.css`; avoid changing shared rules when a page-specific override is enough.
- Reuse the existing CSS custom properties (design tokens) before introducing duplicate colors, typography, or spacing values.
- Check narrow layouts as well as desktop widths when changing page structure or styles.

## Deployment

The site is configured for Vercel. The repository's `main` branch is the production source; pushes to the connected production branch are deployed by Vercel.
