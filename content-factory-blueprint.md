# Content Factory: Video Breakdown and Build Blueprint

Source: a 56-second vertical reel ("You have never seen a content factory like this"), analysed frame by frame.

> **Note on accuracy.** The creator never names his tools on screen. Anything marked **Seen** was read directly from the UI. Anything marked **Inferred** is my best judgement from what the UI does (labels, URLs, wording, file names). The recommended stack is what I would use to build the same thing.

---

## 1. What the product is

It's a **personal content factory**: a local web app (it runs at `127.0.0.1:3312` in Chrome on a MacBook) that acts as the control room for one creator's short-form video business (Tamil/"Tanglish" reels on AI, tech and careers).

It does four jobs:

1. **Finds trends** that are about to go viral.
2. **Writes scripts** for them with AI agents.
3. **Tracks every reel** through production (script → edit → audio → cover → caption → approval → post).
4. **Measures results** across Instagram, YouTube, Facebook and the creator's website.

Its core rule: **agents do the work, the human approves.** Nothing gets posted without "your OK".

---

## 2. Every screen seen in the video

### Sidebar navigation (Seen, at the `#/studio` and `#/agents` URLs)
- **Top:** Home · Progress · Walk the studio · Morning briefing
- **CREATE:** Trend radar · Production studio · Full edits · Styles · References · Sounds · Calendar · AI agents
- **GROW:** Social performance · Winners · Insight tools · Competitors · Weekly report · Brand deals · Websites
- **YOU:** Accounts · Settings

The routes are hash-based (`#/studio`, `#/agents`, `#/websites`), so it's a single-page app.

### 2.1 Home: "Good evening, Vignesh"
- Date and time header, plus a greeting.
- A big **"Ask your factory anything…"** chat box with an **Ask** button. It's an LLM chat over the factory's own data.
- Suggested prompts: *"What should I post next?"*, *"Which reel did best this month, and why?"*, *"What is stuck right now?"*
- **"Needs you"** chips, e.g. **"5 trend scripts to read"**: a count of items waiting for approval.
- A **3D isometric model of the studio** (rooms with coloured spotlights, desks and screens) embedded on the page.

### 2.2 Walk the studio (3D)
- A first-person, walkable **3D studio**. Each room is one step in the pipeline:
  - **Posting room:** reel thumbnails standing on glowing pedestals, with the line "Posts go out at their slot, after your OK", a queue list ("Client Edit 005 – in the posting queue") and a "Live on your pages" list with real likes and comment counts.
  - **Sound booth:** noise reduction, sound effects and music status cards; **LUFS (target −14)**, **loudest peak −2.7 dB, no clipping**, **loud-to-quiet 2.9 LU**, **sound track AAC 48 kHz**; and a live **waveform** of `EDIT_011_CONTENT_FACTORY_DRAFT2.MP4` with a playhead.
  - Other rooms are lit green, purple and pink, which matches the agent stages.
- On the AI agents page the same pipeline also appears as a **3D conveyor/track** with stage pins (Trend, Script, Edit, Audio mix, Cover, Caption, Your OK, Post).

### 2.3 Trend radar
One card per trending topic (Seen):
- A **viral score ring** (75, 63, 62, 55…).
- Topic name (Google Gemini, ChatGPT / OpenAI, Claude / Anthropic, Layoffs & IT jobs).
- The headline driving it ("Google Launches Gemini Titanium AI Model…").
- **Speed** (1.3×, 2.3×): how fast coverage is growing compared with normal.
- **Volume** ("97 in 24 h"): articles or mentions in the last 24 hours.
- **Sources** ("blog.google (3), Android Authority (3)…").
- A **sparkline** of the trend.
- A **"scripted"** badge plus **Read script**, or **Write script** if none exists yet.

### 2.4 Production studio (kanban)
- Columns: **Idea → Script → Shoot → Edit → …** with **Board / List / Calendar** views.
- Filters: "Reels + client", "All pages", "Any state".
- Cards such as "AI Tools For Students 01", "Client Edit 07", "Wave Animation Test", each with badges.
- A grid view of reels with thumbnails and status: "Live · 43 likes", "One of these is live", "Scheduled Tue, 22 Dec".

