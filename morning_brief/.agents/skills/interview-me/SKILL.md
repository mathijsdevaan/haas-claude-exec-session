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
Do not batch questions. (The final question pairs voice and sign-off
deliberately — that pair is the one exception.) Do not answer for the user. Keep your own words
brief — this is their interview, not your presentation. If an answer is
vague, ask one short follow-up, then move on.

The six questions, in order:

1. "First — who am I briefing? Give me your name, and tell me whether I
   should brief you as Meridian's CEO, another Meridian role (CFO, board
   member...), or as yourself in your real job."
2. "What two or three things do you care most about in a morning brief?
   I'll lead with those every time."
3. "How long should it be — two-minute headlines, the standard five
   minutes, or an eight-minute deep dive?"
4. "Tone: crisp news anchor, conversational chief of staff, or blunt
   no-cushioning board prep?"
5. "How should I handle numbers — cite every figure, or give you direction
   and size and skip the decimals?"
6. "Last one: pick a voice — Andrew (warm, the default), Christopher
   (deep news anchor), Ava or Emma (female voices) — and tell me one thing
   your brief should always end with. A question to think about, a
   priority check, whatever you want as your sign-off."

## After the interview

1. Write `my_brief_profile.md` in this folder. Use this shape:

   ```
   # Morning Brief Profile
   - Listener: [name]
   - Brief me as: [role]
   - Always lead with: [their priorities]
   - Length: [minutes and approximate word count]
   - Tone: [their choice]
   - Numbers: [every figure / direction and size]
   - Voice: [en-US-AndrewMultilingualNeural / en-US-ChristopherNeural /
     en-US-AvaMultilingualNeural / en-US-EmmaMultilingualNeural / built-in]
   - Always end with: [their sign-off]
   ```

2. Confirm in one sentence what changed.
3. Regenerate the brief following AGENTS.md steps 2 through 5, with the
   profile overriding the defaults: write `brief_personal.md` and render
   `brief_personal.mp3` in the chosen voice, at the chosen length, in the
   chosen tone — and play it.

The word budget scales with their length choice: two minutes is roughly
300 words, five minutes roughly 725, eight minutes roughly 1,150.

If the user asked to be briefed in their real job rather than a Meridian
role, keep the Meridian facts but reframe the "so what" for an outside
listener — what would an executive in their seat want to notice about a
company in this situation?
