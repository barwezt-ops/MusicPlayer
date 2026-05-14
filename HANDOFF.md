# RetentionFlow — Full Project Handoff

> **For the next session (human or AI):** This document is the single source of truth for understanding this project from scratch. Read it before doing anything. Last updated **2026-05-12**.

---

## 1. The Product

**RetentionFlow** is a cold-outreach CRM built for **Travis**, a freelance short-form video editor. Travis turns long-form YouTube content (interviews, podcasts, vlogs) into vertical clips for the original creator's social channels. The CRM exists to industrialise his outreach workflow:

1. **Find** YouTube channels that match his ICP (1K–500K subscribers, monetised, long-form, niche-aligned)
2. **Personalise** outreach with a "golden nugget" — a specific moment in a specific video that he claims he could clip
3. **Send** AI-generated cold emails that sound like Travis, not an agency
4. **Track** replies, follow up at the right cadence, mark people as Reached / Replied / Interested / Client
5. **Convert** prospects into paying clients managed in a separate tracker

**Brand voice:** warm, editorial, minimal. Borrows from Claude's design language — cream/beige backgrounds, near-black type, amber accent. No neon. No gradients. See `BRANDING.md`.

**Travis's identity:** Travis is the persona ALL outreach emails are sent as. Portfolio: `https://barwezt-ops.github.io/retentionflow/`. Sign-off is always literally just "Travis".

---

## 2. Stack & Deployment

| Layer | Tech |
|---|---|
| Frontend | React 18 + Vite, React Router 6, Recharts (analytics), zero CSS framework — hand-rolled `index.css` with CSS variables |
| Backend | Node ≥22, Express 4, `pg` (PostgreSQL driver) |
| Database | **PostgreSQL on Neon** (serverless Postgres) |
| Email | Gmail API (`googleapis@140`), OAuth2 |
| AI | Gemini 2.5 Flash via REST (4-key rotation). LeadFinder uses `@google/generative-ai` SDK with `gemini-3-flash-preview` |
| YouTube data | YouTube Data API v3 via `googleapis` |
| YouTube transcripts | `youtube-transcript` package |
| CSV | `csv-parse/sync` |
| Cron | `node-cron` — runs inside the same process |
| Hosting | **Railway** (full-stack — backend serves `frontend/dist` in production) |
| Domain | Whatever Railway assigns (see `.env`) |

```
Build: cd frontend && npm run build → frontend/dist/
Start: cd backend && npm start (node server.js)
```

Single-process deploy: in production the Express server statically serves the built React app from `frontend/dist`. There is no separate frontend hosting.

---

## 3. Repository Layout

```
RetentionFlow/
├── HANDOFF.md                  ← This file
├── BRANDING.md                 ← Full design system spec
├── EMAIL_STRATEGY.md           ← Travis's cold email philosophy (golden nugget, banned phrases, follow-up cadence)
├── GEMINI_UI_INSTRUCTIONS.md   ← Safety rules for Gemini to make UI-only edits without breaking backend
├── LeadFinder.md               ← Notes on the Lead Finder feature
├── RetentionFlow.md            ← Misc project notes
├── retentionflow.html          ← Portfolio page (used as the CTA link in every cold email)
│
├── backend/
│   ├── server.js               ← Express app, route mounting, cron schedulers, prod static serve
│   ├── database.js             ← PG pool, db.prepare() wrapper, initDb() schema bootstrap
│   ├── gmail.js                ← OAuth client, syncGmail, syncSentEmails, syncInbox, sendEmail, buildMime
│   ├── youtube.js              ← YouTube Data API: resolveChannelUrl, getChannelVideos, getVideoStats, searchChannels
│   ├── package.json
│   └── routes/
│       ├── prospects.js        ← CRUD, bulk ops, CSV import with column-name fuzzy matching
│       ├── emails.js           ← /analytics, /log, /generate, /generate-reply, /generate-followup, /replies, /bounces
│       ├── gmailRoutes.js      ← OAuth callback, /status, /sync, /send, /disconnect
│       ├── leadfinder.js       ← /search (YouTube), /analyze (deep nugget analysis), /save-prospect, /save-research
│       ├── sequences.js        ← Drip campaign CRUD, enrollments, processDripSequences() cron handler
│       ├── clients.js          ← Paying clients (deliverables, payment status)
│       ├── reminders.js        ← Auto-generated reminders (follow-ups due, deadlines, quota)
│       ├── research.js         ← video_research CRUD (saved golden nuggets)
│       └── templates.js        ← Saved email template CRUD
│
├── frontend/
│   ├── index.html              ← <title>, font links (DM Sans, JetBrains Mono), favicon
│   ├── vite.config.js          ← Vite + React, dev proxy `/api → localhost:3001`
│   ├── vercel.json             ← Legacy — not actively used on Railway
│   ├── package.json
│   └── src/
│       ├── main.jsx            ← Entry, BrowserRouter
│       ├── App.jsx             ← Layout (Sidebar + main), route table, polls counts every 60s
│       ├── index.css           ← Full design system (~1000 lines) — all tokens, components, animations
│       ├── api.js              ← Every API call lives here (single source of truth)
│       ├── components/
│       │   └── Sidebar.jsx     ← Nav, Gmail connection dot, dark-mode toggle
│       └── pages/
│           ├── Dashboard.jsx       ← Greeting (typewriter), stat cards (animated counters), recent activity
│           ├── ProspectTracker.jsx ← ★ Main page (1,346 lines) — table, modals, bulk compose, follow-ups
│           ├── EmailAnalytics.jsx  ← Analytics charts, send log
│           ├── ReplyManagement.jsx ← Reply/auto-reply cards, inline composer
│           ├── BounceCleaner.jsx   ← Bounced emails list, mark as fixed
│           ├── VideoResearch.jsx   ← Saved golden nuggets (research notebook)
│           ├── TemplateLibrary.jsx ← Saved email templates with {{variable}} interpolation
│           ├── ClientTracker.jsx   ← Paying clients (deliverables, payment, deadlines)
│           ├── Sequences.jsx       ← Drip campaign builder/runner
│           ├── LeadFinder.jsx      ← YouTube channel search + nugget vetting tab
│           └── GmailConnect.jsx    ← OAuth connect/disconnect, manual sync button
```