### 2.5 Reel review player (frame-accurate notes)
- A phone-frame video preview with play/pause, a timecode (`0:01.1 / 1:09`) and a loudness meter.
- Toggles: **Instagram buttons** (overlays the IG UI) and **Safe area**.
- Tabs: **Notes · Sound · Files · Caption · Steps**.
- **"Add note at 0:01"** (shortcut: N = new note), which pins a revision note to a timestamp.
- **Timeline:** "18 shots · a cut every 3.8 s", a zoom slider, a Notes track, a Picture track of thumbnails, and an audio waveform track.

### 2.6 AI agents: "Who is working, what is waiting for you"
- **Live flow** (RUNNING, with a **Pause everything** button): Trend 0 → Script 6 → Edit 7 → Audio mix 8 → … The numbers are items currently sitting in each step. Indigo means an agent is working on it; amber means it's waiting for you.
- **Approval queue (5 waiting):** "Script ready: ChatGPT / OpenAI – *ChatGPT limit kammi aachaa? Indha free prompt trick-a try pannunga*", with **Read script / No** buttons.
- **Background agents** (each shows a schedule, its last run, **Run now** and **Pause**):

| Agent | What it does (quoted from the UI) | Schedule |
|---|---|---|
| **Trend scout** | "Scans Google News (India) and Hacker News every 30 min, scores each topic and raises an alert when one starts going viral." Last run: "Searched YouTube for 'AI tools for students': 14 videos found, kept the 5 most watched." | 30 min |
| **Numbers collector** | "Reads followers, reels, likes and comments from Instagram (4 pages) and YouTube every 10 min. Read only." | 10 min |
| **Script writer** | "Writes a 40–60 s Tanglish script (3 hooks, 4 timed beats, on-screen text, B-roll, caption, cover) for a hot trend. **Text only: no tools, cannot post.**" Waits for Approve / Rewrite / Reject. | On alert or on click |
| **Studio watcher** | "Reads `~/video-editor` every 2 min and works out each reel's stage, what is missing and what is stuck. **Never changes your files.**" | 2 min |

- **"Your skills – start only after your yes"** (on-demand tools):
  - **Audio mixer:** "your becoming-audio-mixer skill (`mix.py`): voice + music + SFX, −14 LUFS. Started from the Studio after your OK."
  - **Cover maker:** generates thumbnails.
  - (more below, cut off in the video)

### 2.7 Social performance / Insight tools / Competitors
- KPI tiles: followers (39,819, LIVE), reels tracked (87), strong, weak.
- A disclaimer about data limits: reach, saves and watch time need the `instagram_manage_insights` permission, and until then they are estimates.
- **Competitors / Track a creator:** enter an `@handle` and get their followers, posts and top reels "using **Instagram Business Discovery** (reads public numbers of other business accounts). Read only, nothing is ever sent to them."

### 2.8 Weekly report
- "The week on one page", "Made just now from live numbers", and **Print / save as PDF**.
- Followers 39.8K (~+718 a day), posts this week, strong and weak counts.
- **Best of the last 30 days**, ranked by an **outperformance multiplier** (12.7×, 10.4×, 10.2×): reel performance divided by the account's average.

### 2.9 Websites
- A site health card for `becomingvignesh.com`: LIVE, up · 200, 541 ms · Good, HTTPS, **no sitemap.xml** (flagged), robots.txt ✓, plus a fix suggestion: "Add a sitemap.xml so Google finds every page faster."
- Visitors (30 days) chart, a "Where they come from" breakdown (Instagram 2.7K, Direct 1.3K, Google 1K), Google Search clicks/CTR, and top pages. Some panels are labelled **DEMO DATA**, so not all of it is wired up yet.

### 2.10 Accounts
- "Connect once, see what works, fix what does not."
- Instagram (Needs a key first), YouTube (Ready), Facebook (Needs a key first).
- "5 connected · 5 working". Each account card shows: **Can post – 0 of 100 used today**, "Views, reach and saves are not shared" (a permission is missing), and "Lasting sign-in, does not run out" (a long-lived token).

