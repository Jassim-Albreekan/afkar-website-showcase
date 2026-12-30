# Afkar One: a website for a print and signage shop

Afkar One (أفكار وان) prints vehicle stickers, shop signs, awards and more in Al-Ahsa, Saudi Arabia. This is their website, in Arabic and English. Built for a client.

**Live site: [afkar.cc](https://afkar.cc)**

> This repository is a showcase. The source code is private.

<p align="center">
  <a href="https://afkar.cc"><img src="preview.webp" width="900" alt="A tour that scrolls down the Arabic home page, a gallery, the photo viewer, then the English home, about and contact pages"></a>
</p>

## What it does

- Lists 14 services. Eleven have photo galleries, with 301 pictures in total, and the other three are waiting for photos.
- Filters big galleries by type, such as food trucks or company vans, and opens any picture in a full-screen viewer. Visitors can download the pictures too.
- Shows the company profile as a book with turning pages, in both languages, with a full-screen button.
- Switches between Arabic (right to left) and English without leaving the page you're on.
- Sends customers to the shop's WhatsApp, map and social accounts.
- Counts visits and shows the number on the home page.

The store page is a "coming soon" page for now.

## My role

Afkar One is a PerfectApps client, and I'm the developer behind the site. I did the whole project, from design to launch, with the help of AI coding agents. I made the design and content decisions, checked each change before it went live, and look after the releases.

I used OpenAI's Codex for the main design, and built the site with [Claude Code](https://claude.com/claude-code), Anthropic's AI coding agent.

## How Claude and Codex helped

Claude planned, wrote and reviewed code and tests with me, and is credited as co-author on the commits in the private repository. Some of the work it did:

- Found why the layout broke on smart TVs. Their browsers are years old, so the build now writes CSS and JavaScript that a 2018 browser can read.
- Built the page-turning company profile in Arabic and English.
- Tested the site before launch for speed, security, accessibility and broken links, then fixed most of what it found.
- Wrote the automatic tests that are run before each new version.

OpenAI's Codex made the main design of the site, which I directed and approved. It also made pictures:

- The brand pictures, such as the service cards and the photos in the company profile.
- Studio versions of many product photos, based on the shop's own photos.
- The vehicle images, which show four views of each vehicle. These are also based on the shop's photos.

The product and vehicle pictures were compared with the original photos before they went on the site.

I decided what to build and what to change. Nothing went live without my approval.

## Languages and tools

| Part | Built with |
|---|---|
| Main design | Codex |
| Pages | Astro 7, HTML, CSS |
| Interaction | JavaScript, with no front-end framework |
| Site data and translations | TypeScript |
| Page-turning book | page-flip |
| Pictures | Codex for generating, sharp for resizing, Python scripts for preparing photos, WebP and AVIF files |
| Font | Alexandria, served from the site itself |
| Hosting | Cloudflare Workers |
| Visit counter | A 24-line Cloudflare Worker with a Durable Object |
| Tests | Node's built-in test runner |

## How it's built

- All 37 pages are ready-made HTML files. The visit counter is the only code that runs on the server.
- Both languages share the same page code. The words are kept in separate data files.
- The moving picture on the home page is an animated AVIF, so there is no video player to load.
- Security headers let the browser run only the site's own scripts and Cloudflare's visitor statistics, and stop other sites from embedding the pages.
- Google gets a sitemap, language links and business details for each version of the site.

## Test results

- 75 automatic tests pass (26 December 2026).
- Lighthouse performance: 100 on the six page types tested, on a simulated phone and on a computer (12 December 2026, before launch).
- The main picture on the home page went from 4.4 to 1.8 seconds on a simulated phone with a slow 4G connection (same test).
- Every page was checked with axe for accessibility, with only a keyboard, and at 200% zoom (same test).

## Screens

Each picture shows the whole page from top to bottom, with Arabic on the left and English on the right. Click a picture to see it larger.

### Home

![The whole home page in Arabic and English: services, client logos, map and visit counter](screenshots/01-home.webp)

### Gallery

![Foam, PVC board and wood gallery in Arabic and English](screenshots/02-gallery.webp)

### Photo viewer

![Full-screen photo viewer with four views of one car](screenshots/03-photo-viewer.webp)

### About and company profile

![About page with the company profile book open on its first pages](screenshots/04-about-and-company-profile.webp)

### Contact

![Contact page in Arabic and English](screenshots/05-contact.webp)

### On a phone, in Arabic

![Home, gallery, about and contact pages on a phone, in Arabic](screenshots/06-phone-arabic.webp)

### On a phone, in English

![Home, gallery, about and contact pages on a phone, in English](screenshots/07-phone-english.webp)

The Afkar One name, logo and pictures belong to the client.
