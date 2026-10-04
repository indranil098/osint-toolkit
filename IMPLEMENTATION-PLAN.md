# Implementation Plan: VeilTrace Workbench (formerly Zero-Trace)

## What we are building (in one sentence)

A recon tool for investigators and CTF players that runs **entirely inside your browser** — no server, no accounts, no logs — where every finding drops onto a live investigation graph you can pivot from, and everything is saved locally on your own machine.

---

## How it is different from other OSINT projects

Almost every OSINT project out there looks the same: type something into a form, get back a boring table of results, maybe an AI writes a summary at the end. Ours is different in four real ways:

**1. It never touches a server (the privacy angle)**
When you use online OSINT tools, *their* servers log your searches. You leave a trail while investigating someone else's trail. Our tool fires every query straight from the browser and saves results only on your machine. Your investigations stay yours. This isn't a gimmick — for real investigators and CTF players, not leaking your own footprint is a genuine feature nobody else offers.

**2. You investigate on a graph, not in forms**
Every finding becomes a dot on an endless canvas. A domain becomes a node, its subdomains become nodes around it, emails found in certificates connect to it with lines. Click any node and run the next search *from that node* ("pivot deeper"). You literally watch the picture of a person or company build itself. This mirrors how real analysts actually work — and no free tool does it.

**3. Every finding keeps its evidence**
Each node remembers where it came from: which source, when, and a snippet of the raw response. When you export a report at the end, it includes this proof trail. Most tools just dump results; ours makes them auditable.

**4. Smart matching first, AI only where needed**
We link findings together with plain code rules first (same email appearing under two usernames = connected, instantly, free). AI is called only for fuzzy judgment calls ("are these two accounts likely the same person?"). This keeps it fast, cheap, and reliable — instead of the common approach of throwing everything at ChatGPT and hoping.

---

## The features

### Phase 1 — Foundation + Domain Recon (the demo-maker)
| Feature | What it does |
|---|---|
| Investigation canvas | Infinite graph canvas; findings appear as connected nodes |
| DNS lookup | Enter a domain → see all its DNS records via public DNS-over-HTTPS APIs |
| WHOIS via RDAP | Registration info (owner, dates, registrar) using the modern JSON version of WHOIS |
| Certificate transparency | Find subdomains hidden in SSL certificate logs |
| Local case files | Investigations auto-save in your browser; reopen them anytime |

### Phase 2 — People hunting
| Feature | What it does |
|---|---|
| Username search | Check if a username exists across 50+ platforms, done cleverly from the browser |
| Email discovery | Emails harvested from domain certs and web sources, added as graph nodes |
| Pivot expansion | Click any found username/email/domain → run other modules on it |

### Phase 3 — Image intelligence
| Feature | What it does |
|---|---|
| EXIF extraction | Drop in an image → read camera, date, and GPS location locally. The image never leaves your computer |

### Phase 4 — The brain
| Feature | What it does |
|---|---|
| Deterministic correlator | Code-based linking of overlapping data (instant, always works) |
| AI correlation | Optional Claude pass for fuzzy matches, each with a confidence level + reasoning shown to you |
| Timeline view | See findings ordered by time (when breaches happened, when accounts were made) |

### Phase 5 — Reporting + sharing
| Feature | What it does |
|---|---|
| Report generator | Turn a finished investigation into a clean report (Markdown/PDF), including the evidence trail |
| CTF writeup mode | Same data, formatted as a ready-to-submit challenge writeup |
| Case import/export | Bundle an investigation into one encrypted file; share or archive it |

---

## Build order (milestones)

1. **Week 1:** Project setup (Vite + React), graph canvas working, save/load cases locally → *"I can draw and store an investigation"*
2. **Week 2:** DNS + RDAP lookups feeding the canvas automatically → *"I type a domain and a graph grows"*
3. **Week 3:** Subdomain/cert module + pivot-from-node interaction
4. **Week 4:** Username checker + email harvesting
5. **Week 5:** EXIF image analysis
6. **Week 6:** Correlation engine (rules first, AI second)
7. **Week 7:** Report/writeup export + case bundles
8. **Week 8:** Polish, settings screen (bring-your-own API keys), deploy static build

Ship after milestone 2 — it's already usable and impressive. Everything after is additive.

---

## Tech stack (all free)

- **React + Vite** — the app itself
- **react-flow** — the investigation canvas
- **Zustand + IndexedDB** — state + local storage of cases
- **exifr** — reading image metadata in-browser
- **jsPDF** — PDF export
- **Claude API** — optional, user supplies their own key, stored only in their browser
- **Hosting:** Netlify / GitHub Pages / Vercel free tier — drag-and-drop the built files

No backend exists anywhere in this project. If a future feature truly needs one (e.g., breach database lookup), we add a tiny free-tier Cloudflare Worker as an optional relay — still nothing running on anyone's computer.

---

## Honest tradeoffs

- API keys live in the browser's local storage — fine for personal/CTF use, solved with a bring-your-own-key settings screen
- Some sources block direct browser calls; those route through free CORS proxies (occasionally slow) or get skipped
- Heavy scans run in a background thread so the page never freezes
