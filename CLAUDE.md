# CLAUDE.md — Armor & Altar

## What this is
**Armor & Altar — A Brotherhood for Desperate Dads.** A Christian devotional and personal-development web app for men, especially fathers. Core idea: *"Before you carry the day, be still before the King."*

Tone: sleek, textured, minimalist. Strong but not imposing. Quiet, reverent without being preachy, masculine without being aggressive. A quiet place to return to the altar — NOT a social media platform. No attention-grabbing patterns.

## Current state
- `index.html` is a self-contained single-file prototype (~2,700 lines, HTML + CSS + JS). It is also the GitHub Pages entry point.
- Works today: Morning Watch (scripture, reflection), guided prayer timer, speech narration, personal Altar Log, Daily Armor checklist + streaks, Weekly Forge lessons / Battle Fronts, wake alarm, profile/progress, local backup snapshots.
- Persistence is `localStorage` only (see STORAGE_KEY / SNAPSHOT_KEY in the script).
- The Brotherhood Wall is a LOCAL PROTOTYPE. It does not connect users. No backend exists yet.
- There is no service worker, so the app is not truly offline-capable yet (the README's "offline-first" is aspirational). `downloadWebManifest()` only downloads a manifest file.

## Repo / hosting
- GitHub: https://github.com/DesperateDadDevotionals/armor-and-altar (public, default branch `main`; renamed from `-armor-and-altar`, so if a local remote still points at the old URL, update it with `git remote set-url origin`)
- Hosting target: GitHub Pages, branch `main`, root. The `.nojekyll` file must stay.
- Expected Pages URL: `https://desperatedaddevotionals.github.io/armor-and-altar/`

## Roadmap (do in order, one phase at a time)
1. **Publish** the existing prototype to GitHub Pages. (CURRENT)
2. **Real Brotherhood:** shared board via a hosted backend (Supabase being evaluated).
3. **Offline-first:** service worker, local-first notes/progress, outbox queue for community posts.
4. **Accounts & identity:** alias by default; real name only by explicit per-post choice.
5. **Improve:** moderation, sync polish, extra features.

## Non-negotiable product rules
1. Personal altar notes, prayer journal, and progress stay private and on-device by default.
2. Only content deliberately composed for the Brotherhood Board may ever be uploaded.
3. Offline community posts go to a local outbox; on reconnect, show the item and ask for confirmation before publishing.
4. Board refreshes quietly on app open / reconnect; never interrupt the Morning Watch.
5. Alias is the default public identity. A real name appears only on a post where the member explicitly chose to share it, and that choice applies to that single item only.
6. Never expose email, phone, auth IDs, or private profile fields.
7. No SMS/push notifications in the first release.
8. Moderation and reporting must exist before inviting a broad audience.

## Security rules
- This repo is public. NEVER commit secrets, service-role keys, or tokens.
- Browser code may only hold the Supabase publishable/anon key, protected by strict Row Level Security on every exposed table.
- Use Supabase Auth (magic link or password). Never build custom password storage.
- See `docs/COMMUNITY-ARCHITECTURE.md` for the proposed data model and release sequence.

## How to work with me
- The owner is not a professional developer. Explain each action in plain language BEFORE making changes, and work one step at a time.
- Do not rebuild or redesign the existing app unnecessarily. Make small, reviewable changes and commit often with clear messages.
- Preserve existing localStorage keys/schema so current users' data is not lost; if the schema must change, write a migration.
- Splitting `index.html` into separate CSS/JS files is a reasonable later refactor, but ask first.
- Test changes by opening the page locally (e.g. `python3 -m http.server`) before committing.
