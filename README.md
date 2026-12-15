# verify-before-you-claim

An Agent Skill: Check AI output and real-world state before calling anything done, true or live.

Repeating invented facts and calling work done on a success message.

## Install: per AI, not one global process

The skill content is the same everywhere. Installation is not: each AI has its own skills folder, upload flow or invocation style. Follow the route for your AI in [PORTABILITY.md](PORTABILITY.md): Muse, OpenAI Dots, Grok Bot and Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot / VS Code, Gemini CLI, messaging-platform bots, other Agent Skills agents, and a paste-in fallback for any AI without skills support.

For agents supported by the `npx skills` CLI, install this dedicated repo with your agent's flag, for example:

```bash
npx skills add aruntito/verify-before-you-claim -a claude-code
npx skills add aruntito/verify-before-you-claim -a codex
npx skills add aruntito/verify-before-you-claim -a cursor
```

Plain Markdown with YAML frontmatter, no dependencies.

## Complete kit

This skill is part of [aruntito/skills](https://github.com/aruntito/skills), the complete kit and source of truth: foundation skills that help beginners avoid common AI mistakes and work like advanced operators, plus operator skills for releases, web accounts and inbox batches. This dedicated repo mirrors the same `SKILL.md` and references.

## License

MIT. See [LICENSE](LICENSE).

By [Arun Dharavath](https://github.com/aruntito), Founder & CEO of TITORA.
