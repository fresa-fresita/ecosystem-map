# ecosystem-map

A Claude skill that builds an ecosystem map for a company, product or service from public sources. The output is a two-page plain black PDF. Page 1 is the map with the service in the center and actors on concentric rings. Page 2 has the actor table, breakpoints, gaps in the public information, and numbered sources with links.

## Install

### Claude.ai

1. Download `ecosystem-map.zip` from this repo.
2. In Claude.ai, open Settings, then Capabilities, then Skills.
3. Choose Upload skill and select the zip file.
4. Turn the skill on.

### Claude Code

1. Clone this repo, or use the zip in this repo.
2. Put the folder in `~/.claude/skills/ecosystem-map/` for all projects, or in `.claude/skills/ecosystem-map/` inside one project.
3. Restart Claude Code.

## Use

Ask Claude for an ecosystem map for a company. The skill asks for scope, level, state and sources once, researches each group of actors separately, and returns the PDF.