---

## 4. Database Schema (PostgreSQL)

All schema lives in `backend/database.js` `initDb()` — runs at boot, uses `CREATE TABLE IF NOT EXISTS` + `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` for migrations.

### `prospects`
```sql
id              SERIAL PRIMARY KEY
channel_name    TEXT
contact_name    TEXT
email           TEXT
niche           TEXT
status          TEXT DEFAULT 'Not Reached'   -- Not Reached, Reached, Replied, Interested, Declined, Wrong Email, Client, Needs Editor
date_reached    TEXT
last_activity   TEXT
notes           TEXT
platform_url    TEXT                          -- YouTube channel URL
subscriber_count TEXT
video_title     TEXT                          -- The video the golden nugget came from
golden_nugget   TEXT                          -- The specific moment for personalisation
video_timestamp TEXT
linkedin_url    TEXT
created_at      TEXT
```

### `email_log` ★ The threading backbone
```sql
id                SERIAL PRIMARY KEY
prospect_id       INTEGER REFERENCES prospects(id)
email             TEXT                        -- The other party's email
subject           TEXT
snippet           TEXT
direction         TEXT                        -- 'sent' | 'received' | 'bounce' | 'auto_reply'
gmail_message_id  TEXT UNIQUE                 -- Gmail's internal hex ID (used for ON CONFLICT)
thread_id         TEXT                        -- Gmail thread ID (used for threading follow-ups)
is_bounce         INTEGER DEFAULT 0
is_reply          INTEGER DEFAULT 0
is_auto_reply     INTEGER DEFAULT 0           -- OOO / vacation responder
suggested_action  TEXT                        -- Book Call | Send Portfolio | Follow Up | Mark Not Interested
action_taken      TEXT
sent_at           TEXT
created_at        TEXT
```

### `video_research`
Saved golden nuggets (notebook for outreach prep).
```sql
id, channel_name, video_title, timestamp, golden_nugget, email_status, prospect_id, created_at
```

### `email_templates`
```sql
id, name, subject, body, created_at
```

### `clients`
Paying clients (post-conversion).
```sql
id, prospect_id, channel_name, contact_name, email, deliverables, deadline,
revision_rounds, payment_status, notes, created_at
```

### `reminders`
Auto-generated notification feed.
```sql
id, type, message, related_id, is_read, due_date, created_at
```

### `settings`
Key/value store. Used for: `gmail_tokens` (OAuth tokens JSON), `last_sync`, `last_sent_sync`, `last_inbox_sync`.

### `sequences` + `sequence_steps` + `sequence_enrollments`
Drip campaigns. `sequence_enrollments` has `UNIQUE(sequence_id, prospect_id)` and tracks `current_step` + `next_send_at`. Cron job in `processDripSequences()` walks enrollments where `next_send_at <= NOW()`, auto-stops on reply.

### `db.prepare()` wrapper — critical convention
**All queries use `?` placeholders.** A `convertParams()` function in `database.js` rewrites them to PostgreSQL's `$1, $2, ...` syntax. INSERTs without RETURNING get ` RETURNING *` appended automatically so `result.lastInsertRowid` works.

---

## 5. API Endpoint Catalogue

Every endpoint is wired in `backend/server.js`. Every frontend call lives in `frontend/src/api.js`.

