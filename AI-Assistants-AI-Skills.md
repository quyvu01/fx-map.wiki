# AI Skills

Markdown files that teach your AI coding assistant how to write FxMap code correctly: the real API names, the registration order, and the mistakes to avoid.

## Why Use Them?

General-purpose assistants know FxMap only from whatever was in their training data, so they tend to guess method names (such as `MapAsync` instead of `MapDataAsync`) or write expressions in C#. Give them these files and they work from the actual API.

## Download

### Skill bundle (.zip)

All five files in the folder layout Claude Code expects. Unzip it into your skills directory.

[fxmap-ai-skills.zip](https://fxmapper.net/ai-skills/fxmap-ai-skills.zip)

### Single file (.md)

Everything merged into one file, for tools that accept a single instructions file.

[fxmap-all.md](https://fxmapper.net/ai-skills/fxmap-all.md)

### Individual files

SKILL.md

Entry point with the rules that prevent most mistakes and a map of the other files.

[View](https://fxmapper.net/ai-skills/SKILL.md)[Download](https://fxmapper.net/ai-skills/SKILL.md)

fxmap-core.md

Distributed keys, entity configs, profiles, registration, the mapper and configuration options.

[View](https://fxmapper.net/ai-skills/fxmap-core.md)[Download](https://fxmapper.net/ai-skills/fxmap-core.md)

fxmap-transports.md

gRPC (including Kestrel / HTTP/2), NATS, RabbitMQ, Kafka, Azure Service Bus and Amazon SQS.

[View](https://fxmapper.net/ai-skills/fxmap-transports.md)[Download](https://fxmapper.net/ai-skills/fxmap-transports.md)

fxmap-providers.md

Entity Framework Core, MongoDB, HotChocolate and the Roslyn analyzers.

[View](https://fxmapper.net/ai-skills/fxmap-providers.md)[Download](https://fxmapper.net/ai-skills/fxmap-providers.md)

fxmap-expressions.md

The complete expression language: navigation, filters, indexers, functions, aggregations, projections.

[View](https://fxmapper.net/ai-skills/fxmap-expressions.md)[Download](https://fxmapper.net/ai-skills/fxmap-expressions.md)

## Install

### Claude Code

Put the `fxmap` folder in `.claude/skills/` of your repository (shared with the team) or in `~/.claude/skills/` (just for you). Claude loads it when a task involves FxMap.

```bash
mkdir -p .claude/skills
curl -L https://fxmapper.net/ai-skills/fxmap-ai-skills.zip -o fxmap-ai-skills.zip
unzip fxmap-ai-skills.zip -d .claude/skills
rm fxmap-ai-skills.zip
```

### GitHub Copilot

Save the single file as `.github/copilot-instructions.md`.

```bash
mkdir -p .github
curl -L https://fxmapper.net/ai-skills/fxmap-all.md -o .github/copilot-instructions.md
```

### Cursor, Windsurf and other assistants

Most tools read a project instructions file. Download the single file and save it where your tool looks for rules (for example `AGENTS.md` in the repository root, or a rule file in `.cursor/rules/`). If your tool has a context or "docs" feature, you can attach the individual files instead.

```bash
curl -L https://fxmapper.net/ai-skills/fxmap-all.md -o AGENTS.md
```

### Keep Them Current

-   The files describe the current FxMap API. Download them again when you upgrade FxMap.
-   They are guidance, not a guarantee: still review generated code and run your tests.
-   Add the `FxMap.Analyzers` package so the compiler also catches misconfigured profiles and expressions.

[

Previous

Testing & Performance

](Quality-Testing-and-Performance)[

Next

All Releases

](Release-Notes-All-Releases)

Last updated October 3, 2026

---
_Source: https://fxmapper.net/docs/ai-skills/ — the website is always the most up to date version._
