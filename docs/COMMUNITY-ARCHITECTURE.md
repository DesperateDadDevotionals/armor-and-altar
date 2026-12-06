# Community Architecture — Brotherhood Board

Status: **proposal, nothing built yet.** The Brotherhood Wall in `index.html` is a local prototype with manual JSON/relay-code sharing. This document describes how to turn it into a real, private, invitation-only board without compromising the rest of the app.

Read `CLAUDE.md` first. Its product and security rules govern everything here.

---

## 1. Guiding principles

1. **The altar stays private.** Altar notes, prayer journal, progress, streaks, and profile details never leave the device unless the member deliberately composes a post.
2. **Sharing is a deliberate act.** The only thing ever uploaded is text the member wrote in the Brotherhood composer and confirmed.
3. **Alias first.** Public identity is an alias. A real name appears only on a single post where the member chose to share it.
4. **Invite-only before public.** Start with a small trusted group (family, a few men). Widen only after moderation and security testing.
5. **Quiet by design.** No push notifications or SMS in the first release. The board refreshes when the app opens or reconnects, and never interrupts the Morning Watch.
6. **The app works without the community.** If the backend is down, unreachable, or removed, every personal feature still works.

---

## 2. Recommended stack

| Need | Choice | Notes |
| --- | --- | --- |
| Hosting of the app | GitHub Pages | Static files only. Public source. |
| Accounts | Supabase Auth | Magic link or email + password. Never build custom password storage. |
| Database | Supabase Postgres | Protected by Row Level Security (RLS) on every exposed table. |
| Live refresh | Pull on open / reconnect | Realtime subscriptions are optional and later. |

Supabase is the leading candidate, not a final commitment. **Before committing, check its current free-tier limits and pricing on its own website**; limits change and a growing community may eventually cost money. Keep the data layer behind a small adapter (`brotherhood-api`) in the app so the backend can be swapped.

### Hard security rules

- This repository is public. **Never commit** secrets, service-role keys, database passwords, or tokens.
- Browser code may hold only the project URL and the **publishable (anon) key**. That key is safe to expose *only because* RLS is enabled and correct on every table.
- Anything requiring elevated power (deleting accounts, bulk moderation) runs in the Supabase dashboard or a server-side function, never in browser code.

---

## 3. Identity model

The goal: the public can never learn an email, phone number, or auth ID from the board.

- `auth.users` is managed by Supabase Auth and is **never** exposed to the app's public API.
- `profiles` gives each member a separate random `member_id`. Posts reference `member_id`, not the auth user ID.
- The alias lives on the profile. The real name, if the member ever provides one, lives in a private table readable only by that member.
- When a member ticks "share my real name on this post," a **copy** of the name is stored on that post only. Changing or deleting it later affects only that post. The choice is never remembered as a default.

---

## 4. Proposed data model

> This SQL is a **sketch for planning**, not a migration to paste in. It must be reviewed, tested with multiple test accounts, and adjusted before use.

```sql
-- Members ---------------------------------------------------------
create table profiles (
  member_id   uuid primary key default gen_random_uuid(),
  user_id     uuid not null unique references auth.users(id) on delete cascade,
  alias       text not null check (char_length(alias) between 2 and 30),
  created_at  timestamptz not null default now()
);
create unique index profiles_alias_unique on profiles (lower(alias));

create table member_private (
  user_id     uuid primary key references auth.users(id) on delete cascade,
  real_name   text
);

-- Groups and invitations -----------------------------------------
create table groups (
  group_id    uuid primary key default gen_random_uuid(),
  name        text not null,
  created_at  timestamptz not null default now()
);

create table group_members (
  group_id    uuid references groups(group_id) on delete cascade,
  member_id   uuid references profiles(member_id) on delete cascade,
  role        text not null default 'member' check (role in ('member','moderator','owner')),
  primary key (group_id, member_id)
);

create table invites (
  code_hash   text primary key,
  group_id    uuid not null references groups(group_id) on delete cascade,
  expires_at  timestamptz not null,
  used_by     uuid references profiles(member_id)
);

-- Content ---------------------------------------------------------
create table posts (
  post_id     uuid primary key default gen_random_uuid(),
  group_id    uuid not null references groups(group_id) on delete cascade,
  member_id   uuid not null references profiles(member_id) on delete cascade,
  kind        text not null check (kind in ('encouragement','prayer_request','praise_report','scripture')),
  body        text not null check (char_length(body) between 1 and 2000),
  shared_real_name text,
  status      text not null default 'visible' check (status in ('visible','hidden','removed')),
  client_id   uuid not null,
  created_at  timestamptz not null default now(),
  unique (member_id, client_id)
);

create table replies (
  reply_id    uuid primary key default gen_random_uuid(),
  post_id     uuid not null references posts(post_id) on delete cascade,
  member_id   uuid not null references profiles(member_id) on delete cascade,
  body        text not null check (char_length(body) between 1 and 1000),
  shared_real_name text,
  status      text not null default 'visible',
  created_at  timestamptz not null default now()
);

create table amens (
  post_id     uuid references posts(post_id) on delete cascade,
  member_id   uuid references profiles(member_id) on delete cascade,
  primary key (post_id, member_id)
);

-- Safety ----------------------------------------------------------
create table reports (
  report_id   uuid primary key default gen_random_uuid(),
  post_id     uuid references posts(post_id) on delete cascade,
  reply_id    uuid references replies(reply_id) on delete cascade,
  reporter_id uuid not null references profiles(member_id) on delete cascade,
  reason      text not null,
  created_at  timestamptz not null default now()
);

create table blocks (
  blocker_id  uuid references profiles(member_id) on delete cascade,
  blocked_id  uuid references profiles(member_id) on delete cascade,
  primary key (blocker_id, blocked_id)
);
```