### 2.11 Growth hack at the end of the reel
"Just comment **FACTORY** and follow me. Only followers get the link. It's an automatic message." This is an Instagram **comment-to-DM automation** (ManyChat-style, follower-gated). It's a separate tool, not part of the factory app.

---

## 3. Tech stack: what he most likely used

| Layer | Evidence in the video | Likely tool |
|---|---|---|
| App type | `127.0.0.1:3312`, hash routes, reads `~/video-editor` | **Local web app** (dashboard + local backend) running on his Mac |
| Built with | Agents described as "text only, no tools, cannot post", a "skills" section that "start only after your yes", a skill called `becoming-audio-mixer` running `mix.py` | **Inferred:** built with **Claude Code** / the **Claude Agent SDK**. The "skill" and tool-permission wording matches Claude Code skills and agent tool restrictions closely. |
| Frontend | Glassmorphism cards over a sky background, SPA | **React + Vite + TypeScript**, **Tailwind CSS** |
| 3D studio | Walkable isometric rooms, pedestals, spotlights | **Three.js** via **React Three Fiber + drei** |
| Charts | Sparklines, line charts, bar breakdowns | **Recharts** / Chart.js / hand-rolled SVG |
| Waveform | Sound booth and timeline audio track | **wavesurfer.js** (or ffmpeg-generated peaks drawn on canvas) |
| AI brain | "Ask your factory", script writer, trend scoring | **LLM API** (Claude); the agents are LLM calls with restricted tools |
| Audio | `mix.py`, −14 LUFS, true-peak, AAC 48 kHz | **Python + ffmpeg** (`loudnorm` filter), **pydub** / **pyloudnorm** |
| Video analysis | "18 shots · a cut every 3.8 s", thumbnails | **ffmpeg / ffprobe** + **PySceneDetect** |
| Trends | Google News (India), Hacker News, YouTube search | **Google News RSS**, **HN Algolia API**, **YouTube Data API v3** |
| Social data | Followers, reels, likes, comments, "100 posts a day" limit, Business Discovery | **Instagram Graph API** (insights, `business_discovery`, Content Publishing API, which has a 100 posts/24 h cap), **YouTube Data API**, **Facebook Pages API** |
| Website | Uptime, latency, HTTPS, sitemap/robots checks, traffic sources | Simple HTTP probes + **Google Analytics 4 Data API** + **Search Console API** |
| Scheduling | "Runs every 30 / 10 / 2 min", Run now, Pause | Cron-style scheduler (node-cron / APScheduler) |
| Reports | "Print / save as PDF" | Browser print CSS (`window.print()`) |
| Edits | Real edited reels | Done in an editor (Premiere / CapCut / DaVinci); the factory only *watches* the folder |
| DM automation | "Comment FACTORY" | **ManyChat** (or the Instagram Messaging API) |

---

## 4. How to build your own

### 4.1 Recommended stack
- **Frontend:** React + Vite + TypeScript, Tailwind, React Router (hash), TanStack Query, React Three Fiber + drei (3D studio), wavesurfer.js, Recharts.
- **Backend:** Node.js (Fastify) **or** Python (FastAPI). Python is the easier choice if you want ffmpeg, Whisper and audio tooling in the same process.
- **Database:** SQLite (local, zero setup) through Drizzle/Prisma or SQLModel. Move to Postgres/Supabase if you later go multi-user or SaaS.
- **Jobs:** node-cron / APScheduler for local use; BullMQ + Redis if you scale out.
- **File watching:** chokidar (Node) or watchdog (Python) on your edits folder.
- **AI:** Claude API (or the Claude Agent SDK) for agents; faster-whisper for captions/transcripts.
- **Media:** ffmpeg, PySceneDetect, pyloudnorm, Pillow (cover maker).
- **Real-time UI:** Server-Sent Events or WebSocket to push agent status ("indigo/amber") live.

