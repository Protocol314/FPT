# FPT: First Principles Thinking for AI

[![Agent Skill](https://img.shields.io/badge/agent-skill-1f3b73?style=flat-square)](skills/fpt/SKILL.md)
[![MIT License](https://img.shields.io/github/license/Protocol314/FPT?style=flat-square&color=5b74a8)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Protocol314/FPT?style=flat-square&logo=github&color=111111)](https://github.com/Protocol314/FPT/stargazers)

[![FPT. First Principles Thinking. AI answers built on checked facts.](fpt-og.png)](https://protocol314.github.io/FPT/)

[한국어](README.KO.md)

FPT is a skill that makes an AI assistant reason from checked facts instead of repeating the usual advice. Use it for personal dilemmas, stuck problems, projects, assignments and decisions that are hard to undo.

The whole skill is one file: [`skills/fpt/SKILL.md`](skills/fpt/SKILL.md). It is written in English, and the AI replies in whatever language you write in.

## Why an AI needs its own version

First principles thinking was described for people. An AI has different limits, so the method was adjusted.

| For people | For an AI, in FPT |
|---|---|
| Focus runs out, so save the method for a few big problems and work through the parts one by one | Independent causes, options and project parts are worked on in parallel |
| Test the one belief your plan depends on most | Shared beliefs are tested first, then every parallel line has to pass its own check |
| Count something as a fact only if you checked it yourself | What the model remembers from training is treated as hearsay until it is checked |
| Asking basic questions feels awkward | The matching weakness is agreeing too easily, so the AI questions a shaky premise and changes its answer only for new facts or better arguments |
| If the reason for a rule is gone, drop the rule | The same, but a reason that cannot be found counts as unknown, not gone |

Running more work in parallel does not make any of it more reliable. That is why FPT defines what counts as a real check in each field: running the code, opening the source, seeing someone actually pay. Anything not checked is reported as not checked.

You still have one person's attention, so the AI brings back one recommendation and one next step, however much it did in parallel.

## How it works

1. **Goal**: state what you want without naming a solution.
2. **Sort**: mark each belief as checked, reported by you, recalled from training, or assumed.
3. **Dig**: ask why, split the problem into parts, and separate real limits from habits.
4. **Rebuild**: design options from the facts, then compare them with the usual way.
5. **Test**: check the belief everything rests on, now if possible, otherwise with a small real-world trial.

Small everyday questions skip all of this and get a normal answer.

## Install

### Any AI chat

Copy the contents of [`SKILL.md`](skills/fpt/SKILL.md), paste it into the chat, and write your question below it in your own language.

### Claude Code, Codex and other coding agents

```bash
npx skills add Protocol314/FPT -g
```

Leave out `-g` to install it for the current project only.

### Manual install

macOS and Linux:

```bash
git clone https://github.com/Protocol314/FPT.git
mkdir -p ~/.claude/skills
cp -r FPT/skills/fpt ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Protocol314/FPT.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force FPT\skills\fpt "$HOME\.claude\skills\"
```

These paths are for Claude Code. For Codex, use `~/.agents/skills` instead.

### Claude app

Zip the `skills/fpt` folder, then open Customize > Skills and upload it. Code execution has to be turned on.

## Use

In Claude Code, type `/fpt` and your question. In Codex, type `$fpt`. The skill can also start by itself when a request fits.

```text
/fpt Everyone says I need a master's degree to move up. Should I quit and go?
/fpt Our stock counts keep being wrong. My partner wants an ERP by February.
/fpt This page is slow. I think it's the database, so add a cache.
/fpt Here is my assignment brief. Help me choose an approach.
```

## Limits

- Without web access or tools, the AI cannot check outside facts. It should tell you what is unchecked.
- For health, legal and safety questions, FPT asks for current official guidance and a qualified professional. It does not replace either.
- The skill guides the model but cannot guarantee a correct answer. Check anything important yourself.

## Credit

The method is based on the illustrated guide *How to Use First Principles Thinking to Solve Any Problem*. The skill is written in new words and adapted for AI. The guide's pages are not included in this repository.
