# Quotient Skills

Skills that teach an agent like Claude, ChatGPT, or Grok Bot to run one marketing job from start to finish with [Quotient](https://www.getquotient.ai) and the rest of your tools. Each one is a `SKILL.md` file in the [Agent Skills](https://agentskills.io) format.

Browse them with descriptions and examples at [getquotient.ai/skills](https://www.getquotient.ai/skills).

Most skills use the Quotient MCP server (`https://www.getquotient.ai/mcp`), so connect it first: see [the setup guide](https://www.getquotient.ai/docs/mcp/from-other-apps/setup-instructions).

## Install

**Claude Code plugin.** Installs every skill and connects the Quotient MCP server:

```bash
claude plugin marketplace add quotientai/skills
claude plugin install quotient@quotient
```

Then run a skill as `/quotient:<skill-name>`.

**Cursor/Grok Bot plugin.** Install from the [Cursor Marketplace](https://cursor.com/marketplace) once approved. In the meantime, add the MCP server manually from [the setup guide](https://www.getquotient.ai/docs/mcp/from-other-apps/setup-instructions#grok-bot) and install skills individually with the CLI below.

**Skills CLI.** Works with Claude Code, Codex, Cursor, Grok Build and any agent that reads skills from your project:

```bash
npx skills add quotientai/skills --skill <skill-name>
```

**From our domain.** Agents can also find every skill in the discovery index at [`/.well-known/agent-skills/index.json`](https://www.getquotient.ai/.well-known/agent-skills/index.json).

## Skills

### Getting Started

- [`onboarding`](skills/onboarding/SKILL.md): Onboarding. [Read more](https://www.getquotient.ai/skills/onboarding)

### Lead Nurture

- [`welcome-series`](skills/welcome-series/SKILL.md): Build a Welcome Series. [Read more](https://www.getquotient.ai/skills/welcome-series)
- [`lead-scoring`](skills/lead-scoring/SKILL.md): Build a Lead Scoring Model. [Read more](https://www.getquotient.ai/skills/lead-scoring)

### Analytics & Measurement

- [`instrument-my-site`](skills/instrument-my-site/SKILL.md): Instrument My Site. [Read more](https://www.getquotient.ai/skills/instrument-my-site)

## Contributing

This repository is a read-only mirror. The skills are written in Quotient's main codebase and published here automatically, so pull requests here can't be merged. To suggest a change or a new skill, open an issue.

## License

[MIT](LICENSE)