### 4.2 Data model (core tables)
```
Trend        id, topic, headline, score, speed, volume_24h, sources[], sparkline[], status
Script       id, trend_id, hooks[3], beats[4], on_screen_text, broll, caption, cover_idea, status(pending|approved|rewrite|rejected)
Reel         id, title, account_id, script_id, stage(idea|script|shoot|edit|audio|cover|caption|approval|scheduled|live), folder_path, scheduled_at
Asset        id, reel_id, kind(raw|edit|audio|cover|caption), path, version
ReviewNote   id, reel_id, asset_version, timecode_ms, text, resolved
Agent        id, name, description, schedule, enabled, allowed_tools[]
AgentRun     id, agent_id, started_at, finished_at, summary, status
Approval     id, kind, ref_id, title, preview, status, created_at
Account      id, platform, handle, token_ref, scopes[], posts_used_today
PostMetric   id, reel_id, platform_post_id, likes, comments, views, reach, saves, captured_at
Website      id, url, status_code, latency_ms, https, has_sitemap, has_robots, checked_at
```

### 4.3 The pipeline (a state machine per reel)
```
Trend scout ──alert──► Script writer ──► [APPROVAL] ──► Shoot (you)
   ──► Edit (you, in ~/video-editor; Studio watcher detects it)
   ──► Audio mixer skill [after your yes] ──► Cover maker ──► Caption writer
   ──► [APPROVAL: final review with timestamp notes] ──► Scheduler ──► Post via API
   ──► Numbers collector tracks performance ──► Winners / Weekly report
```
Rule: **every agent that writes or publishes needs a human approval first.** Read-only agents (scouts, collectors, watchers) run on their own.

### 4.4 The agents in detail

**1. Trend scout (every 30 min)**
- Pull Google News RSS (`news.google.com/rss/search?q=<keyword>&hl=en-IN&gl=IN`) for your niche keywords, the Hacker News top stories, and YouTube search results for each topic.
- Cluster headlines by topic (with an LLM or embeddings).
- **Volume** = articles in the last 24 h. **Speed** = this 24 h divided by the 7-day daily average.
- **Viral score (0–100)** = a weighted mix of speed, volume, source diversity, YouTube view velocity, and fit with your niche (an LLM rating).
- Raise an alert when the score crosses a threshold. That triggers the script writer.

**2. Script writer (on alert or on click)**
- Text only: give it no tools and no posting rights.
- Prompt it to return JSON: 3 hook options, 4 timed beats (40–60 s), on-screen text, B-roll ideas, caption + hashtags, and a cover-text idea, written in your language and style (Tanglish here).
- Few-shot it with your top-performing scripts (from Winners) so it learns your voice.
- Output goes to the **Approval queue** with Approve / Rewrite / Reject.

**3. Studio watcher (every 2 min)**
- Scan your edits folder with a naming convention like `EDIT_011_<slug>_DRAFT2.mp4`.
- Use ffprobe to get duration, resolution and audio specs.
- Work out the stage (has a raw file? an edit? mixed audio? a cover? a caption?) and flag what's missing or stuck (no change in N days).
- **Read only:** it never modifies files.

**4. Numbers collector (every 10 min)**
- Instagram Graph API: `/{ig-user-id}?fields=followers_count,media_count`, `/{ig-user-id}/media?fields=like_count,comments_count,timestamp,permalink,thumbnail_url`, plus `/insights` for reach, saves and plays (needs `instagram_manage_insights`).
- YouTube Data API: `channels.list` (statistics) and `videos.list` (statistics).
- Store snapshots so you can draw growth charts (e.g. "+718 a day").

**5. Skills (run only after you say yes)**
- **Audio mixer (`mix.py`):** mix voice + music (ducked) + SFX with ffmpeg; normalise to **−14 LUFS integrated, −1 dBTP**; export **AAC 48 kHz**; report LUFS, peak and loudness range back to the Sound booth.
  ```bash
  ffmpeg -i voice.wav -i music.mp3 -filter_complex \
   "[1]volume=0.15[m];[0][m]amix=inputs=2:duration=first,loudnorm=I=-14:TP=-1:LRA=11" \
   -c:a aac -ar 48000 out.m4a
  ```
