# Doha Feto Maternal Centre — Patient App

A bilingual (Arabic / English) IVF patient companion app for the Doha Feto Maternal Centre (مركز الدوحة للأمومة والجنين). Built as a single static `index.html` — no build step, no dependencies.

**Live demo:** see the GitHub Pages link in the repo's *About* / *Pages* settings.

## Screens

- **Splash** — clinic branding + tagline ("كل خطوة، معكِ / Every step, with you")
- **Today / Home** — cycle-stage progress, today's medication tasks (with live countdown to the next injection), "What's Normal Today", next appointment
- **Medication Detail** — Gonal-F injection guide, step-by-step instructions, reassurance, mark-as-done
- **Cycle Timeline** — the full IVF journey (Protocol → Stimulation → Trigger → Retrieval → Transfer → Result)
- **Nurse Chat** — message the nurse with quick-reply chips and auto-responses
- **Safety** — OHSS warning signs and one-tap clinic call

## Features

- Full **Arabic ⇄ English** toggle with correct RTL/LTR mirroring
- Live countdown to the 9:00 PM injection
- Stateful interactions (mark dose done, send chat replies) in plain vanilla JS
- iOS device frame (Dynamic Island, status bar, home indicator)
- Mobile-responsive: fills the viewport on phones, shows the device frame on desktop

## Run locally

It's a single static file — just open `index.html`, or serve the folder:

```bash
python -m http.server 8077
# then visit http://localhost:8077
```

## Origin

Recreated faithfully from a Claude Design (claude.ai/design) HTML/CSS/JS prototype handoff bundle.
