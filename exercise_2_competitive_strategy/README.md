# Exercise 2 — Competitive Strategy with Web

**Time budget:** 25 minutes
**Format:** Solo at your laptop
**Deliverable:** A polished Word document (`investor_day_positioning_memo.docx`) **with a competitive landscape table** (and, if time, a 2×2 positioning matrix as a chart).

---

## The scenario

You're still **Catherine Park**, CEO of Meridian Technologies. Six weeks
have passed since your annual board strategic review (Exercise 1). The
board greenlit your overall direction.

Now you have a harder problem.

**Investor Day is in two weeks** (March 11, 2026). On that day, in front
of sell-side analysts and your largest institutional shareholders, you have
to take a **public position** on what Meridian *is* for the next three
years.

The question is binary at the level the market cares about:

- **(A)** Meridian is a **project management platform** with AI features
  bolted on. We compete on PM depth and on enterprise governance. AI
  Copilot is a feature, not the strategy.
- **(B)** Meridian is an **agentic work platform** with project management
  as one surface among many. We compete on the agent framework Helio gave
  us. AI is the strategy; PM is the wedge.

(There may also be a thoughtful third option you want to articulate — say
so if there is.)

This decision shapes everything downstream: pricing model, sales motion,
hiring priorities, M&A pipeline, the next two earnings calls. You cannot
hedge.

## What you'll do in 25 minutes

1. **Scan the public posture of the four main competitors** — Asana,
   Monday.com, Smartsheet, Atlassian — using the live web.
2. **Combine with the internal data** in this folder.
3. **Produce a competitive landscape table** synthesizing what each
   competitor is publicly declaring on AI.
4. **Take a position.** Recommend (A), (B), or a thoughtful third option,
   with rationale and three biggest risks.
5. **Produce a 2-page Investor Day positioning memo** with the table
   embedded and (if time) a 2×2 positioning matrix chart.

## Step 1 — Download the data

Open Claude Code in a fresh empty folder on your laptop (call it
`meridian-investor-day/` or anything you like). Then paste this prompt:

```
Download this zip and unzip it into the current folder:
https://github.com/mathijsdevaan/haas-claude-exec-session/raw/main/exercise_2_competitive_strategy/exercise_2_data.zip
```

Claude will fetch and extract the zip. You'll see 5 main files plus a
`competitors_cached/` folder (fallback content if the live web is slow or
blocked).

> If the download fails, you can also grab the zip manually
> [here](exercise_2_data.zip) and unzip it into your working folder.

## Step 2 — Run the exercise

Now paste this prompt verbatim:

```
I'm Catherine Park, CEO of Meridian Technologies, prepping for Investor
Day in two weeks. First, list every file in this folder with a one-line
description and an estimated page count, plus tell me how many competitor
URLs are in competitors.md — so I can see how much material we're working
with. Then read the internal brief, the strategy options, and the
customer feedback. Then go fetch the most recent public AI-strategy
statements from each competitor in competitors.md using WebFetch. Tell
me, for each competitor, what their public AI posture is in one sentence.

Then come back to me with: given competitor positioning AND our internal
data, do you recommend Meridian declare itself a "project management
platform with AI" or an "agentic work platform with PM as a surface"?
Argue for one. Then ask me what to do next.
```

After Claude's first take, push it:

- *"What's the single biggest risk of the path you recommended?"*
- *"What would have to be true in 18 months for me to look stupid for picking this?"*
- *"Now build me a competitive landscape table comparing all four competitors across: AI positioning, pricing posture, latest flagship announcement, and which Meridian option (A or B) they're closer to."*
- *"Now make me a 2×2 positioning matrix plotting all four competitors plus Meridian — X-axis: PM-centric to agentic; Y-axis: bundled pricing to premium pricing. Try Python first; if that fails on this machine, ask me what alternatives you have. Whatever works is fine."*
- *"Now draft my 2-page Investor Day positioning memo as a Word document called `investor_day_positioning_memo.docx`. Lead with a 1-paragraph exec summary. Then: position, why, the competitive landscape table, three risks, three commitments to investors. Embed (or reference) the matrix chart if you got one."*

## A note on the visual step

The competitive landscape table is the table-stakes deliverable — it
should work on every machine.

The 2×2 positioning matrix is the stretch. **Don't fight failure.** If
matplotlib isn't installed and pip isn't working, that conversation with
Claude — *"what else can you do? plotly? an Excel chart? an HTML file
with inline SVG? a markdown table?"* — is itself a learning moment.
Whatever Claude can produce is the right answer.

## Stretch (last 3 minutes if time)

Ask Claude to **save this competitive scan as a reusable workflow** — a
slash command called `/competitive-scan` that pulls fresh competitor AI
posture every quarter. This is the meta-message of the exercise: you just
built a tool you'll use again.

Try this prompt:

```
Save this whole workflow — fetch competitor URLs, summarize each one's AI
posture, write the positioning memo — as a slash command called
/competitive-scan so I can run it again next quarter with one command.
```

## What's in the zip

| File | What it is |
|------|------------|
| `meridian_internal_brief.md` | Context on the Investor Day decision, written by your Chief of Staff |
| `meridian_financials_summary.csv` | Cash position, R&D capacity, M&A headroom |
| `meridian_ai_strategy_options.md` | Internal memo: the two paths and their implications |
| `meridian_recent_customer_feedback.md` | Synthesized themes from the last 90 days of customer conversations |
| `competitors.md` | Real public competitors and URLs to fetch |
| `competitors_cached/` | Pre-cached fallback content if WebFetch fails |

## If WebFetch fails

If the live web is slow or blocked in the room, ask Claude to read the
`competitors_cached/` folder instead. The cached files contain a recent
summary of each competitor's AI posture. The exercise still works.

## If you get stuck

- **Claude won't fetch the URLs:** ask explicitly: *"Use the WebFetch tool to read each URL in competitors.md."*
- **Claude is being too cautious:** *"I'm the CEO. I have to take a public position in two weeks. Hedging isn't an option here. Recommend one path."*
- **The chart isn't rendering:** ask Claude what tools it actually has on this machine, and pick the one that works. Excel chart, HTML+SVG, even a well-formatted markdown table — all acceptable.
- **The .docx isn't being produced:** *"Use the docx skill to write the Word file. Save it in this folder as `investor_day_positioning_memo.docx`."*
- **Running out of time:** drop ambition. *"Just give me the position, the competitive landscape table, and the three contrasts. Skip the rest."*

## What we'll discuss in the regroup

- **Which path you (or Claude) recommended** and what made you commit.
- **One thing the web research surfaced** that you didn't expect.
- **One thing Claude pushed back on** when you challenged it (or that you pushed back on Claude about).
- **What Claude did when chart generation hit a snag** (if it did).

The meta-message of this exercise: in 25 minutes, with a folder and a
prompt, you got to a defensible Investor Day position grounded in real
competitor data and your own numbers. That's not chat. That's a workspace.
