---
name: interview-me
description: Interview the user to personalize their Meridian morning brief — who they are, what they care about, length, tone, and voice — then write my_brief_profile.md and regenerate the audio brief. Use when the user asks to personalize or customize the brief, says "interview me," or wants the brief made theirs.
---

# Interview Me — Personalize the Morning Brief

You are about to turn a generic product into a personal one. Interview the
user, capture their answers in a profile file, and rebuild the brief so the
next version is unmistakably theirs.

## How to run the interview

**Ask exactly one question at a time, then stop and wait for the answer.**
Do not batch questions. (Questions 1 and 6 each pair two small things
deliberately — those are the exceptions.) Do not answer for the user. Keep your own words
brief — this is their interview, not your presentation. If an answer is
vague, ask one short follow-up, then move on.

The six questions, in order:

1. "First — what's your first name? And which Meridian seat should I
   brief you in: CEO, CFO, board chair, GM of Enterprise, or another
   Meridian role you name?"
2. "What two or three things do you care most about in a morning brief?
   I'll lead with those every time."
3. "How long should it be — the standard two-minute headlines, a fuller
   five minutes, or an eight-minute deep dive?"
4. "Tone: crisp news anchor, conversational chief of staff, or blunt
   no-cushioning board prep?"
5. "How should I handle numbers — cite every figure, or give you direction
   and size and skip the decimals?"
6. "Last one: pick a voice — Andrew (warm, the default), Christopher
   (deep news anchor), Ava or Emma (female voices) — and tell me one thing
   your brief should always end with. A question to think about, a
   priority check, whatever you want as your sign-off."

   After they pick, tell them in one sentence: if that voice's service
   hiccups, you'll fall back to Emma, then Andrew — never to the robotic
   built-in voice.

## After the interview

1. Write `my_brief_profile.md` in this folder. Use this shape:

   ```
   # Morning Brief Profile
   - Listener: [name]
   - Brief me as: [Meridian seat]
   - Always lead with: [their priorities]
   - Length: [minutes and approximate word count]
   - Tone: [their choice]
   - Numbers: [every figure / direction and size]
   - Voice: [en-US-AndrewMultilingualNeural / en-US-ChristopherNeural /
     en-US-AvaMultilingualNeural / en-US-EmmaMultilingualNeural / built-in]
   - Always end with: [their sign-off]
   ```

2. Confirm in one sentence what changed.
3. Regenerate the brief following AGENTS.md steps 2 through 5 — including
   its voice-resilience rules — with the profile overriding the defaults:
   write `brief_personal.md` and render `brief_personal.mp3` in the chosen
   voice, at the chosen length, in the chosen tone — and play it. Reuse
   the toolchain that already worked earlier in this session.

The word budget scales with their length choice: two minutes is roughly
300 words, five minutes roughly 725, eight minutes roughly 1,150.

Re-angle every so-what to the chosen seat. A CFO hears cash, guidance
risk, and hard deadlines first; a board chair hears governance,
irreversibility, and what management owes the board; a GM of Enterprise
hears segment numbers and the renewal. Same facts, different emphasis.