| Method | Path | Purpose |
|---|---|---|
| **Prospects** ||
| GET | `/api/prospects?status=&niche=&search=` | List with `sent_count` subquery |
| POST | `/api/prospects` | Create |
| PUT | `/api/prospects/:id` | Update |
| DELETE | `/api/prospects/:id` | Delete |
| DELETE | `/api/prospects/all` | Nuke all (dangerous, used by manual reset) |
| DELETE | `/api/prospects/bulk` | Bulk delete by ID array |
| PUT | `/api/prospects/bulk` | Bulk update `status` / `niche` / `notes` |
| POST | `/api/prospects/import-csv` | CSV import with fuzzy column matching, dedupes by email then channel_name |
| **Emails** ||
| GET | `/api/emails/analytics` | totalSent, sentToday, bounced, replies, replyRate, pipeline, atLimit (500/day) |
| GET | `/api/emails/daily-activity` | 30-day rolling send counts |
| GET | `/api/emails/log` | Last 200 emails (sent + bounces + linked replies) |
| GET | `/api/emails/daily-stats` | sentToday, followUpsDue, unactionedReplies, bouncesToFix |
| GET | `/api/emails/replies` | Replies + auto-replies needing action |
| PUT | `/api/emails/replies/:id/action` | Mark replied, also updates prospect status |
| GET | `/api/emails/bounces` | Bounced emails (`is_bounce=1`) |
| PUT | `/api/emails/bounces/:id` | Mark bounce fixed |
| GET | `/api/emails/prospect/:id` | All emails for one prospect |
| POST | `/api/emails/generate` | First-touch / Needs Editor / follow-up #2-5 prompts (Gemini 4-key rotation). Body: `{ prospectId, type }` |
| POST | `/api/emails/generate-reply` | AI reply to an inbound message |
| POST | `/api/emails/generate-followup` | AI follow-up email #2-5 with optional new video/timestamp/golden nugget |
| GET | `/api/emails/gemini-keys` | Diagnostic: which key slots are configured |
| GET | `/api/emails/gemini-models` | Lists available Gemini models |
| **Gmail** ||
| GET | `/api/gmail/status` | `{ connected, lastSync }` |
| GET | `/api/gmail/auth-url` | Returns OAuth consent URL |
| GET | `/api/gmail/callback` | OAuth landing — saves tokens, closes window |
| POST | `/api/gmail/sync` | Manual full sync (sent + inbox), returns `{ synced, sentScanned, sentNew, sentLinked }` |
| DELETE | `/api/gmail/disconnect` | Drops tokens + sync state |
| POST | `/api/gmail/send` | Sends an email. Auto-looks up `thread_id` from email_log to thread follow-ups |
| **Lead Finder** ||
| POST | `/api/leadfinder/search` | Search YouTube for channels in ICP (1K-500K subs). Filters by exclude_ids |
| POST | `/api/leadfinder/analyze` | Deep nugget analysis of one channel (transcripts + Gemini) |
| POST | `/api/leadfinder/save-prospect` | Save a found channel to prospects |
| POST | `/api/leadfinder/save-research` | Save a golden nugget to video_research |
| **Sequences** ||
| GET/POST | `/api/sequences` | List / create |
| PUT/DELETE | `/api/sequences/:id` | Rename / delete |
| GET/POST | `/api/sequences/:id/steps` | List / add step |
| PUT/DELETE | `/api/sequences/:id/steps/:stepId` | Edit / remove step |
| POST | `/api/sequences/:id/enroll` | Enrol prospects (array of IDs) |
| PUT | `/api/sequences/enrollments/:id/stop` | Stop one enrollment |
| GET | `/api/sequences/:id/enrollments` | List enrolled prospects |
| **Research** | GET/POST/PUT/DELETE `/api/research` and `/:id` | Saved nuggets CRUD |
| **Templates** | GET/POST/PUT/DELETE `/api/templates` and `/:id` | Email templates CRUD |
| **Clients** | GET/POST/PUT/DELETE `/api/clients` and `/:id` | Client tracker CRUD |
| **Reminders** | GET, GET `/count`, PUT `/:id/read`, POST `/read-all`, POST `/generate` | Notification feed |
| **Health** | GET `/api/health` | `{ status: 'ok' }` |

---

## 6. Pages — What Each One Does

### Sidebar (`components/Sidebar.jsx`)
220px fixed width, near-white background. Nav order: Dashboard → Prospects → Analytics → Replies → Research → Sequences → Lead Finder → Templates → Bounces → Clients → Gmail. **Do not change the order or remove items** (per `GEMINI_UI_INSTRUCTIONS.md`). Shows Gmail connection dot, badge counts for replies/bounces, and a sun/moon dark-mode toggle that writes `data-theme` to `<html>` and persists in localStorage.

### Dashboard
Animated typewriter greeting (`useTypewriter` custom hook, 32ms/char). Stat cards use `useAnimatedCount` (RAF easeOut over 700ms). Cards stagger in via `.fade-up` with `.delay-1/2/3/4`. Shows: emails today (with progress bar toward 500/day Gmail limit), follow-ups due, unactioned replies, bounces. Recent activity feed at the bottom.

### ProspectTracker ★ (the workhorse, 1,346 lines)
The main table view. Inline `StatusCell` lets you change a prospect's status without opening a modal. Each row has these action buttons:
- `↗ channel` link (opens YouTube)
- `FU#N` — opens FollowUpModal for emails 2-5 (shows for any Reached/Replied/Interested with sent_count < 5)
- `✦ Compose` — opens ComposeModal (initial outreach)
- `History` — EmailHistoryModal showing all emails for this prospect
- Pencil → ProspectModal (edit)

