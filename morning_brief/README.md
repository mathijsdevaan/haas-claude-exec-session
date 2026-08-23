# The Morning Brief

It's 6:30 AM. You're the CEO of Meridian Technologies. Eight things arrived
overnight, and there's a data room you've never had time to read. In the
next few minutes, an AI agent will read all of it, decide what matters,
write you a five-minute spoken briefing, and read it to you in a real voice.

## Run it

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

## Then make it yours

When the first brief has played, paste:

```
Now interview me and rebuild this brief for me personally — this folder
has instructions for that.
```

Answer the questions. Your next brief will sound like it was made for you —
because it was.

## Notes

- **Use the desktop app.** The web versions of Claude Code and Codex can
  write the brief but can't play audio on your machine.
- No accounts, no git, no installs required up front — the agent handles
  everything, including the text-to-speech tooling.
- If the voice comes out robotic, that's the fallback narrator: the neural
  voice service wasn't reachable, so your agent adapted. The brief is the
  same.
- What's in here: `inbox/` (what arrived overnight), `data/` (the company's
  numbers, memos, and transcripts), and `AGENTS.md` (the instructions your
  agent follows — worth reading after you've heard the brief).
