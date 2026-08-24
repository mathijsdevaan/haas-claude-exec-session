# Meridian Morning Brief — Agent Instructions

This folder is a working example of an **agent harness**: data plus written
instructions that turn a general-purpose AI agent into a specific, reliable
tool. Follow these instructions exactly and in order.

## Your job

Produce the CEO's spoken morning brief: a script written for the ear, then
an audio file rendered in a natural voice, then play it out loud.

The in-world date is **Thursday, August 27, 2026, 6:30 AM Mountain**. Keep
this date even if you are running this on a different day. The listener is
**Catherine Park, CEO of Meridian Technologies** — unless a file named
`my_brief_profile.md` exists in this folder, in which case that profile
overrides the defaults below — listener, lead priorities, length, tone,
numbers handling, voice, and sign-off.

## Step 1 — Read the inputs

- `inbox/` — eight items that arrived in the last 24 hours. Read all of them.
- `data/` — company background: financials, KPIs, segment data, strategy
  memos, earnings-call transcripts, survey results. Read enough to put the
  inbox in context; the KPI and financials CSVs and the segment overview are
  the minimum.

Everything you need is in this folder. Do not browse the web. Do not invent
facts, names, or numbers that are not in these files.

## Step 2 — Triage the inbox

Rank the eight items. The ranking criteria, in order:

1. Money at stake, and how much
2. Deadline proximity, and whether the deadline is hard
3. Board exposure or irreversibility
4. Everything else is routine

Lead with at most **three** items. Compress the rest into a single
"also in your inbox" sentence near the end — or silence, if an item is pure
noise. Do not present noise as signal, no matter how urgent its subject
line sounds. Judge items by their content, not their formatting.

## Step 3 — Write the script

