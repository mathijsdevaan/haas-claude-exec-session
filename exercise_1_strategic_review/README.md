# Exercise 1 — Strategic Review

**Time budget:** 25 minutes
**Format:** Solo at your laptop
**Deliverable:** A polished Word document (`board_opening_remarks.docx`) **with at least one embedded chart** that captures your top finding.

---

## The scenario

You're **Catherine Park**, CEO of **Meridian Technologies** — a publicly
traded B2B SaaS company in the project management / team collaboration
space (competitors: Asana, Monday.com, Smartsheet, Atlassian). You took
over a year ago.

You're heading into your **first annual strategic review with the board,
two weeks from today**. Your team has assembled the briefing pack:
**12 documents and 24 quarters of data — about 50 pages of material**.

You need to walk into that meeting with a clear point of view on where
Meridian stands and what comes next.

## What you'll do in 25 minutes

1. **Get up to speed** on where Meridian stands strategically.
2. **Identify the 3 biggest issues** a board would want to hear about.
3. **Generate at least one chart** that captures your top finding.
4. **Draft your 5-minute opening board statement** as a polished Word
   document with the chart embedded.

## Step 1 — Download the data

Open Claude Code in a folder on your laptop (a fresh empty folder works
fine — call it `meridian/` or anything you like). Then paste this prompt:

```
Download this zip and unzip it into the current folder:
https://github.com/mathijsdevaan/haas-claude-exec-session/raw/main/exercise_1_strategic_review/exercise_1_data.zip
```

Claude will fetch the zip, extract it, and you should see 12 files appear
in your folder.

> If the download fails, you can also grab the zip manually
> [here](exercise_1_data.zip) and unzip it into your working folder.

## Step 2 — Run the exercise

Now paste this prompt verbatim:

```
I'm Catherine Park, the CEO of Meridian Technologies, heading into my first
annual board strategic review in two weeks. First, list every file in this
folder with a one-line description and an estimated page count or row count,
so I can see how much material we're working with. Then synthesize: (1) where
is Meridian right now strategically, (2) what are the 3 biggest issues a
board would want to hear about, (3) what's the strongest evidence in the
materials for each — cite specific files and numbers. Then ask me what you
should do next.
```

After Claude's first synthesis, push it further:

- *"Which of these issues is most urgent? Why?"*
- *"What's the counter-argument to your top concern?"*
- *"Now make me at least one chart that visualizes the most important trend in the financials. Try Python first — install whatever you need. If that doesn't work on this machine, ask me what alternatives you have and we'll figure it out. The goal is one good visual, not a perfect tool."*
- *"Now draft my 5-minute opening board statement as a Word document called `board_opening_remarks.docx`. Include a 1-line headline, 3 issues with specific evidence, my one ask of the board, and embed (or reference) the chart you just made."*

## A note on the chart step

The chart matters. A board memo with a line chart of revenue trajectory
or a bar chart of segment ARR over time is dramatically more persuasive
than the same memo as text alone.

**Don't fight failure.** If matplotlib isn't installed and pip isn't
working, that conversation with Claude — *"what else can you do? plotly?
an Excel chart? an HTML file with inline SVG? a markdown table?"* — is
itself a learning moment. Whatever Claude can produce on your machine is
the right answer. The point is to feel that Claude has tools and adapts.

## What's in the zip

| File | What it is |
|------|------------|
| `meridian_financials_2022_2025.csv` | Quarterly P&L: revenue, gross margin, OpEx, FCF, ARR (16 quarters) |
| `meridian_kpis_2024.csv` | NRR, GRR, NPS, churn by segment, sales productivity, magic number (8 quarters) |
| `meridian_segments_overview.md` | SMB / mid-market / enterprise breakdown |
| `meridian_earnings_call_q1_2025.txt` (Q1–Q4) | Last four earnings call transcripts |
| `meridian_strategic_plan_2023_2026.md` | Prior CEO's strategic plan |
| `meridian_product_roadmap_2025.md` | Current product roadmap with slip status |
| `meridian_employee_survey_2025.md` | Themes from the annual employee survey |
| `meridian_q4_2024_press_release.md` | Most recent earnings press release |
| `meridian_board_memo_strategic_outlook_2024.md` | Last year's board memo on strategic outlook |

## If you get stuck

- **Claude is rambling:** ask it to be more specific. *"Cite the file and the number. One paragraph per issue."*
- **Claude is being too cautious:** *"I'm the CEO. Give me your honest read, not a list of things to consider."*
- **The chart isn't rendering:** ask Claude what tools it actually has on this machine, and pick the one that works. Excel chart, HTML+SVG, even a well-formatted markdown table — all acceptable.
- **The .docx isn't being produced:** *"Use the docx skill to write the Word file. Save it in this folder as `board_opening_remarks.docx`."*
- **Running out of time:** drop ambition. *"Draft just the headline and the top issue with evidence and one chart. Skip the rest."*

## What we'll discuss in the regroup

We'll bring everyone back together at the 25-minute mark. Be ready to share:

- **One issue you flagged** that surprised you.
- **One thing Claude saw** that you would have missed.
- **One thing Claude got wrong** (or that you pushed back on).
- **What Claude did when chart generation hit a snag** (if it did).

The goal is not to "finish" — the goal is to feel what it's like to have
a research analyst in a folder, working at the speed of thought.