**Modals:**
- `ProspectModal` — full CRUD form with all prospect fields incl. linkedin_url
- `ComposeModal` — generates a first-touch email via Gemini, lets you edit, then sends
- `EmailHistoryModal` — read-only timeline of all emails to/from this prospect
- `FollowUpModal` — generates follow-ups #2-5. Inputs for new video title / timestamp / golden nugget (emails 2-4). Email 5 is the breakup (no inputs)
- `BulkCompose` — generates emails for many prospects in parallel, persists to localStorage (`rf_bulk_compose`), retries on Gemini quota/overload errors. Layout shows progress per row.

**Key utility:** `bcEmailType(p)` decides which prompt type to use — `needs_editor` if `status === 'Needs Editor'`, `followup` if Reached/Replied/Interested, else `outreach`.

**Filter bar:** status, niche, search, plus a "Toolbar" with Add / CSV Import / Export CSV (selection-aware) / bulk update buttons.

### EmailAnalytics
Recharts charts for daily activity (30-day line chart), pipeline (status pie/bar), reply rate. Send log table. Filterable by date range.

### ReplyManagement
Card layout (not table). Each card has:
- Reply badge: `↩ Reply` (green border) or `↩ Auto-reply` (grey, muted, 75% opacity, "AUTO-GENERATED — NOT A REAL REPLY" label)
- Snippet shown in full
- Inline composer triggered by `✦ Generate Reply` — calls `api.generateReply({ emailLogId })`, returns subject + body
- `★ Interested` button — marks prospect status as Interested, no email composer (user clarified this mid-session)
- Action chips: Book Call / Send Portfolio / Follow Up / Mark Not Interested
- Auto-replies only get a Dismiss button

### BounceCleaner
List of `is_bounce=1` emails. Update prospect to "Wrong Email" status, mark bounce as actioned. Auto-marked on Gmail sync.

### VideoResearch
Notebook for saved golden nuggets. CRUD on `video_research` table. Often pre-populated by Lead Finder's "Save research" action.

### TemplateLibrary
Saved email templates with `{{first_name}}`, `{{channel_name}}` interpolation via `interpolate()` helper.

### ClientTracker
Post-conversion tracking — deliverables list, payment status (Unpaid/Paid/Partial), deadline. Setting `prospect_id` auto-updates that prospect to `Client` status.

### Sequences (drip campaigns)
Build a sequence as a list of `sequence_steps` (delay_days + subject + body). Enrol prospects → cron at `*/15 * * * *` checks `next_send_at <= NOW()`, sends step via `sendEmail()`, advances `current_step`. **Auto-stops if the prospect replies** (checks for inbound email after `enrolled_at`).

### LeadFinder
Two tabs:
1. **Search Results** — paginated YouTube search via `/leadfinder/search`. Niche pills filter the keyword pool (`KEYWORD_POOL` is 200+ niche-specific phrases). Excludes `seenIds` (localStorage-backed). Each row: thumbnail, name, subs, avg_views, country, niche chip, monetization chip, email if found, plus three action buttons: `+ Select` (vet list), `+ Prospect` (direct save), `↗` (open channel)
2. **Selected** — vet table with editable fields per channel: contact_name, channel_url, episode_name, golden_nugget, timestamp. Export to CSV with full prospect fields.

**Search rotation:** After every search, `setQuery(nextKeyword(niche))` pre-loads the next keyword so re-clicking Search always uses a fresh query.

**Order randomisation:** Backend rotates `order` through `['relevance', 'viewCount', 'rating', 'date']` randomly per search. Results are also shuffled before return.

### GmailConnect
OAuth connect button → opens consent in new tab → callback closes itself. After connect: shows last sync time, manual Sync Now button, disconnect button. The sync status message shows live stats like `✓ Synced — 1,247 sent scanned · 312 new · 289 linked to prospects` so the user can confirm historical back-fill worked.

---

## 7. The Email Generation Pipeline

### Gemini 4-key rotation (used by all 3 generate endpoints)
```js
const geminiKeys = [
  process.env.GEMINI_API_KEY_4,  // tried first
  process.env.GEMINI_API_KEY_3,
  process.env.GEMINI_API_KEY_2,
  process.env.GEMINI_API_KEY,    // tried last
].filter(Boolean);
```
The for-loop falls through on quota / 503 / "high demand" / "overloaded" / "temporarily" / "please try again" / "resource exhausted" — see `isQuota` check in all three endpoints. Non-quota errors throw immediately.

