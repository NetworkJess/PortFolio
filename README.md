# PortFolio

> **Live:** [networkjess.github.io/PortFolio](https://networkjess.github.io/PortFolio/)

Personal portfolio and homelab log. Hand-written HTML and CSS, one stylesheet, no
framework or build step. The look is the "Cyber TUI" house style — near-black terminal,
cyan and magenta accents, JetBrains Mono, scanlines — from
[cyber-tui-templates](https://github.com/NetworkJess/cyber-tui-templates).

## Pages

| File | What it is |
|---|---|
| `index.html` | Who I am, what I'm up to, projects, tools I actually use |
| `homelab.html` | The lab setup, and the **log**: real, dated entries as the lab grows |
| `dashboard-rebuild.html` | Note: rebuilding the lab dashboard, and the stale-cache bug that followed |
| `style.css` | The single stylesheet — tokens first, then components |

## Adding a log entry

The log lives in `homelab.html`, newest first. Copy one
`<article class="log-entry">…</article>` block, put it at the top of the
`<section id="log">`, and change the date, `#tag`, title and text. Keep it to what
actually happened — what was built, what broke, what changed.

## Run it locally

No build step: open `index.html` in a browser, or `python3 -m http.server 8000` in this
folder and visit <http://localhost:8000>.

## Palette

| Token | Hex | Use |
|---|---|---|
| `--bg` | `#0f0e17` | page background |
| `--card-bg` | `#161522` | panels, log entries, header |
| `--border` | `#2e2b44` | 1px borders |
| `--text-main` / `--text-muted` | `#fffffe` / `#a7a9be` | text |
| `--cyan` | `#00f0ff` | links, prompts, left edges, focus |
| `--magenta` | `#ff007f` | primary buttons, accents, cursor |
| `--ok` / `--warn` / `--bad` / `--grey` | `#00e676` / `#ffb020` / `#ff5252` / `#8b949e` | status |

## Deploy

GitHub Pages serves the `main` branch root directly — push to `main` and it deploys.
