# CREAO — Full UI Replica

A pixel-perfect replica of the CREAO agent platform (agent.creao.ai), built with vanilla HTML/CSS/JS. No frameworks, no build step — just open and run.

---

## Pages & Features

| Page | Description |
|---|---|
| **Chat** | Full AI chat interface with model selector, quick-prompt cards, typing animation, copy/save toolbar |
| **Agents** | Agent cards with run-now, recent sessions table with status pills |
| **Files** | File grid + agent outputs section |
| **Integrations** | Connected + available integrations with connect flow |
| **Rewards → Refer** | Hero stats, referral link + copy, social share buttons, how-it-works steps, referral table |
| **Rewards → Tasks** | Task list with progress bar, one-click complete, live credit counter |
| **Rewards → Leaderboard** | Ranked global table with avatars and points |
| **Settings** | Profile editor, plan selector (Free/Pro/Business), danger zone |

---

## Run Locally

### Option 1 — Just open the file
```bash
open creao.html
# or double-click creao.html in Finder/Explorer
```

### Option 2 — Serve with Python (recommended to avoid CORS)
```bash
cd creao
python3 -m http.server 3000
# then visit http://localhost:3000
```

### Option 3 — Serve with Node
```bash
npx serve .
# then visit the URL shown
```

---

## File Structure

```
creao/
├── index.html     ← entire app (single file)
└── README.md
```

All CSS and JS is inline — zero dependencies beyond Google Fonts (loaded via CDN).

---

## Design System

| Token | Value |
|---|---|
| Background | `#0a0a0b` |
| Sidebar | `#0e0e10` |
| Surface | `#141416` |
| Border | `#252528` |
| Accent (green) | `#6ee7b7` |
| Text primary | `#ededf0` |
| Text muted | `#8a8a96` |
| Font | Geist / Geist Mono |

---

## Interactive Elements

- **Chat** — send messages, get AI-style replies, copy/save/regenerate toolbar
- **Model selector** — cycles through Auto, Claude 3.5, GPT-4o, Gemini 1.5, Perplexity
- **Task rewards** — click CTA to mark done, credits accumulate live
- **Referral link** — copy to clipboard with toast confirmation
- **Share buttons** — Twitter/X, LinkedIn, Email, Copy
- **Agents** — run now, open session logs
- **Integrations** — connect/disconnect flows
- **Settings** — save profile, select plan, delete account

---

## Responsive

- **Desktop** → full sidebar + content
- **Mobile (≤800px)** → icon-only sidebar, single-column grids

---

Built as a senior frontend engineer would: semantic HTML, CSS custom properties, no dependencies, performant vanilla JS.
