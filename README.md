# verify-first

An Agent Skill: Check AI output and real-world state before calling anything done, true or live. Use after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof.

Part of the 99-skill locked one-stop kit at aruntito/skills, built around the mistakes everyone makes with AI.

## Install: per AI, not one global process

The skill content is the same everywhere. Installation is not: each AI has its own skills folder, upload flow or invocation style. Follow the route for your AI in [PORTABILITY.md](PORTABILITY.md): Muse, OpenAI Dots, Grok Bot and Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot / VS Code, Gemini CLI, messaging-platform bots, other Agent Skills agents, and a paste-in fallback for any AI without skills support.

For agents supported by the `npx skills` CLI, install this dedicated repo with your agent's flag, for example:

```bash
npx skills add aruntito/verify-first -a claude-code
npx skills add aruntito/verify-first -a codex
npx skills add aruntito/verify-first -a cursor
```

Plain Markdown with YAML frontmatter, no dependencies.

## Complete kit

This skill is part of [aruntito/skills](https://github.com/aruntito/skills), the complete kit and source of truth: foundation skills that help beginners avoid common AI mistakes and work like advanced operators, plus operator skills for releases, web accounts and inbox batches. This dedicated repo mirrors the same `SKILL.md` and references.

## License

MIT. See [LICENSE](LICENSE).

Check AI output and real-world state before calling anything done, true or live. Use after any AI-generated answer, code, research or completed task, when facts, numbers, sources or status will be relied on, and whenever a success message is being treated as proof. Covers: Name the claim.** Write down exactly what would have to be true; Find primary evidence.** The live page, the actual record, the run; Check currency.** Evidence expires. Confirm the version, commit,; Check the negative space.** Look for what would prove the claim. For founders, builders, creators and teams using Muse, ChatGPT, Codex, Cursor, Grok Bot or any AI agent who want the result done right first time, without the common mistakes, rework, lost trust or wasted money.
