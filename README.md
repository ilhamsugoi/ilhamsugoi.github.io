# Ilham Setiawan: Portfolio

Personal portfolio website for Ilham Setiawan, Support Operations professional specializing in Zendesk administration, AI automation, and workflow optimization.

🌐 **Live site:** [ilhamsugoi.github.io](https://ilhamsugoi.github.io)

---

## Tech Stack

- Pure HTML5 + CSS3 + vanilla JavaScript (no framework)
- Google Apps Script backend for contact form
- Hosted on GitHub Pages
- Single-file design with inline SVG favicons and icons

## Features

- Light and dark mode toggle with localStorage persistence
- Animated flicker effect on the wordmark
- Scrollspy navigation with active section indicator
- Responsive design (desktop, tablet, mobile)
- Contact form with multi-layer spam protection:
  - Honeypot field
  - Submit timing guard
  - Client and server-side validation
  - Rate limiting per email (60 seconds)
  - Formula injection sanitization
  - Privacy disclosure note
- Hardened external links with `rel="noopener noreferrer"`
- Inline SVG favicon with custom letter mark

## Project Structure

```
ilhamsugoi.github.io/
├── index.html       # Main portfolio page
├── profile.jpg      # Profile photo
├── README.md        # This file
├── LICENSE          # MIT license
└── .gitignore       # Standard ignores
```

## Project Showcase

The portfolio links to live demos of the following projects:

- **Zendesk Knowledge Hub** — Help Center analytics with GA4 + FAQ workflow
- **Zendesk Daily Reporter** — Automated Slack reporting from Zendesk views
- **Zendesk Dashboard + CSAT** — Support analytics + CSAT survey dashboard
- **ZenNotif** — Cross-tab Chrome extension for Zendesk audio alerts
- **Bulk Ticket Response Script** — Python-based bulk reply tool for Zendesk Messaging
- **AI-Powered Expense Tracker** — n8n + Telegram + Gemini receipt OCR

## Local Development

Just open `index.html` in a browser, or serve with any static server:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## License

MIT License. See [LICENSE](LICENSE) for details.

---

Built with care, not templates.