**Model:** `gemini-2.5-flash` via REST POST to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=...`.

### Prompts live in
- `/api/emails/generate` (`backend/routes/emails.js:141`) — outreach / needs_editor / follow-up 2-5
- `/api/emails/generate-reply` (`:350`) — context-aware reply with `overrideAction: 'Interested'` option
- `/api/emails/generate-followup` (`:446`) — newer endpoint specifically for the FU button modal with new video/timestamp/nugget inputs

### Voice rules (enforced in every prompt)
- Open with `"Hey [first name],"` (never `Hi`)
- Under 150 words (60 for the breakup)
- No bullet points, no em dashes, no agency-speak
- BANNED: incredible, amazing, powerful, phenomenal, stunning, polished, masterclass, synergy, leverage, deliverables, "Would you be open to", "I'd love to", "reach out", "circle back", "touch base"
- Sign-off literally just `Travis`
- Always include `https://barwezt-ops.github.io/retentionflow/` (except Email 5)

### The Winning Formula (per `EMAIL_STRATEGY.md`)
```
1. "Hey [first name],"
2. THE MOMENT — clip around [timestamp] where [specific thing] [reframes/lands/hits] vs typical content in their space
3. THE GAP — Right now it's buried mid-video. As a standalone short it reaches [specific audience] who'd never find the full video
4. SOFT CTA — Here's some of the work I've done if you want to take a look: [portfolio]
5. "Travis"
```

### Follow-up cadence (5 emails over 15 days)
| # | Day | Angle |
|---|---|---|
| 1 | 0  | Golden nugget — the original moment |
| 2 | 3  | Subtle continuation ("Watched another one of your videos…") + new moment |
| 3 | 6  | Continuation + add proof / context |
| 4 | 9  | Recent post reference ("Saw you just posted…") |
| 5 | 12 | Breakup — acknowledges prior outreach, no pitch, no portfolio link, under 60 words |

---

## 8. Gmail Integration Deep-Dive

### OAuth
Scopes: `gmail.readonly`, `gmail.modify`, `gmail.send`. Tokens stored in `settings.gmail_tokens` as JSON. `getAuthClient()` auto-refreshes via the `tokens` event listener.

### `syncGmail()` runs:
1. `syncSentEmails(gmail)` — full historical scan, paginated via `nextPageToken`. Stores every sent email in `email_log` with `direction='sent'`. Matches recipient email to a prospect (`LOWER(email)`). After scan, runs a back-fill UPDATE linking any `email_log` rows where `prospect_id IS NULL` to prospects added afterwards.
2. `syncInbox(gmail)` — incremental sync since `last_inbox_sync`. Reads metadata headers to detect:
   - **Bounce** — `From: mailer-daemon`, subject contains "delivery failed" / "undeliverable" etc.
   - **Auto-reply** — RFC headers (`Auto-Submitted`, `X-Autoreply`, `Precedence: auto_reply`, `X-Vacation-Auto-Reply`) OR subject patterns (`out of office`, `vacation reply`, `automatic reply`)
   - **Reply** — neither of the above, AND the `thread_id` matches a sent email

   Stores with `direction = 'bounce' | 'auto_reply' | 'received'`. Auto-replies do NOT update prospect status. Bounces flip prospect to `Wrong Email`.

3. Suggested actions are heuristic — checks snippet for "interested", "tell me more", "portfolio", "examples", "not interested", etc. — only suggests; user actions confirm.

### `sendEmail({ to, subject, body, prospectId, threadId, replyToGmailId })`
- If `replyToGmailId` is set, fetches its RFC `Message-ID` header from Gmail and sets `In-Reply-To` + `References` in the MIME (this is what Gmail actually uses to thread, not `threadId` alone)
- Sets `threadId` in the request body as a secondary signal
- INSERTs into `email_log` with `direction='sent'`, `ON CONFLICT (gmail_message_id) DO NOTHING`
- If prospect was `Not Reached`, flips to `Reached` with `date_reached` = now

### Threading flow (the recent fix)
The `/api/gmail/send` route auto-looks up the latest sent email for the given `prospectId`:
```sql
SELECT thread_id, gmail_message_id
FROM email_log
WHERE prospect_id = ? AND direction = 'sent'
ORDER BY sent_at DESC LIMIT 1
```
If found, passes both to `sendEmail()`. Threading is server-side now — frontend doesn't need to pass `threadId`. First email to a prospect creates a new thread; all subsequent emails (follow-ups, replies, bulk drips) auto-thread.

### Cron schedules (`server.js`)
- `*/30 * * * *` — Gmail sync
- `*/15 * * * *` — Drip sequence processor

---

## 9. Lead Finder Deep-Dive

### Search endpoint
- Uses YouTube Data API `search.list` with type=channel, then `channels.list` for full stats
- ICP filter: 1,000 ≤ subscribers ≤ 500,000
- Excludes `seenIds` (channel IDs the user has already viewed, persisted in localStorage as `rf_seen_ids`, capped at 600)
- Returns: channel_id, name, contact_name (extracted from description), description, thumbnail, subscribers, avg_views, country, niche (heuristic regex match), monetization, url, email
- Niche detection: `NICHE_PATTERNS` regex array in `leadfinder.js:8`
- Monetization detection: heuristic for course/coaching/agency/book/funnel keywords
- Email extraction: regex `[\w.+-]+@[\w-]+\.[a-z]{2,}` from description
- Contact name extraction: patterns like "Hi, I'm X", "my name is X" — first capitalised word

