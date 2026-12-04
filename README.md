# Build With Me

**Learn a technical skill by building a real project with your coding agent as a mentor.**

Build With Me is a skill for [Codex](https://developers.openai.com/codex/skills/) and [Claude Code](https://code.claude.com/docs/en/skills). You tell it what you want to build and what you want to learn. It looks at your project, asks a few short questions, makes a small roadmap and a system diagram, and then works through one step at a time with you. It saves your progress in two Markdown files inside your project, so a new chat tomorrow can pick up where you stopped.

A realistic example:

> You want to learn AI engineering. You know basic Python, but retrieval is new to you. You ask Build With Me to help you build a tool that answers questions about one PDF. It plans three small milestones (extract the pages, find evidence, answer with a page number), draws how the pieces connect, and asks you to try the first search yourself. When you pause, it writes down what you did, what the AI did, and what to try next.

**Who it is for:** learners who want to understand what they build, not just get finished code. You can start in an empty folder or in an existing codebase.

The [skill folder](skills/build-with-me/) is the single source. It uses your existing coding agent and local files. It adds no service, database, API key, or separate app.

## Contents

- [Quick start (five minutes)](#quick-start-five-minutes)
- [Installation](#installation)
- [Your first session](#your-first-session)
- [Features](#features)
- [Everyday prompts](#everyday-prompts)
- [Where your progress is saved](#where-your-progress-is-saved)
- [Update or uninstall](#update-or-uninstall)
- [Troubleshooting](#troubleshooting)
- [More](#more)

## Quick start (five minutes)

1. **Get the skill.** Download this repository: `git clone https://github.com/zach6o/build-with-me.git`, or on GitHub click **Code → Download ZIP** and extract it.
2. **Copy it into a project.** Copy the whole **skills/build-with-me** folder into the project you want to learn with: into **.agents/skills/** for Codex or **.claude/skills/** for Claude Code. An empty folder is fine. Step-by-step commands are in [Installation](#installation).
3. **Open that project in your coding agent.** Start Codex or Claude Code **in the learner project folder**, not in this repository.
4. **Invoke the skill.** In the agent chat, type `$build-with-me` (Codex) or `/build-with-me` (Claude Code), followed by what you want to build:

   ```text
   $build-with-me I want to learn AI engineering by building a tool that answers questions about one PDF. I know basic Python and I'm new to retrieval. Build it with me. I have 20 minutes today.
   ```

5. **Answer its first question.** The mentor briefly says what it found in your project and asks up to three short questions, such as how you'd like to work. Reply in your own words. Then you get a roadmap, a diagram, and one thing to try.

## Installation

Copy the **whole `build-with-me` folder**, not just `SKILL.md`. The skill reads its templates from the `assets` folder next to it.

| Coding agent | Copy the folder to (inside your learner project) | `SKILL.md` must end up at | How to invoke |
| --- | --- | --- | --- |
| Codex (CLI or IDE extension) | `.agents/skills/` | `.agents/skills/build-with-me/SKILL.md` | Type `$build-with-me` in your message, or type `$` (or run `/skills`) and pick it. |
| Claude Code | `.claude/skills/` | `.claude/skills/build-with-me/SKILL.md` | Start your message with `/build-with-me`. |

Both agents look for these folders in the directory where you start them and in parent folders up to the repository root. Both normally notice a new skill without a restart. If it doesn't show up, restart Codex, or run `/reload-skills` in Claude Code. Official guides: [Codex skills](https://developers.openai.com/codex/skills/) · [Claude Code skills](https://code.claude.com/docs/en/skills).

After copying, the learner project should look like this (Codex shown; Claude Code uses `.claude` instead of `.agents`):

```text
pdf-learner/
└── .agents/
    └── skills/
        └── build-with-me/
            ├── SKILL.md
            └── assets/
                ├── PROGRESS.md
                └── ROADMAP.md
```

### Windows: File Explorer (no commands)

1. On the [repository page](https://github.com/zach6o/build-with-me), click **Code → Download ZIP**. Right-click the downloaded file and choose **Extract All**.
2. Open the extracted folder, then open **skills**. You should see one folder named **build-with-me**. Click it once and press **Ctrl+C**.
3. Open your learner project folder (for example `D:\PROJECTS\pdf-learner`). Create a folder named **.agents** (Codex) or **.claude** (Claude Code) if it isn't there. Open it, then create or open a folder named **skills**.
   - Folders starting with a dot may be hidden. Turn them on with **View → Show → Hidden items**.
4. Press **Ctrl+V** inside **skills**.
5. **Success check:** open the pasted **build-with-me** folder. You should see **SKILL.md** and an **assets** folder. Inside **assets** are **PROGRESS.md** and **ROADMAP.md**. If you see another **build-with-me** folder instead, see [Extra nested folder](#an-extra-nested-folder).

### Windows: PowerShell

Run these in PowerShell. The first part runs in the folder where you keep projects. It downloads this repository next to your learner project. Change the paths to match yours.

```powershell
# Run in the folder where you keep projects
cd D:\PROJECTS
git clone https://github.com/zach6o/build-with-me.git

# Your learner project (created if it doesn't exist) and your agent's skills folder
$project = 'D:\PROJECTS\pdf-learner'
$skills = Join-Path $project '.agents\skills'   # Claude Code: '.claude\skills'

New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -LiteralPath '.\build-with-me\skills\build-with-me' -Destination $skills -Recurse
Get-ChildItem -Recurse -Name (Join-Path $skills 'build-with-me')
```

**Success looks like:**

```text
assets
SKILL.md
assets\PROGRESS.md
assets\ROADMAP.md
```

### macOS or Linux: Terminal

Run these in a terminal. The first part runs in the folder where you keep projects. Change the paths to match yours.

```sh
# Run in the folder where you keep projects
cd ~/projects
git clone https://github.com/zach6o/build-with-me.git

# Your learner project (created if it doesn't exist) and your agent's skills folder
project="$HOME/projects/pdf-learner"
skills="$project/.agents/skills"   # Claude Code: "$project/.claude/skills"

mkdir -p "$skills"
cp -R build-with-me/skills/build-with-me "$skills/"
find "$skills/build-with-me" -type f
```

**Success looks like** (with your own path):

```text
/home/you/projects/pdf-learner/.agents/skills/build-with-me/SKILL.md
/home/you/projects/pdf-learner/.agents/skills/build-with-me/assets/PROGRESS.md
/home/you/projects/pdf-learner/.agents/skills/build-with-me/assets/ROADMAP.md
```

The order of the lines may differ.

## Your first session

This example uses an empty learner project for a PDF question-answering tool.

**In the terminal**, start your agent in the learner project:

```sh
cd D:\PROJECTS\pdf-learner     # macOS/Linux: cd ~/projects/pdf-learner
codex                          # or: claude
```

You can also open the folder in VS Code and use the Codex or Claude Code panel there.

**In the agent chat**, type your request:

```text
$build-with-me I want to learn AI engineering by building a tool that answers questions about one PDF. I know basic Python and I'm new to retrieval.
```

(In Claude Code, start with `/build-with-me` instead of `$build-with-me`.)

The mentor looks at the folder first and then asks what's still missing. A first reply may look like this. The exact wording changes from session to session.

> **Mentor:** This folder is empty, so we'll start from your idea. Your Python is basic and retrieval is new, so I'll explain search ideas as we go. Two quick questions:
>
> 1. Do you have a PDF you'd like to use? A short one with a few pages is easiest to check by hand.
> 2. How would you like to work: **give me hints**, **build it with me** (default), or **demonstrate and explain**?

A sample learner reply, also **in the agent chat**:

```text
I have a 2-page workshop handout. Build it with me.
```

If the choices appear as plain text instead of buttons, just type a short answer such as `build it with me` or `2`. You don't need exact wording.

Next, the mentor creates `learning/ROADMAP.md` and `learning/PROGRESS.md`. It shows a short milestone table and a diagram of the planned pieces (PDF → extracted text → search → answer with a page number), then gives you one action to try and waits for your result. The [worked example](examples/pdf-qa-session.md) continues this session through a tool choice, a pause, and a resume the next day.

## Features

| Feature | What it does |
| --- | --- |
| Project-aware onboarding | Reads your project instructions, README, structure, and relevant entry points or tests before asking anything. Says what seems to work and how it knows. |
| Experience by topic | Records your experience per topic (for example, "comfortable with Python, new to retrieval") in your own words, and skips what you already know. |
| Three teaching modes | **Give me hints**, **build it with me** (default), or **demonstrate and explain**. You can switch at any time, even in the middle of a step. |
| Milestone roadmap | A few small deliverables, each with a purpose and an observable check, plus why the current one comes first. |
| System diagram | A Mermaid flowchart from input to output, with each part labeled working, planned, or unverified. |
| Tools and alternatives | Explains why a tool fits today, names a real alternative and its tradeoff, and says what you'd see that should make you reconsider. |
| Project progress vs. your practice | Keeps what was built (and who built it) separate from what you personally tried, explained, or debugged. "No practice observed yet" is allowed. |
| Checkpoints | Saves a dated checkpoint when a milestone, decision, blocker, or next action changes, or when you ask to pause. Repeat saves with nothing new add no entry. |
| Fresh-chat resume | A new chat reads both files, rechecks the relevant code, flags anything that changed since the last save, and gives you one action to take now. |

## Everyday prompts

These are examples, not commands. Say them however you like, in the same chat or after invoking the skill.

| You want to | Try saying |
| --- | --- |
| See the plan and diagram | `Show my roadmap.` |
| Get a nudge without the answer | `Give me a hint.` |
| Understand a choice | `Why this tool? What else could we use?` |
| Stop for today | `Save and pause.` |
| Continue in a new chat | `$build-with-me Resume from my project files.` (Claude Code: `/build-with-me Resume from my project files.`) |
| Change how you work | `Switch to demonstrate and explain.` |

## Where your progress is saved

Everything is saved in your learner project, under `learning/`. Nothing is saved inside the installed skill folder.

| File | What it contains |
| --- | --- |
| `learning/ROADMAP.md` | Project goal, learning goal, starting experience by topic, working preferences, the milestone table with the current milestone, why it comes now, and the Mermaid system map with a plain-language explanation. |
| `learning/PROGRESS.md` | Dated checkpoints. Each one records build evidence (who changed what and the observed result), your own practice, the decision and reason, open questions, and the next action. |

When you start a new chat and ask to resume, the mentor reads both files, checks the code or tests that matter for the current milestone, and tells you which saved claims still hold and which no longer match. It keeps your older history, updates the current roadmap, and gives you one next step. They are ordinary Markdown files, so you can read and edit them yourself. Commit them if you want to keep your progress with the project.

## Update or uninstall

Your notes in `learning/` are separate from the skill folder, so updating or removing the skill does not touch them.

**Update (PowerShell)**: run in the folder that contains your `build-with-me` download.

```powershell
git -C .\build-with-me pull
$skills = 'D:\PROJECTS\pdf-learner\.agents\skills'   # Claude Code: ...\.claude\skills
Remove-Item -LiteralPath (Join-Path $skills 'build-with-me') -Recurse -Force
Copy-Item -LiteralPath '.\build-with-me\skills\build-with-me' -Destination $skills -Recurse
```

**Update (macOS/Linux)**: run in the folder that contains your `build-with-me` download.

```sh
git -C build-with-me pull
skills="$HOME/projects/pdf-learner/.agents/skills"   # Claude Code: .../.claude/skills
rm -rf "$skills/build-with-me"
cp -R build-with-me/skills/build-with-me "$skills/"
```

If you used Download ZIP, download a fresh ZIP and replace the installed **build-with-me** folder with the new one in File Explorer.

**Uninstall:** delete only the installed folder `.agents/skills/build-with-me` (or `.claude/skills/build-with-me`). Keep the `learning/` folder if you want your notes.

## Troubleshooting

### The skill doesn't appear

- Check the exact path: `SKILL.md` must be at `.agents/skills/build-with-me/SKILL.md` (Codex) or `.claude/skills/build-with-me/SKILL.md` (Claude Code), inside the learner project.
- Check that the agent was started in the learner project (or a subfolder of it).
- Restart Codex, or run `/reload-skills` in Claude Code.
- In PowerShell, run `Test-Path .\.agents\skills\build-with-me\SKILL.md` from the learner project. It should print `True`.

### An extra nested folder

ZIP downloads and copy-pasting can add an extra level, such as `.agents/skills/build-with-me/build-with-me/SKILL.md` or `.agents/skills/build-with-me-main/...`. Move the inner **build-with-me** folder (the one that contains `SKILL.md` directly) so it sits directly in **skills**, and delete the leftover outer folder.

### The wrong project is open

If the mentor describes the Build With Me repository itself, or a different project, your agent was started in the wrong folder. Close it, `cd` into your learner project, and start it again. Each learner project needs its own copy of the skill (or a personal install; see the official guides above).

### A fresh chat can't find the saved roadmap

- Make sure the new chat was started in the same learner project. Look for `learning/ROADMAP.md` and `learning/PROGRESS.md` in that folder.
- Ask explicitly: `$build-with-me Resume from learning/ROADMAP.md and learning/PROGRESS.md.`
- If the files are missing, the last session may not have saved. Next time, say `Save and pause.` before closing, then check that the files exist.

## More

- [Worked example: PDF Q&A session](examples/pdf-qa-session.md). A full illustrative conversation with a tool choice, a pause, and a resume the next day.
- [Acceptance checklist](ACCEPTANCE.md). How to test a copy of the skill, and what was checked for this version.
- **Ideas and feedback:** suggest future features in [GitHub Issues](https://github.com/zach6o/build-with-me/issues). Anything discussed there is a planned or proposed feature. It is not part of this release unless it appears in the [releases](https://github.com/zach6o/build-with-me/releases).

## License

[MIT](LICENSE)

---

Maintained by [zach6o](https://github.com/zach6o).
