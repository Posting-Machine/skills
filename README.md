# skills

Customer-facing skills for Posting Machine. Each one runs in the founder's own assistant and talks to Posting Machine through the MCP connector.

## Registry

| Skill | What it does | Start it by saying | Writes? | MCP scopes |
|---|---|---|---|---|
| [weekly-interview](weekly-interview/SKILL.md) | Interviews the founder about their week and saves the approved transcript and post ideas. Can set up a weekly schedule ([scheduling.md](weekly-interview/scheduling.md)). | "Run my weekly interview" | Yes, after the founder confirms | `interviews:read`, `interviews:write`, `posts:read`, `sources:read`, `ideas:write` |
| [post-performance-report](post-performance-report/SKILL.md) | Short in-chat report on LinkedIn performance for a period, one post, or by topic. | "How did my posts do this month?" | No | `posts:read` |

## Install

1. **Connect Posting Machine.** Add a custom connector with URL `https://mcp.postingmachine.ai/mcp`, sign in with Google and approve the scopes the skill needs. Existing connections don't gain new scopes, so reconnect after adding a skill that needs more.
2. **Add the skill folder.**
   - Claude apps: zip the folder (for example `zip -r weekly-interview.zip weekly-interview`) and upload it in your skills settings.
   - Claude Code: copy the folder to `~/.claude/skills/`.
   - Codex: copy or symlink the folder into `~/.codex/skills/`.

## Adding a skill

- One folder per skill at the repo root, with a `SKILL.md` whose frontmatter has `name` (matching the folder) and `description`.
- Use bare MCP tool names (`list_posts`, not a client-prefixed name) so the skill works in any assistant.
- Add a row to the registry above.