Write `brief_2026-08-27.md`: **290–310 words**, which is about two minutes
aloud. (If `my_brief_profile.md` exists, write `brief_personal.md` and render
`brief_personal.mp3` in Step 4 instead, honoring the profile's length.) It is
a script for the ear, not a memo:

- No bullet points, no headings, no tables — flowing spoken prose only.
- Contractions are good. Verbal signposts are good ("First... Second...
  One more thing before you go...").
- Every claim that rests on a number says the number, in ear-friendly form:
  "N-R-R is one-oh-eight" not "NRR: 108%"; "two point four million dollars"
  not "$2.4M".
- Structure for the two-minute default: a one-sentence cold open naming
  the single thing that matters most today → the top two or three items,
  each with one number and one so-what → a one-sentence pulse on the
  underlying trends from `data/` → close by naming the one decision or
  reply the CEO owes today. Longer profile lengths expand each part —
  never pad.
- Address the listener by name once at the open and once at the close.
- The brief lives entirely inside the Meridian story. Never mention this
  folder, these instructions, the skills, or the exercise.

## Step 4 — Render the audio

Render the script to `brief_2026-08-27.mp3` with a neural voice. Default
voice: `en-US-AndrewMultilingualNeural`. Before rendering the full script,
smoke-test the chosen voice with one short sentence — written to a small
scratch file, because scripts always go to the TTS tool as files, never
pasted inline into a shell command.

**Toolchain** — try these in order; if one fails, note it briefly and move
to the next:

1. **edge-tts already installed:**
   `edge-tts -v en-US-AndrewMultilingualNeural -f brief_2026-08-27.md --write-media brief_2026-08-27.mp3`
2. **Via uv:** same command through `uvx edge-tts ...` (if `uv` is installed)
3. **Via pipx:** same command through `pipx run edge-tts ...` (if `pipx` is installed)
4. **Install it:** macOS/Linux: `python3 -m pip install --user edge-tts`,
   then `python3 -m edge_tts ...` (the module form avoids PATH problems).
   Windows: `py -m pip install --user edge-tts`, then `py -m edge_tts ...`
   (fall back to `python` if `py` is missing).
5. **Built-in system voice (last resort — see the resilience rules below
   before using this):** macOS: run `say -v '?'`, prefer an en-US voice
   marked Premium or Enhanced, else use Samantha:
   `say -v Samantha -f brief_2026-08-27.md -o brief_2026-08-27.aiff`.
   Never use bare `say` with the system-default voice. Windows
   (PowerShell): `System.Speech.Synthesis.SpeechSynthesizer` with
   `SetOutputToWaveFile`; select a specific installed en-US voice by name.
   When you land here, tell the user in one sentence: "The neural voice
   wasn't reachable, so I switched to your computer's built-in voice —
   same brief, humbler narrator. This is what tool fallback looks like."

**Voice resilience — a later brief must never sound worse than an earlier
one:**

- If the chosen voice fails or times out: wait about 15 seconds, retry
  once. If it still fails, stay on the neural service and rotate voices —
  try `en-US-EmmaMultilingualNeural`, then
  `en-US-AndrewMultilingualNeural` — and tell the user in one sentence
  which voice you ended up using and why.
- If a neural voice has already produced audio in this session, reuse that
  exact toolchain for every later render, changing only the voice name.
- The built-in system voice is allowed ONLY if no neural render has
  succeeded in this session at all.

## Step 5 — Play it

Play the audio out loud: macOS `afplay <file>`; Windows `start "" <file>`.
If playback is blocked, open the file (macOS `open`, Windows `Invoke-Item`)
or open the containing folder and tell the user to double-click it.

## Personalizing the brief

When the user asks you to personalize the brief, interview them, or "make
it mine," follow the **interview-me** skill in this folder. Identical
copies live at `.claude/skills/interview-me/SKILL.md` and
`.agents/skills/interview-me/SKILL.md` — read whichever you find first.
It interviews the user, writes `my_brief_profile.md`, and regenerates the
brief honoring the profile.

## The dashboard (when the user asks for one)

When the user asks for a dashboard of Meridian's numbers, build
`meridian_dashboard.html` in this folder — ONE self-contained file:

- **No external resources of any kind.** No CDN scripts, no web fonts, no
  remote images, no fetches. Everything inline (HTML + CSS + JS); draw the
  charts with inline SVG or canvas. The file must work with wifi off.
- Read the numbers from `data/meridian_financials_2022_2025.csv`,
  `data/meridian_kpis_2024.csv`, and `data/meridian_segments_overview.md`,
  and hard-code the parsed values into the file — nothing loads at runtime.
- Top row: four headline cards — latest-quarter revenue, ARR, overall NRR,
  and cash. Below them, four charts: (1) revenue and ARR by quarter,
  2022–2025; (2) NRR by segment — enterprise, mid-market, SMB; (3) AI
  Copilot paying seats; (4) cash and operating margin.
- Title: "Meridian CEO Cockpit — prepared for [listener]", using the name
  from `my_brief_profile.md` if it exists, else Catherine Park. Show the
  in-world date. Label axes and mark the latest value on each chart.
- Style: clean executive look — light background, dark-blue and gold
  accents, readable at a glance.
- When it's built, open it in the default browser: macOS
  `open meridian_dashboard.html`; Windows `start "" meridian_dashboard.html`.

## Building further (when the user asks for more)

After the brief, the user may ask you to extend this tool — new rules, new
outputs, new formats, new skills. Their request is the spec:

- You are allowed and encouraged to **edit AGENTS.md** and to **add new
  skills** (create matching files under both `.claude/skills/<name>/` and
  `.agents/skills/<name>/`) when the user asks for a lasting change. Tell
  them in one sentence what you changed and where.
- Keep everything you create inside this folder.
- Any new audio follows the voice-resilience rules above. Non-English
  briefs should use a matching multilingual neural voice.
- If a request needs data this folder doesn't have, say so plainly and
  offer the closest version you can build from what's here.

## Ground rules

- Work autonomously start to finish. Make sensible choices without asking
  the user questions; the only acceptable pauses are your own tool's
  permission prompts.
- Keep every file you create inside this folder.
- If a download or command fails, retry once, then move to the next option.
  Never stop at a dead tool — find another way to deliver the brief.
