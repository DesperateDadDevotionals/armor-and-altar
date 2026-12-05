# Armor & Altar

A quiet place for men to build faith, character, and steady leadership.

Armor & Altar is an offline-first devotional and brotherhood experience. The morning watch is the center of the product: Scripture, reflection, allotted prayer, daily obedience, and a steady walk into the day.

## Current build

- `CLAUDE.md` gives Claude Code the project context and rules.
- `index.html` is the self-contained web app and GitHub Pages entry point.
- Personal altar notes and local progress remain on the member's device.
- The current Brotherhood Board is a local prototype with manual sharing; it is not yet a live multi-user service.

## Publish with GitHub Pages

1. Create a GitHub repository named `armor-and-altar`.
2. Add the contents of this project to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. GitHub Pages will publish the site at `https://<your-github-username>.github.io/armor-and-altar/`.

## Community service is a separate phase

Do not put database credentials, service-role keys, private tokens, or secrets in this repository or in browser JavaScript. A public Pages site is public source code.

The planned shared board should use a small hosted backend (initially evaluate Supabase's free tier) for authentication, profiles, posts, replies, moderation, and synchronization. The browser may contain only a publishable/anon key protected by strict database Row Level Security policies. Never expose a service-role key.

See [`docs/COMMUNITY-ARCHITECTURE.md`](docs/COMMUNITY-ARCHITECTURE.md) before implementing the shared board.
