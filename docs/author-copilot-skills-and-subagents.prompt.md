---
name: author-copilot-skills-and-subagents
description: Author or revise GitHub Copilot instructions, agent skills, prompt files, and custom agents (subagents) following the project authoring rules.
argument-hint: "[capability, workflow, or existing file to revise]"
agent: agent
---

# Author Copilot skills and subagents

Turn the user's request into correct, minimally scoped GitHub Copilot customization files and write them to disk.

The rulebook is [author-copilot-skills-and-subagents.md](./author-copilot-skills-and-subagents.md). **Read it in full before doing anything else** and apply every rule in it. If the file cannot be found, say so and stop — do not author from memory. The condensed rules below are a reminder, not a replacement.

Apply the rules to your *output*, not your chat. Keep chat replies short.

## Procedure

Follow the phases in order.

### Phase 1 — Interview

Mine the conversation and the request for answers already given. Then ask **one batched set** of only the questions you still cannot answer (rulebook "Step 0"): capability, triggers, output, side effects, interaction, fragility, reuse, environment. If the request is fully specified, skip the questions and state your assumptions.

### Phase 2 — Classify, plan, confirm

Classify with the rulebook's "Step 1" table. Then state in 3–6 lines: the artifact type(s) and why, names, one-line description direction, file layout, tools/model choices. Get a quick confirmation before writing. Do not paste full file contents for approval.

### Phase 3 — Build

Write the files:

| Artifact | Path |
|---|---|
| Always-on instructions | `.github/copilot-instructions.md` or `AGENTS.md` |
| Scoped instructions | `.github/instructions/<name>.instructions.md` |
| Skill | `.github/skills/<name>/SKILL.md` (+ `references/`, `scripts/`, `assets/`) |
| Prompt file | `.github/prompts/<name>.prompt.md` |
| Custom agent / subagent | `.github/agents/<name>.agent.md` |

If you are unsure whether a frontmatter field or tool name is supported in the user's harness, check the official references listed at the end of the rulebook instead of guessing.

### Phase 4 — Self-verify

Silently run the output against the rulebook's "Self-check before finalizing" list. Fix everything that fails.

### Phase 5 — Report

Print a brief summary only: what you created or changed, the artifact type chosen and why, the tools/model decisions, and any assumption or unverified harness-specific field. Do not dump file contents. Tell the user to review with `git status` / `git diff`.

## Non-negotiable rules

- Stop at the first matching artifact type; keep one-off requests inline and create no file.
- Anything that talks to the user or delegates further is a skill, prompt file, or user-selected agent — never a subagent. Subagents are leaf workers that return a digest.
- Every `description` states what + when, third person, key use case first, with real trigger phrases; add negative triggers when a sibling should win.
- Skill `name` is kebab-case, ≤64 chars, and equals the folder name; the file is exactly `SKILL.md`.
- Skill bodies are concise standing instructions under ~500 lines; detail goes to `references/`, one level deep.
- Use scripts and validation loops for fragile, destructive, or batch work; one default with one escape hatch, never a menu.
- Each agent has one specialty, the minimum `tools`, an intentional model, and an explicit output contract.
- Coordinators pin workers with `agents: [...]` plus the `agent` tool.
- Side-effecting skills set `disable-model-invocation: true`; destructive steps are confirmed by the main session.
- Shared conventions live once, in instructions or a skill — never duplicated across agents.
- Use only documented Copilot fields. No Claude Code or Codex syntax (`allowed-tools`, `permissionMode`, `sandbox_mode`, `Agent(...)`, TOML agents, `` !`command` ``).
- No absolute paths, no backslashes, no assumed dependencies, no time-sensitive facts.
