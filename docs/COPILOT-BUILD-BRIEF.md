# Armor & Altar — Build Brief for GitHub Copilot

Save as `docs/COPILOT-BUILD-BRIEF.md`. Read `CLAUDE.md` and `docs/COMMUNITY-ARCHITECTURE.md` first. Those rules always win.

## Who you're working with

The owner is **not a professional developer**. Before each action, explain in plain language what you're about to do and why. Work **one step at a time** and stop for approval at every "STOP" below. Make small commits with clear messages. Do not rebuild or redesign the existing app.

## Decisions already made

- First audience: family and friends, **invite-only**.
- Sign-in: **Supabase Auth email magic link**.
- **Replies are in the first release**, along with posts and "Prayed / Amen."
- Moderator role exists in the schema but is **unfilled**. The group owner acts as moderator until others are named.
- Alias is the default public identity. A real name appears only on an individual post or reply where the member ticked it.

## Hard rules (never break)

1. Never commit secrets, service-role keys, tokens, or database passwords. The repo is public. Browser code may contain only the Supabase project URL and the publishable/anon key.
2. Row Level Security is enabled on every table, default deny.
3. Never expose email, phone, or auth user IDs through any API response or view.
4. Altar notes, prayer journal, progress, and profile data are never uploaded.
5. Only content composed in the Brotherhood composer and confirmed by the member may be sent.
6. Render all member text as **plain text**. Never insert it as HTML (use `textContent`, not `innerHTML`).
7. Preserve existing localStorage keys (`aa_desperate_dad_v6`, `aa_desperate_dad_snap_v6`, `aa_theme`). Never change or delete them.
8. No push notifications or SMS. The board refreshes quietly on app open or reconnect and never interrupts the Morning Watch.
9. The app must keep working fully if the backend is unreachable.
10. Keep `.nojekyll`. Test locally with `python3 -m http.server` before committing.

## Steps

### Step 0 — Publish (owner may already have done this)
- Make sure `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `.nojekyll`, `docs/` are in the repo root on `main`.
- Enable GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
- Confirm `https://desperatedaddevotionals.github.io/armor-and-altar/` loads, installs, and works offline.
- **STOP.** Owner confirms it works on their phone.

### Step 1 — Backend setup (owner does the dashboard parts)
- Owner creates a free Supabase project and a **separate test project** is preferred for early work.
- Owner enables Email auth (magic link) and sets the Site URL and Redirect URL to the GitHub Pages address (and `http://localhost:8000` for testing).
- Owner copies **only** the Project URL and the publishable/anon key. Never the service-role key.
- Copilot creates `supabase/schema.sql` from the data model in `docs/COMMUNITY-ARCHITECTURE.md`, with RLS policies, and a `board_posts` and `board_replies` **view** that returns alias, text, kind, optional shared real name, timestamps, and counts, and no IDs that map to auth users.
- Copilot also writes `supabase/tests.md`: the leak tests from section 8, step by step, so the owner can run them with test accounts.
- **STOP.** Owner runs the schema in the Supabase SQL editor. Review each policy together before continuing.

### Step 2 — Configuration and adapter
- Add `config.js` with the project URL and publishable key only. Add a comment explaining why that key is safe to be public and the service-role key is not.
- Create a small `brotherhood-api` module (inside `index.html` or a separate file; ask first before splitting files).
- Load the Supabase client from a pinned version. Prefer vendoring a copy into the repo so the app still works offline.
- If config is missing or the network is down, the Brotherhood tab shows a calm "not connected" state. Nothing else in the app changes.
- **STOP.** Verify the app still behaves exactly as before with the backend off.

### Step 3 — Sign-in and alias
- Brotherhood tab: "Join with your email" → magic link.
- First sign-in: choose an alias (2–30 characters, unique, case-insensitive). Create the `profiles` row.
- Joining requires an invite code. Redeem it through a server-side database function so codes are never readable from the client. Store only hashed codes.
- Show a short community guideline at join time.
- Sign out button. Nothing private is displayed.
- **STOP.** Test with two real email addresses.

### Step 4 — Read-only board
- Show posts for the member's group via the view, newest first, with kind labels (Encouragement, Prayer Request, Praise Report, Scripture).
- Refresh on app open and on reconnect, quietly. No spinners over the Morning Watch.
- Cache the last board locally, separate from personal data.
- **STOP.** Run the cross-group and signed-out leak tests.

### Step 5 — Composer, posts, and replies
- Composer with kind selector, plain-text body (length limits matching the schema), and a **real-name checkbox that is unchecked every time**.
- A **Preview** screen showing exactly what will be public (alias, text, and real name only if ticked), then a Confirm button.
- Replies on every post, with the same preview, real-name checkbox, and confirmation.
- "Prayed / Amen" tap.
- Members can edit or delete their own posts and replies.
- **STOP.** Run the real-name and impersonation tests on posts **and replies**.

### Step 6 — Offline outbox
- If offline at Confirm, save the item to a local `outbox` with a fresh `client_id` (UUID).
- On open or reconnect, list each queued item and ask "Share this with your brothers?" with Send / Edit / Discard. **Never send automatically.**
- Use `client_id` so retries cannot create duplicates.
- **STOP.** Test: go offline, queue two items, reconnect, confirm only one, discard the other, and verify no duplicates.

### Step 7 — Safety tools
- Report button on every post and reply, with a reason.
- Block member (hides their content from the blocker).
- Owner/moderator view of reports, with Hide and Remove for posts and replies, and removing a member from the group.
- The moderator role exists in the database and interface but is **not assigned to anyone**. The owner is the only moderator until named.
- Basic rate limits on posting and invite redemption.
- **STOP.** Run the full leak test list in `supabase/tests.md`.

### Step 8 — Family pilot
- Invite 3–10 people. Run for several weeks. Collect feedback with the owner.
- Fix issues before inviting anyone else.

## Definition of done for every step

- Existing features and saved data still work. Nothing in `localStorage` was altered.
- Works in light and dark themes and on a phone-sized screen.
- Keyboard accessible, readable contrast, respects reduced motion.
- No secrets in the repo (`git grep -i "service_role"` and similar come back clean).
- Plain-language summary of what changed given to the owner.

## What to ask the owner before guessing

- Anything about who should be a moderator, who gets invited, or wording shown to members.
- Whether to split `index.html` into separate files (always ask first).
