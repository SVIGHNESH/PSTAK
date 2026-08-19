# Porting conventions: Cursor-bound → editor-agnostic

This repo is a generic port of the `pstack` skills from `cursor/plugins` (commit `60c641e4fad674784b30abcf9f8915dea39df38d`).
Every Cursor-specific mechanism is replaced by the neutral phrasing below.
Apply these mappings exactly and consistently; leave everything else verbatim.

## Mappings

1. **Skills directories.**
   - `.cursor/skills/` → "the project's skills directory (wherever your agent discovers skills, e.g. `.claude/skills/` or `.cursor/skills/`)".
   - `~/.cursor/skills/` → "your agent's user-level skills directory".
   - `~/.cursor/plugins/` (plugin-installed skill paths) → "plugin- or package-installed skill paths, if your agent has them".

2. **Model configuration.**
   - `~/.cursor/rules/pstack-models.mdc` → `~/.config/pstack/models.md` (a plain Markdown file skills read directly with the Read tool; same line format as before).
   - References like "the `swarm workers` list from `~/.cursor/rules/pstack-models.mdc` when present" → "the `swarm workers` list from `~/.config/pstack/models.md` when present".

3. **Model slugs.** Replace Cursor slugs (`claude-fable-5-thinking-max`, `gpt-5.6-sol-max`, `grok-4.6-fast-xhigh`, `claude-opus-5-thinking-xhigh`, etc.) with role language:
   - A single strong default → "your strongest available reasoning model".
   - A cheap/fast default → "a fast, inexpensive model".
   - A list of diverse runners/judges → "one per distinct strong model family available to you (aim for 3-4)".
   - "different model family" phrasing stays as is.
   - The aliases `inherit-parent` and `auto` stay as is.

4. **Subagents.**
   - "`Task` tool" / "`Task` subagent" → "your agent's subagent mechanism".
   - "Cursor cloud agent" / `environment: "cloud"` → "a remote or background agent when your harness supports one, otherwise a local subagent".
   - "Cursor dashboard" (for checking cloud agents) → "your harness's agent dashboard or status listing, if it has one".

5. **Session transcripts.** Canonical paragraph, reuse verbatim wherever transcript access is described:
   > Use your harness's session-transcript store for the active workspace, if it exposes one (for example `~/.cursor/projects/<slug>/agent-transcripts/` or `~/.claude/projects/<slug>/`, where `<slug>` is the workspace path with the leading slash dropped and each "/" turned into "-"). If no transcript path is available, say so and skip the transcript-based steps rather than guessing. Never glob across other projects' directories; that crosses workspace boundaries and reads private chats from unrelated projects.

6. **Skill authoring.**
   - "Cursor's built-in `create-skill` skill" → "the skill-authoring playbook (`poteto-mode/playbooks/authoring-a-skill.md`)", which is self-contained in this port.

7. **Runtime-control skills.**
   - `control-ui` (from `cursor-team-kit`) → "a browser-driving harness (e.g. Playwright, or your agent's built-in browser tool)".
   - `control-cli` (from `cursor-team-kit`) → "a terminal-driving harness (e.g. tmux or expect)".
   - Generic references to a project's own verification skill (`verify-<app>`) stay, with paths per mapping 1.

8. **Slop stripping.**
   - "the `deslop` skill from the `cursor-team-kit` plugin (`/deslop`)" → "strip AI slop from the diff (apply the **no-comments** skill to the diff and the **unslop** skill to any prose in it)".

9. **Loops.**
   - "Cursor's `/loop` command" → "your harness's recurring-wakeup or loop facility if it has one; otherwise a watcher subagent or manual iteration".

10. **PR review bots.**
    - "Bugbot" → "your automated PR review bot" (keep "e.g. Cursor's Bugbot" only in the triage reference's intro line).
    - `references/bugbot-triage.md` is renamed to `references/review-bot-triage.md`; update all links.

11. **Built-in babysit caveats.** Sentences distinguishing the pstack babysit playbook from "Cursor's built-in babysit skill" → delete the distinction; the playbook simply owns those requests.

12. **User questions.** `AskQuestion` tool → "ask the user (via your harness's question tool if it has one)".

13. **Editor state and paths.**
    - "restart Cursor" → "restart your editor or agent session".
    - `.cursor/worktrees/<repo>/x` → "your agent's managed worktree directory (for example `.cursor/worktrees/<repo>/x`)".
    - `~/Library/Application Support/Cursor` cleanup items → "your editor's application-support/state directory".

14. **Traps: do NOT change these.**
    - "cursor location" meaning the text caret (in `why/SKILL.md`) → rephrase only to "caret position", never to agent language.
    - `endCursor` / GraphQL pagination in `poteto-mode/scripts/watch-pr/` is GitHub API pagination, not the editor. Leave all TypeScript in `scripts/` untouched.

15. **Stacking tools.** "gt registration" and other Graphite-specific verbs → "registration with your stacking tool, if you use one". "Use whatever stacking tool your team uses" phrasing stays.

16. **Prose style.** Do not introduce new em dashes. Existing em dashes are normalized repo-wide in a final pass; you don't need to fix them.