### Row Level Security (rules in plain language)

Enable RLS on **every** table above. Default is deny. Then allow only:

| Table | Who can read | Who can write |
| --- | --- | --- |
| `profiles` | Members who share a group with that profile (alias only; no `user_id` exposed through the API view) | Own row only |
| `member_private` | Own row only | Own row only |
| `groups`, `group_members` | Members of that group | Owners/moderators of that group |
| `invites` | Nobody from the client. Redeemed through a server-side function | Owners/moderators create via function |
| `posts`, `replies` | Group members, status = `visible`, excluding blocked authors | Insert only as own `member_id` into a group the member belongs to. Edit/delete own. Moderators may set `status` |
| `amens` | Group members | Own row only |
| `reports` | Moderators of the group | Any group member may insert |
| `blocks` | Own rows only | Own rows only |

The app should read the board through a **view** that returns alias, post text, kind, optional `shared_real_name`, timestamps, and counts, and **never** `user_id` or any auth field.

---

## 5. Offline-first behavior

Personal data and the community are handled differently.

**Personal (local only):** altar notes, prayer journal, progress, profile. Already saved on the device. These never enter the outbox.

**Community outbox (queued posts):**

1. The member writes a post in the Brotherhood composer and sees a **preview** showing exactly what will be public: alias, text, and whether a real name is attached.
2. If offline, the post is saved to a local `outbox` with a fresh `client_id`. Nothing is sent.
3. When the app opens or reconnects, it shows each queued item and asks **"Share this with your brothers?"** The member can send, edit, or discard.
4. On confirmation the post is inserted. `client_id` prevents duplicates if the request is retried.
5. The board refreshes quietly in the background. It never takes over the screen during the Morning Watch.

Cached board posts are stored separately from personal data and may be cleared at any time without affecting the member's altar.

---

## 6. Moderation and safety (required before any broad invitation)

- Report button on every post and reply.
- Moderators can hide or remove content and remove members from a group.
- Members can block other members.
- Rate limits on posting and invite redemption.
- Length limits enforced by the database, not just the interface.
- Posts and replies render as **plain text only**. Never insert member text as HTML.
- Clear community guidelines shown at join time: encouragement, prayer, and truth in love; no harassment, no private details about others.
- A path to export and delete one's own account and posts.

---

## 7. Release sequence

Each step must pass its gate before the next begins.

| Step | What | Gate |
| --- | --- | --- |
| 0 | Publish current app on GitHub Pages | App loads, installs, works offline |
| 1 | Create a Supabase project. Add schema and RLS in a **test** project | Written RLS tests pass with at least three test accounts |
| 2 | Sign-in screen (magic link) and alias setup | A new member can join and nothing private is visible |
| 3 | Read-only board for a single test group | Non-members cannot read anything. Members cannot see auth fields |
| 4 | Composer with preview, real-name toggle, posting, **and replies** | A real name appears only when ticked, on that post or reply only |
| 5 | Offline outbox with confirmation | Queued posts never send without confirmation. No duplicates after retries |
| 6 | Reports, blocks, moderator tools (for posts **and replies**) | Owner or moderator can hide a post or reply and members stop seeing it |
| 7 | **Family pilot**, invite-only, 3 to 10 people, for several weeks | No privacy leaks, moderation works, feedback gathered |
| 8 | Widen invitations gradually | Only after the pilot and a security review |

---

## 8. Leak tests to run before the pilot

Using separate test accounts:

- A signed-out visitor cannot read any table.
- A member of Group A cannot read Group B's posts.
- No API response from the board contains an email, phone, or auth user ID.
- A post without the real-name toggle never includes a real name, even if the member has one on file.
- A member cannot insert a post as another member.
- A member cannot read another member's `member_private` row.
- A reply cannot be inserted into a post from a group the member does not belong to.
- A reply without the real-name toggle never includes a real name.
- Hidden or removed posts disappear for ordinary members.
- Altar notes and prayer journal data are never present in any network request. Check this in the browser's network panel while using the app.

---

## 9. Costs and honesty

The core personal app costs nothing to run. The community layer depends on a hosted service whose free limits may change or be outgrown. Plan for that: keep the backend swappable, keep the pilot small, and never promise members unlimited free hosting.

---

## 10. Decisions made by the owner

1. **First group:** family and friends, invite-only.
2. **Sign-in:** emailed magic link is acceptable for everyone.
3. **Moderators:** the role is defined in the system but **no one holds it yet**. Until moderators are named, the group owner handles reports and removals. Naming at least one moderator besides the owner is recommended before inviting friends outside the family.
4. **Replies:** included from the first release. "The word sets us free" means men can answer one another's posts, not only post and tap Amen.

Because replies are in the first release, every safety item in section 6 (reporting, hiding, blocking, plain-text rendering, length limits, row-level rules) applies to replies exactly as it does to posts, and the leak tests in section 8 must be run against replies too.
