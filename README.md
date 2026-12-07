# SP-28 Blue: StreamPulse project website

Public website for **SP-28 Blue, StreamPulse: Twitch API Creator Tool & Broadcast Overlay Suite**
(CS 4850 Senior Project, Section 01, Fall 2026, Kennesaw State University).

Live site: https://sp-28-twitch-api.github.io/
Source code: https://github.com/SP-28-Twitch-API/sp28-twitch-core

## What's here

| Path | What it is |
|---|---|
| `index.html` | The home page (everything fits on one screen) |
| `assets/css/site.css` | All styles |
| `assets/fonts/` | Archivo Black and Fira Sans, self-hosted (SIL Open Font License, see the OFL files) |
| `assets/img/` | Video poster image and favicon |
| `docs/` | Project documents as PDFs |
| `images/team/` | Team photos: `emir.jpg`, `kavi.jpg`, `jonah.jpg` |

## Updating the site

- **Add a document:** upload the PDF to `docs/` with the name already used in `index.html`
  (for example `SP-28-Blue-StreamPulse-FinalReport.pdf`), then turn its "Coming soon" row into a link.
  The comments in `index.html` show which line to change.
- **Add the presentation video:** replace the `<a class="video is-pending" ...>` line with the YouTube link,
  as described in the comment above it.
- **Add team photos:** upload them to `images/team/` with the exact names above. No code change needed.

File names are case-sensitive on GitHub Pages. Changes go live about a minute after each commit.