### Analyze endpoint (deep dive on one channel)
- Resolves channel URL → metadata
- Fetches 3 most recent videos with stats and duration
- Filters to long-form (≥10 min)
- Fetches transcripts via `youtube-transcript` package
- Sends to Gemini with `gemini-3-flash-preview` model → returns 3 golden nuggets per video with timestamp, hook, virality_score, plus an overall outreach_insight
- If no Gemini key OR the SDK isn't installed, falls back to `analyzeHeuristic()` — pattern-matches sentences for hooks ("most people", "the truth is"), stats (`\$[\d,]+`, percentages), story markers ("I remember", "back when")

### Keyword pool
`LeadFinder.jsx` has `KEYWORD_POOL` — a hand-curated array of ~25 specific search phrases per niche (Finance, Real Estate, Business, Entrepreneurship, Personal Development, Coaching, Fitness, Sales, Marketing, Podcasts, Education). `nextKeyword(niche)` rotates through them using `rotationIdx` ref.

---

## 10. Design System (excerpt from `BRANDING.md`)

CSS variables in `index.css` (top of file). Both `light` and `dark` theme via `data-theme` attribute on `<html>`.

```css
--bg:      #F7F3ED   /* warm cream — main page background */
--bg2:     #FFFFFF   /* cards, modals */
--bg3:     #F0EBE3   /* hover, table head */
--bg4:     #E8E2D8   /* tertiary surface */
--text:    #0E0C08   /* near-black */
--text2:   #352F27   /* dark brown */
--muted:   #9B9389
--muted2:  #7A7268
--border:  #E8E2D8
--border2: #D9D3C5
--accent:        #C2711D   /* warm amber */
--accent-dim:    rgba(194,113,29,0.09)
--accent-border: rgba(194,113,29,0.22)
--error:    #C93535
--success:  #2A7A3B
--warning:  #B85E10
--info:     #2B65C0
--purple:   #6841C0
```

**Typography:** DM Sans (primary), JetBrains Mono (timestamps, emails, code). Loaded from Google Fonts in `index.html`.

**Type scale:** Page title 22px/700/-0.03em · Section 13px/600 · Card labels 10px caps 0.10em · Body 13px · Mono 11-12px.

**Spacing:** Multiples of 4. Card padding 20px, page padding 32px 36px, modal 26px, button gap 8px.

**Status chips:** `chip-default` grey · `chip-blue` reached · `chip-yellow` replied · `chip-green` interested · `chip-red` declined · `chip-orange` wrong email · `chip-purple` client · `chip-teal` needs editor.

**Animations:** `.fade-up` (450ms cubic-bezier(0.22,1,0.36,1)), `.fade-in` (350ms ease), `.delay-1/2/3/4/5` (60/120/180/240/300ms). Typewriter cursor blink via `@keyframes blink`.

**Gemini editing rules:** see `GEMINI_UI_INSTRUCTIONS.md`. Strict: Gemini can only touch `index.css`, `pages/*.jsx` (visual JSX only), `App.jsx`, `index.html`, `favicon.svg`. Never `backend/`, `api.js`, `main.jsx`, `package.json`, `vite.config.js`. Never modify lines containing `api.`, `async`, `await`, `useEffect`, `useState` for server data, or props starting with `on*`.

---

## 11. Environment Variables (Railway)

```
DATABASE_URL          PostgreSQL connection string (Neon)
GOOGLE_CLIENT_ID      Gmail OAuth client
GOOGLE_CLIENT_SECRET  Gmail OAuth secret
GOOGLE_REDIRECT_URI   e.g. https://your.railway.app/api/gmail/callback
GEMINI_API_KEY        Gemini key (slot 1, tried last)
GEMINI_API_KEY_2      Slot 2
GEMINI_API_KEY_3      Slot 3
GEMINI_API_KEY_4      Slot 4 (tried first — failover walks slot 4 → 3 → 2 → 1)
YOUTUBE_API_KEY       For Lead Finder + nugget analysis
PORT                  Auto-injected by Railway
NODE_ENV=production   So Express serves the built React app
```

Local dev requires a `.env` at the backend root with the same vars.

---

## 12. Conventions & Gotchas (Read Before Touching Code)

