<img src="assets/icon.svg" width="64" height="64" alt="">

# DSTACK

A portable skill for agents that design, build and review software. [Read the ten rules](.agents/skills/dstack/SKILL.md).

## Install

This checkout already exposes DSTACK to [Codex](https://developers.openai.com/codex/skills/), [Antigravity](https://antigravity.google/docs/skills) and [Claude Code](https://code.claude.com/docs/en/skills). To use it in another project, run these commands from this checkout with your destination set to the project root.

```sh
project="/absolute/path/to/your/project"
mkdir -p "$project/.agents/skills" "$project/.claude/skills"
cp -R .agents/skills/dstack "$project/.agents/skills/"
cp -R .agents/skills/dstack "$project/.claude/skills/"
```

The first copy serves Codex and Antigravity. The second serves Claude Code. Skip the copy you don't need. Copying also works without symlink support. Rerun to update, bearing in mind that this replaces local edits to the copied files. Start a fresh agent session in the destination project.

Other agents can load the standalone `SKILL.md` as instructions. No runtime dependencies are required.

## Use

| Agent | Example request |
| --- | --- |
| Codex | `$dstack Polish checkout and verify it on iPhone Safari.` |
| Claude Code | `/dstack Review checkout without editing files.` |
| Antigravity | `Use dstack to simplify checkout and test recovery after a failed payment.` |

## Example

For a read-only checkout review, the first question is whether a shopper can see the total, reach Pay with the keyboard open and recover from a decline without starting over. Set a measurable response target before testing. If all you have is desktop emulation, report what happened there and leave iPhone Safari unverified.

## Architecture

The [skill](.agents/skills/dstack/SKILL.md) owns the instructions. The [Codex metadata](.agents/skills/dstack/agents/openai.yaml) supplies its display name and example prompt. The [Claude entry](.claude/skills/dstack/SKILL.md) links to the same source in this checkout.

```mermaid
graph LR
  Codex --> Skill[SKILL.md]
  Codex --> Metadata[openai.yaml]
  Antigravity --> Skill
  Claude[Claude Code] --> Link[Relative symlink] --> Skill
```

## Process

```mermaid
flowchart LR
  Request --> Targets --> Mode{Scope}
  Mode -->|Build| Implement[Build and document] --> Exercise
  Mode -->|Review| Exercise[Exercise available views]
  Exercise --> Evidence{Targets verified?}
  Evidence -->|Yes| Report
  Evidence -->|Gap| Scope{Can fix in scope?}
  Scope -->|Yes| Implement
  Scope -->|No| Limit[Describe gap] --> Report
```

[Change log](CHANGELOG.md) · Created in [T3 Code](https://t3.codes).
