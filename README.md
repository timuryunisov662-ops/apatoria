# Apatoria

Personal portfolio web system — **apatoria.com**

Built as a single HTML file with no frameworks, no external APIs, no build tools.

---

## Features

- **SPA routing** — Home / Projects / CV without page reloads
- **UUID session layer** — unique ID per visitor, no accounts, no personal data stored
- **Public view counters** — per-page and per-project view tracking with 30s debounce
- **Anti-bot feedback** — honeypot field + time check + rate limit (3 req/session)
- **Inbox** — anonymous messages stored locally, readable via nav button
- **HTTPS enforcement** — redirect + iframe-aware router
- **Zero dependencies** — one `.html` file, works offline

---

## Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML / CSS / JS |
| Fonts | Google Fonts (Cormorant Garamond + DM Mono) |
| Storage | `localStorage` / `sessionStorage` |
| Hosting | GitHub Pages / Cloudflare Pages |
| Domain | apatoria.com |

---

## Structure

```
apatoria/
  index.html    ← entire system (SPA)
  README.md
```

---

## Roadmap

- [ ] Public view counters via Cloudflare Workers + KV
- [ ] AES-256 encryption for inbox messages
- [ ] Blog / writing module
- [ ] Dark mode

---

## Author

**Timur Yunisov** — Biotechnology Engineering student, Burgas, Bulgaria

- LinkedIn: [linkedin.com/in/biotechnology-engineer](https://linkedin.com/in/biotechnology-engineer)
- Telegram: [@Biotehko](https://t.me/Biotehko)