1. **`db.prepare(sql).run(...args)` vs `.get(...args)` vs `.all(...args)`** — always pass args as separate parameters, not arrays (the wrapper does `args.flat()` but stay consistent)
2. **PostgreSQL placeholders are `?`** — the wrapper converts to `$1, $2`. Do not write `$1` directly
3. **INSERT without RETURNING** automatically gets ` RETURNING *` appended, so `result.lastInsertRowid` and `result.rows[0]` both work
4. **`prospects.sent_count`** is computed via subquery on every GET — not a column. Counts `email_log` rows where `direction='sent'`
5. **All prospect status updates** must also update `last_activity = NOW()`
6. **Gmail rate limit** — Gemail allows ~500 sends/day on free Gmail accounts. Dashboard surfaces this via `approachingLimit` (400+) and `atLimit` (500+)
7. **`ON CONFLICT (gmail_message_id) DO NOTHING`** is the idempotency guarantee for syncing. Never re-process the same email
8. **Theme persistence** — `localStorage.theme` + `data-theme` attribute on `<html>` (set in `Sidebar.jsx`)
9. **localStorage keys:** `rf_seen_ids` (Lead Finder dedup), `rf_bulk_compose` (in-flight bulk compose state), `theme`
10. **Bulk compose retries** — the frontend `generateAll()` loop in `ProspectTracker.jsx` retries Gemini failures with 4s sleep up to several attempts; backend's 4-key rotation is the inner retry layer
11. **`is_*` columns are INTEGER not BOOLEAN** — store `1`/`0`, query with `= 1`
12. **Reply-or-not detection** uses `el.thread_id IN (SELECT thread_id FROM email_log WHERE direction='sent')` — if you never sent to them, an inbound email won't surface as a reply
13. **Subject in MIME is base64 UTF-8 encoded** — `=?utf-8?B?...?=` — required for non-ASCII characters
14. **Cron failures are caught and logged** — they don't crash the process. Check Railway logs for `[Cron] Sync failed` or `[Drip] Failed`
15. **The portfolio URL** `https://barwezt-ops.github.io/retentionflow/` is hardcoded in 5+ places (every prompt). If Travis ever changes portfolios, grep for it

---

## 13. Recent Session Changes (this session, 2026-05-12)

Commit log (most recent first):
```
3e08b82  Add HANDOFF.md with full session summary and architecture notes
1c0537a  Full historical Gmail sent sync + back-fill prospect links for threading
b945965  Fix follow-up threading by looking up thread_id server-side on every send
3e694a0  Rewrite follow-up email prompts to match email strategy
7bbe18c  Fix follow-up emails sending in thread instead of as separate emails
0094107  Fix Lead Finder exports, search rotation, FU button visibility, and follow-up golden nugget
ad13318  Add CSV export, fix FU button visibility, make channel name a clickable link
f3f81d9  Enhance UI with Anthropic-style typography and animations
1d7696b  Enhance UI with Anthropic-style typography and animations
e1a79c4  Add Gemini UI editing instructions with branding constraints and safety rules
58c7a93  Fix Interested button: mark prospect status only, no email composer
1616d54  Differentiate real replies, auto-replies, and bounces in Gmail sync and Replies page
ec55088  Add Interested button to Replies page
22fe0d9  Add follow-up generator: per-sequence AI emails (Email 2-5)
2c61b01  Fix bulk compose: retry on all transient Gemini errors
31eedec Fix bulk compose: layout, spinner, localStorage persistence
```

**What landed this session:**

1. **Lead Finder export fixes** — `addToVetList()` now stores email, niche, subscribers, avg_views, country. `exportVettingCSV()` includes all 11 columns. `exportSearchCSV()` has avg_views/country as their own columns (was buried in a notes string)
2. **Search rotation** — `handleSearch()` calls `setQuery(nextKeyword(niche))` in the `finally` block so re-clicking always uses a fresh keyword
3. **Golden nugget input on follow-up modal** — new textarea passed as `newGoldenNugget` to backend, woven into emails 2-4 prompts
4. **FU button visibility** — removed `p.email &&` requirement, `emailNumber = Math.max(2, Math.min(sent_count+1, 5))` so it never tries to generate Email 1 via the FU modal
5. **Follow-up threading (3-layer fix):**
   - `buildMime()` now sets `In-Reply-To` + `References` headers
   - `sendEmail()` fetches RFC `Message-ID` via `gmail.users.messages.get` to populate them
   - `/api/gmail/send` route auto-looks up `thread_id` from `email_log` using `prospectId` — frontend no longer needs to pass it
6. **Historical Gmail sync** — `syncSentEmails()` now paginates through ALL sent mail (was capped at 100). Returns `{ sentScanned, sentNew, sentLinked }` stats surfaced in GmailConnect UI
7. **Back-fill linking** — after sync, runs `UPDATE email_log SET prospect_id = p.id FROM prospects p WHERE ... LOWER(email)=LOWER(p.email)` to link historical emails to prospects added afterwards
8. **Follow-up prompt rewrite** — subtle "Watched another one..." / "Saw you just posted..." continuation openers per the EMAIL_STRATEGY.md, no "just following up" phrasing. Email 5 acknowledges the prior outreach briefly, no portfolio link

**Required user action after deploy:** Click `Sync Now` on the Gmail page once. The first run will scan the full sent folder and link historical outreach to prospects. After that, follow-up threading works automatically.

---

## 14. Known Open Issues / Next Tasks

