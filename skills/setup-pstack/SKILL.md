---
name: setup-pstack
description: Configure which models pstack uses per role. Detects your available models and writes a config file that overrides the skill defaults. Use for /setup-pstack, "configure pstack models", or changing pstack's model choices.
---

# Setup pstack

Write `~/.config/pstack/models.md`, a plain Markdown config file that sets pstack's model per role. The skills read it with the Read tool and fall back to their inline defaults when a line is absent, so this is an override layer, not a requirement.

## Steps

### 1. Detect available models

Enumerate the model identifiers you can pass to your agent's subagent mechanism in this session; that is the dependable source. If your harness also exposes a models API or CLI that lists the user's entitled models, prefer it for completeness. If you cannot detect any, ask the user to paste the identifiers they have access to. Never write a real identifier you have not confirmed is available. The aliases `inherit-parent` and `auto` are always valid even though they are not detected identifiers.

### 2. Load current state

The default role-to-model mapping is the config shape shown in step 5 below. If `~/.config/pstack/models.md` already exists, read it and treat its values as the current choices. Otherwise start from those defaults.

### 3. Map and confirm

Show every role with its current model, marking any real identifier not in the detected set as needing a choice. Ask whether to accept as-is or change specific roles, offering the detected models plus `inherit-parent` and `auto` (both mean: this role runs on the parent chat model) as the options. Prefer your harness's question tool over free text when it has one. For panel roles (how critics, arena runners, architect runners, interrogate reviewers) the value is a list, and one subagent runs per entry, alias entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena selects one value from it whose model family differs from the parent's when possible. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 4. Validate

Every real identifier written must be in the detected set; `inherit-parent` and `auto` always pass. If a chosen real identifier is not available, stop and ask again. A config pointing at a model the user cannot use breaks every delegation that reads it.

### 5. Write the config

Write `~/.config/pstack/models.md` with one line per role, using the same labels poteto-mode uses. Overwrite the whole file so re-runs stay idempotent. Fill each role with an identifier confirmed in step 1; the placeholders below describe the role, not a literal value. Shape:

```
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit the subagent model override). Alias entries in a panel list still count toward its fan-out.
feature, refactoring: <fast capable model>
bug-fix: <strong reasoning model>
perf-issue: <strong reasoning model>
hillclimb: <strong reasoning model>
judgment and prose: <your strongest reasoning model>
hardest tasks: <your strongest reasoning model>
how explorer: <fast capable model>
how explainer: <your strongest reasoning model>
how critics: <3-4 strong models, one per distinct model family available to you>
why investigators: <fast capable model>
why synthesizer: <your strongest reasoning model>
reflect tooling: <strong reasoning model>
reflect judgment, divergent, synthesizer: <your strongest reasoning model>
arena runners: <3-4 strong models, one per distinct model family available to you>
arena cross-judge pool: <3-4 strong models, one per distinct model family available to you>
swarm workers: <fast capable model>
architect runners: <3-4 strong models, one per distinct model family available to you>
interrogate reviewers: <3-4 strong models, one per distinct model family available to you>
```

### 6. Confirm

Tell the user the config was written and that it applies to new sessions. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, invoke `/create-verification-skill` (resolves wherever pstack is installed). On no, move on without pushing.
