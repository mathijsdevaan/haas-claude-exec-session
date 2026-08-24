# The Morning Brief

It's 6:30 AM. Eight things arrived overnight, and there's a data room you've
never had time to read. In the next few minutes, you will be instructing an
AI agent to read all of it, decide what matters, write you a two-minute
spoken briefing, and read it to you in a real voice. Then you will tell it
to interview you and rebuild the brief as yours — and to turn the numbers
into a dashboard. And that is just the start: you can put agents to work to
further build out this tool to make it match your preferences.

## Who you are

**Catherine Park, CEO of Meridian Technologies** (NASDAQ: MRDN) — a B2B
software company selling project-management tools to businesses. Boulder,
Colorado. About 2,400 employees, about $400 million in revenue last year.
You took over eighteen months ago and are midway through repositioning the
company around AI agents. It is **Thursday, August 27, 6:30 AM**, and the
board meets in two weeks.

People you'll hear about:

| Name | Role |
|---|---|
| Diane Okafor | Chair of the board |
| David Hoyt | CFO |
| Priya Chen | Chief of staff |
| Sofia Grant | GM, Enterprise |
| Marcus Webb | Enterprise customer success |
| Jonas Meyer | VP Agent Platform (co-founder of Helio Labs, which you acquired) |
| Tara Linwood | Head of investor relations |

Competitors: Asana, Monday.com, Smartsheet, Atlassian.

Four terms you'll hear:
**ARR** — annual recurring revenue, the subscription run-rate.
**NRR** — net revenue retention: what last year's customers spend this year
(above 100 = existing customers grow).
**Logo churn** — the share of customers who leave each year.
**CAC payback** — months of revenue it takes to earn back the cost of
winning a customer.

## Act 1 — run it

Open **Claude Code** or **Codex** in the desktop app, start in an empty
folder (or any folder you use for this session), and paste this prompt:

```
Download https://github.com/mathijsdevaan/haas-claude-exec-session/archive/refs/heads/main.zip
into a new subfolder of our current workspace and unpack it there. Inside
the unpacked repo, go into the morning_brief folder, read AGENTS.md, and
follow it exactly from start to finish. It's Thursday morning and I'm the
CEO of Meridian Technologies — get me my morning brief. Work autonomously,
make sensible choices without asking me, and finish by playing the audio
out loud.
```

If your agent asks for permission along the way (to download, install, or
play audio), approve it — that's the tool doing its job.

**Already have this folder on your machine?** (Downloaded the zip yourself,
or got it by AirDrop/USB.) Use this prompt instead:

```
I've already put the haas-claude-exec-session folder in our current
workspace. Open its morning_brief folder, read AGENTS.md, and follow it
exactly from start to finish. It's Thursday morning and I'm the CEO of
Meridian Technologies — get me my morning brief. Work autonomously, make
sensible choices without asking me, and finish by playing the audio out loud.
```

## Act 2 — make it yours

When the first brief has played, paste:

```
Now interview me and rebuild this brief for me personally — this folder
has instructions for that.
```

Answer the questions. Your next brief will use your name, your seat at the
Meridian table, your priorities, your length, and your voice.

## Act 3 — see it, not just hear it

Then paste:

```
Now build me a dashboard of Meridian's numbers I can glance at after the
brief — this folder has instructions for that. Open it when it's ready.
```

One self-contained page opens in your browser: the same numbers your brief
just quoted, as charts.

## Act 4 — build it out

This tool is a starting point, and you're the one holding the keys. Tell
your agent what you want, in plain English — there's no script for this
act. A few sparks to get you ideating:

- **Rewrite the rules.** `Add a rule to AGENTS.md: every brief must end
  with one risk nobody inside the company is talking about. Then rebuild
  my brief so I can hear the difference.`
- **Act on the brief.** `Draft my reply to Marcus committing to the
  Cascade CIO meeting before Labor Day, in my voice, ready to send.`
- **Change the format.** `Rebuild my brief in Spanish (or Dutch, or
  Mandarin) with a matching voice — I want it for my commute.`
- **Go meta.** `Create a skill called board-qa: when I invoke it, grill
  me one question at a time with the five hardest questions Diane could
  ask at the September board meeting, then score my answers.`

Steal one, or invent your own. If the folder doesn't have the data your
idea needs, your agent will tell you — ask for the closest version it can
build.

## Notes

- **Use the desktop app.** The web versions of Claude Code and Codex can
  write the brief but can't play audio on your machine.
- No accounts, no git, no installs required up front — the agent handles
  everything, including the text-to-speech tooling.
- If the voice comes out robotic, that's the last-resort fallback: the
  neural voice service wasn't reachable at all. The agent is instructed to
  retry and switch neural voices before ever letting that happen.
- The dashboard is one HTML file with zero internet dependencies — it works
  with wifi off.
- What's in here: `inbox/` (what arrived overnight), `data/` (the company's
  numbers, memos, and transcripts), and `AGENTS.md` (the instructions your
  agent follows — worth reading after you've heard the brief).