1. **`syncInbox()` doesn't paginate** — still capped at first 100 inbox messages per sync. Apply the same pagination fix as `syncSentEmails()` if old replies need to be back-filled.
2. **First Gmail sync may time out** — with thousands of sent emails, `syncSentEmails()` can take minutes. Railway's HTTP timeout is generous but consider streaming progress or moving to a background job if it ever fails.
3. **`sent_count` accuracy** — depends on every relevant email being in `email_log` with the right `prospect_id`. The historical sync fix should resolve this, but verify on the Prospects page after running it.
4. **Sequences UI is sparse** — the backend drip system is wired (incl. auto-stop on reply) but the `Sequences.jsx` UI is more of a builder skeleton than a polished campaign tool.
5. **No tests** — there's no test runner configured. Manual QA only.
6. **`retentionflow.html`** in project root looks like a stale standalone version of the portfolio page; verify it's not still served somewhere.
7. **Auto-reply detection** is heuristic-based (subject patterns + RFC headers). False negatives possible from clients that send unconventional auto-responders.
8. **Drip sequences send via `sendEmail()` directly** — they don't go through `/api/gmail/send`, so the auto-threading lookup added in this session is bypassed. If you want drip steps to thread on top of the initial outreach, replicate the lookup inside `processDripSequences()`.
9. **Lead Finder analyze model** — uses `gemini-3-flash-preview` which is a preview ID; if it gets deprecated, swap for `gemini-2.5-flash`.
10. **CSV import dedupes by email then channel_name** — case-insensitive but not aliasing (Gmail dot/plus). Acceptable for now.

---

## 15. Operating Guide

### Local development
```bash
cd RetentionFlow/backend && npm install && npm run dev   # nodemon on :3001
cd RetentionFlow/frontend && npm install && npm run dev  # Vite on :5173 with /api proxy
```

`.env` must exist at `backend/.env` with all variables from §11. The dev proxy is set in `frontend/vite.config.js`.

### Production deploy
Push to `main`. Railway auto-builds (`npm install` in both backend/frontend, runs `vite build`, starts `node server.js`). Backend serves `frontend/dist` statically when `NODE_ENV=production`.

### How to debug threading issues
1. Confirm `email_log` has the row for the original email: query `SELECT * FROM email_log WHERE prospect_id = X AND direction = 'sent'`
2. Verify `thread_id` is non-null
3. Check that `gmail_message_id` is the Gmail hex ID and is fetchable via `gmail.users.messages.get`
4. The `/api/gmail/send` route does the lookup automatically — log a console message in `gmailRoutes.js` if you suspect the lookup is returning null

### How to refresh AI prompts
All cold email / follow-up / reply prompts are in `backend/routes/emails.js`. Search for `STRATEGY`, `voiceRules`, `instructions = {`. Update there and they're live next request (no rebuild — backend autorestarts on Railway's deploy).

### How to add a new page
1. Create `frontend/src/pages/NewPage.jsx`
2. Add a `<Route path="/newpage" element={<NewPage />} />` in `App.jsx`
3. Add it to the `NAV` array in `Sidebar.jsx` (do not change order of existing items)
4. Add any new API methods to `api.js`
5. Add the backend route file and wire it in `server.js`

### How to migrate the database
Edit `backend/database.js` `initDb()` — add `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`. Idempotent. Runs at every boot.

---

## 16. Quick Reference — File Importance Ranking

| Priority | File | Why |
|---|---|---|
| 🔴 P0 | `backend/database.js` | Schema, query wrapper |
| 🔴 P0 | `backend/gmail.js` | OAuth, sync, sendEmail, threading |
| 🔴 P0 | `backend/routes/emails.js` | All AI prompts, replies, follow-ups |
| 🔴 P0 | `frontend/src/pages/ProspectTracker.jsx` | The heart of the CRM (1,346 lines) |
| 🟠 P1 | `frontend/src/api.js` | All HTTP calls |
| 🟠 P1 | `frontend/src/index.css` | Full design system |
| 🟠 P1 | `backend/routes/gmailRoutes.js` | Send route with auto-threading |
| 🟠 P1 | `backend/routes/leadfinder.js` | YouTube + Gemini analysis |
| 🟢 P2 | `EMAIL_STRATEGY.md` | The "why" behind every prompt |
| 🟢 P2 | `BRANDING.md` | Design tokens reference |
| 🟢 P2 | `GEMINI_UI_INSTRUCTIONS.md` | Safe-zone rules for visual edits |

---

## 17. Final Notes

- This codebase is **~7,600 lines of actual code** (excluding configs/docs/node_modules).
- The biggest file is `ProspectTracker.jsx` (1,346 lines) — it does a lot. Read it top-to-bottom before refactoring.
- `EMAIL_STRATEGY.md` is the single source of truth for tone. **If you generate text and it doesn't pass the checklist there, it's wrong.**
- The user typed the phrase "I SPECIFICALLY NEED FOR IT TO SEND THE FOLLOW UP AS A THREAD TO THE INITIAL EMAIL" multiple times this session — threading is the #1 priority. The historical sync fix should resolve it, but **verify after a full sync** before declaring it fixed.
- Watch for: any new "send" path (drip, sequences, replies) that bypasses `/api/gmail/send` — they'll skip auto-threading.

Good luck. The product is in a good state — most of the friction left is in features that haven't been heavily used yet (Sequences, deeper analytics, LinkedIn integration if it ever happens).