- **Cover maker:** pull a frame (`ffmpeg -ss`) and add bold text with Pillow, or use an image-generation model.
- **Caption writer:** transcribe with faster-whisper, then have the LLM write a caption, hashtags and burned-in subtitles (SRT/ASS).
- **Shot analysis:** PySceneDetect gives the "18 shots · a cut every 3.8 s" stat and timeline thumbnails.

**6. Ask your factory (chat)**
- An LLM with **read-only tools** over your DB: `list_trends`, `get_reel_metrics`, `find_stuck_reels`, `get_approvals`. This is how it answers "What should I post next?" and "What is stuck right now?"

### 4.5 Analytics logic
- **Outperformance multiplier** (12.7×): reel engagement ÷ the median engagement of your last 30 reels.
- **Strong / Weak:** above 2× is strong, below 0.5× is weak.
- **Weekly report:** one React page with print CSS, so `window.print()` saves it as a PDF.
- **Competitors:** Instagram `business_discovery` (`/{your-ig-id}?fields=business_discovery.username(handle){followers_count,media{like_count,comments_count}}`). This only works for Business/Creator accounts.

### 4.6 Posting
- Instagram Content Publishing API: create a container (`media_type=REELS`, `video_url`, `caption`), then call `media_publish`. The limit is **100 posts per 24 h**, which is the "0 of 100 used today" counter.
- YouTube: `videos.insert` (upload as Shorts).
- Facebook: Pages video/reels API.
- A scheduler posts at the chosen slot **only if `approval.status = approved`**.

### 4.7 The 3D studio (optional wow factor)
- React Three Fiber scene: one room per pipeline stage, a coloured spotlight per room, and HTML panels inside rooms (drei `<Html>`) showing live data (queue lists, waveform).
- Reel thumbnails as textured planes on pedestals in the posting room.
- Camera fly-through with drei `<CameraControls>` or GSAP.
- Free low-poly assets: Kenney.nl, Poly Pizza, Sketchfab (CC0).
- **Build this last.** It's eye candy; the value is in the pipeline and the agents.

---

## 5. Build plan (phases)

| Phase | What to build | Time (solo, with AI coding help) |
|---|---|---|
| 1 | Vite + React shell, sidebar, glass theme, SQLite, Accounts page (IG/YT OAuth) | 3–5 days |
| 2 | Numbers collector + Social performance + Weekly report | 4–6 days |
| 3 | Trend scout + Trend radar + viral scoring | 4–6 days |
| 4 | Script writer agent + Approval queue + "Ask your factory" chat | 3–5 days |
| 5 | Production studio kanban + Studio watcher (folder scan) | 4–6 days |
| 6 | Review player with timestamp notes, timeline, waveform | 5–7 days |
| 7 | Skills: audio mixer, cover maker, captions | 4–6 days |
| 8 | Scheduled posting with an approval gate | 3–5 days |
| 9 | Websites monitor + GA4/Search Console | 2–4 days |
| 10 | 3D "Walk the studio" | 5–10 days |

**MVP (about 3 weeks):** phases 1–4, which gives you trends, scripts, approvals and analytics.

---

## 6. Accounts and keys you'll need
- **Meta developer app** linked to an Instagram **Business/Creator** account and a Facebook Page. Scopes: `instagram_basic`, `instagram_manage_insights`, `instagram_content_publish`, `pages_read_engagement`, `pages_show_list`. Exchange for a **long-lived token** ("lasting sign-in"). Publishing needs Meta app review.
- **Google Cloud project:** YouTube Data API v3 (an API key for search; OAuth for your channel and uploads), GA4 Data API, Search Console API.
- **LLM API key** (Anthropic).
- **ManyChat** (optional) for the "comment a keyword → get the link" funnel.

---

## 7. What's not visible in the video
- The audio is spoken Tamil/Tanglish; this analysis relies on what's on screen, not a transcript.
- The creator never names his framework, database or hosting. Section 3 marks each of those as inferred.
- Some dashboard panels are labelled **DEMO DATA**, so parts of his version aren't wired up yet either.
