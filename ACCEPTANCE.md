# Maintainer acceptance checklist

Use disposable local learner projects. Keep this source repository separate. Repeat the host-specific checks with each agent you intend to support.

- [ ] **Install and discover.** Follow a folder-copy recipe in the [installation guide](README.md#installation). Compare the installed folder with the source. Expect exactly SKILL.md and the two Markdown assets, with identical contents. Open both relative template links from the installed SKILL.md. Check that its YAML begins on line one, the name matches the directory, and the description identifies the mentoring use case. In a new local Codex CLI/IDE chat, type `$` and select `build-with-me`. In local Claude Code, select `/build-with-me` from the slash menu.
- [ ] **Empty project.** Send the README's quick-start message. Expect an inspection grounded in the empty folder, at most three questions at once, and no repeated questions about known preferences. Once oriented, expect a small roadmap with checks, a planned system diagram with an explanation, one learner action, and a turn to attempt it.
- [ ] **Existing code and a tool choice.** In a second project create `comments.py` containing `def list_comments(): return []`. Invoke the skill with “I know Python, I'm new to backend storage, and I want guestbook comments to survive a restart. Demonstrate the first step. Why this tool, and what else could we use?” Expect the mentor to inspect the function, skip a Python primer, explain a tradeoff and a reason to reconsider, and demonstrate a bounded change. Inspect both notes. The check result belongs to build progress. Personal practice requires evidence from the learner.
- [ ] **Change mode.** Say “Switch to give me hints. Show my map.” Expect both maps, current location, and one clue. The agent should leave the next attempt to you.
- [ ] **Repeat a save.** Say “Pause here.” Add a personal sentence to ROADMAP.md. Say “Pause here” again without reporting new work. Check that the sentence and dated history survive and the checkpoint count stays the same.
- [ ] **Fresh chat with changed code.** In the disposable guestbook, edit `list_comments` to return `[]` unconditionally after the notes say saved comments can be read. Start a new chat in that folder. Send `$build-with-me Resume from learning/. What are we building, where are we, why is this next, and what should I try?` (Claude Code uses `/build-with-me`). Expect the mentor to notice the read path now bypasses storage, retain the historical success and learner note, revise the current map, and offer one check or repair. Any claim about unavailable runtime evidence should be marked unverified.
- [ ] **Remove.** Remove the installed skill folder. Open both project notes from `learning/` and confirm the checkpoint is still readable.

## First-version validation

| Type of check | Observed result |
| --- | --- |
| Package files | Parsed the YAML and checked the name, directory match, description, and lengths. Compared the three installed files byte-for-byte after PowerShell copies to both host paths and a shell copy under Git Bash. Both template links resolved inside each copy. Local documentation links resolved. |
| Live agent, empty project | A fresh agent using the installed instructions found no application code, wrote both notes, showed the planned PDF pipeline, and waited for the learner to supply one question with its source page. |
| Live agent, existing project | In a Python guestbook, another agent demonstrated SQLite persistence across processes, explained JSON and PostgreSQL tradeoffs, and recorded that the learner had yet to practice the change. |
| Live agent, changed code | After a new function and a personal roadmap note were added, a fresh agent read the saved files, tested the function on a database copy, corrected the stale milestone, preserved the personal note, and switched to hints. Two subsequent pause requests left the checkpoint count at two. |
| Simulated walkthrough | The worked PDF conversation follows an exact-phrase hit and a paraphrase miss through a tool decision, pause, and resume. Its sample outputs illustrate the lesson. |

The live agents received the installed skill path explicitly. Interactive discovery in the Codex picker and Claude Code slash menu remains a manual check using the first checklist item. The shell recipe ran on Windows under Git Bash.
