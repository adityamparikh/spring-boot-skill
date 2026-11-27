# Spring Boot Development Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for building Spring Boot applications with version-appropriate best practices.

## What It Does

- Detects Spring Boot and Java versions from your build file
- Applies version-specific patterns (Boot 3.5.x vs 4.0.x)
- Enables virtual threads by default on Java 21+
- Configures JSpecify/NullAway null safety
- Sets up observability (OpenAPI, Micrometer, distributed tracing)
- Writes JavaDocs and JUnit tests for every change
- Runs the build and checks SonarQube for violations
- Verifies APIs against live documentation for the detected version

## Supported Versions

| Spring Boot | Spring Framework | Java | Jackson | JUnit |
|-------------|-----------------|------|---------|-------|
| 3.5.x | 6.x | 17, 21 | 2.x | 5 (Jupiter) |
| 4.0.x | 7.x | 17, 21, 25 | 3.x | 6 |

## Usage

Install as a Claude Code skill, then from any Spring Boot project:

```
Add a REST endpoint for user registration
```

```
Set up observability with OpenTelemetry
```

```
Enable NullAway with JSpecify annotations
```

## Install

This skill uses the open [Agent Skills](https://agentskills.io/specification) format (a folder with `SKILL.md`), which all major coding agents read. They just look in different folders.

### One command, any agent (recommended)

[`npx skills`](https://github.com/vercel-labs/skills) (Node 22.20+) detects the agents you have installed and links one copy into each agent's folder:

```bash
npx skills add adityamparikh/spring-boot-skill -g
```

Drop `-g` to install into the current project only. Use `-a claude-code -a codex …` to choose agents, and `npx skills update` to pull new versions.

### Manual install with git

Codex, GitHub Copilot (CLI and cloud agent), Cursor, Gemini CLI, Junie, OpenCode, Goose, Amp, Cline, Roo Code and Devin Desktop read the shared `~/.agents/skills/` folder:

```bash
git clone https://github.com/adityamparikh/spring-boot-skill ~/.agents/skills/spring-boot
```

Claude Code and Kiro don't read `~/.agents/skills/`, so link the same copy into their folders:

```bash
mkdir -p ~/.claude/skills && ln -s ~/.agents/skills/spring-boot ~/.claude/skills/spring-boot
```

```bash
mkdir -p ~/.kiro/skills && ln -s ~/.agents/skills/spring-boot ~/.kiro/skills/spring-boot
```

For a single project, clone into the project's `.agents/skills/spring-boot` folder (or `.claude/skills/spring-boot` for Claude Code). Update with `git -C ~/.agents/skills/spring-boot pull`. Keep the folder named `spring-boot`: VS Code Copilot, Cursor, Kiro, Cline and Roo Code require it to match the skill's `name`.

### Claude Code plugin

```text
/plugin marketplace add adityamparikh/spring-boot-skill
/plugin install spring-boot@spring-boot
```

Installed as a plugin, the skill is namespaced as `/spring-boot:spring-boot`.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
