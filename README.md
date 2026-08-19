# PSTAK

PSTAK is an editor-agnostic port of the [pstack](https://github.com/cursor/plugins/tree/60c641e4fad674784b30abcf9f8915dea39df38d/pstack) skill collection from `cursor/plugins`, pinned at commit `60c641e4fad674784b30abcf9f8915dea39df38d`.
The upstream skills are written for the Cursor ecosystem (Cursor rules, `cursor-team-kit`, Cursor built-in skills, Cursor cloud agents).
This port keeps the content and workflow of every skill intact while removing the Cursor coupling, so the skills work with any coding agent that supports the common `SKILL.md` convention (Claude Code, Cursor, or anything else that discovers skill directories).

The upstream README is preserved as [`README.upstream.md`](README.upstream.md) and the original MIT license as [`LICENSE`](LICENSE).

## What's here

- `skills/` - all 44 pstack skills: the `poteto-mode` hub with its playbooks and scripts, the workflow skills (`how`, `why`, `architect`, `arena`, `swarm`, `interrogate`, `reflect`, `recall`, `figure-it-out`, `teach`, `bro`, `blast-radius`, `automate-me`, `show-me-your-work`), the prose skills (`unslop`, `technical-writing`, `no-comments`), the verification skills (`create-verification-skill`, `maintain-verification-skill`, `tdd`), `typescript-best-practices`, `setup-pstack`, and the 21 `principle-*` leaf skills.
- `agents/` - the two subagent definitions (`poteto-agent`, `comment-sicko`) that `poteto-mode` routes to.
- `PORTING.md` - the exact mapping table used to de-Cursor-ify the content.

Not ported: the upstream `automations/benny` bundle (a Cursor-automation setup that carries three additional skills: `reproduce-and-fix-issues`, `setup-benny`, `triage-issue-reports`), the `docs/guide` walkthrough, and the `.cursor-plugin` packaging metadata.

## Installing

Copy (or symlink) the skill directories into wherever your agent discovers skills:

- Claude Code: `.claude/skills/` in a project, or `~/.claude/skills/` user-level.
- Cursor: `.cursor/skills/` in a project, or `~/.cursor/skills/` user-level.
- Other agents: whatever directory your harness scans for `SKILL.md` files.

Each skill is a self-contained directory whose `SKILL.md` carries `name` and `description` frontmatter.
Copy the `agents/` definitions into your harness's custom-agent directory if it supports named subagent types (for Claude Code, `.claude/agents/`); otherwise the skills fall back to putting the same expectations in each subagent's brief.

## What was changed from upstream

See [`PORTING.md`](PORTING.md) for the full mapping.
The short version:

- `~/.cursor/rules/pstack-models.mdc` became `~/.config/pstack/models.md`, a plain Markdown config any agent can read directly; `setup-pstack` writes it.
- Concrete Cursor model slugs became role language ("your strongest reasoning model", "a fast capable model", "3-4 strong models, one per distinct model family").
- The Cursor `Task` tool and cloud agents became "your agent's subagent mechanism" and "a remote or background agent when your harness supports one".
- Session-transcript paths are described generically, with Cursor and Claude Code layouts as examples, and a fallback to skip transcript steps when no store exists.
- Cursor's built-in `create-skill` skill was replaced by a self-contained authoring playbook at `skills/poteto-mode/playbooks/authoring-a-skill.md`.
- `control-ui` / `control-cli` from `cursor-team-kit` became "a browser-driving harness (e.g. Playwright)" and "a terminal-driving harness (e.g. tmux or expect)".
- `/deslop` became "strip AI slop from the diff" via the bundled `no-comments` and `unslop` skills.
- `Bugbot` became "your automated PR review bot"; `references/bugbot-triage.md` is now `references/review-bot-triage.md`.
- `worktree-audit.sh` takes a `PSTACK_TRANSCRIPTS_DIR` override and makes a best-effort probe of the Cursor and Claude Code transcript layouts; the chat-recency column degrades gracefully when neither matches.
- The TypeScript under `skills/poteto-mode/scripts/watch-pr/` is untouched: its `endCursor` fields are GitHub GraphQL pagination, and its bot-comment detection reads GitHub data that is the same regardless of which editor you run.

## License

MIT, same as upstream.
See [`LICENSE`](LICENSE).
