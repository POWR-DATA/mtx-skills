# AI Skills

Skills for designing, building, and evaluating AI agents and language model applications.

These skills cover the delivery lifecycle for AI-powered systems: agent design, prompt engineering, RAG pipeline architecture, LLM evaluation, and agentic workflow design. They are intended to be practical and opinionated — encoding decisions and trade-offs practitioners face when building production AI systems.

## Skills

| Skill | Description | Typical next skill |
|---|---|---|
| [AI Social Content Pipeline](ai-social-content-pipeline/) | Build an automated LLM pipeline that drafts, fact-checks and renders social posts — validation on every edit, defensible risk classification, correct typography, image briefs and spend tracking | GitHub Actions Scheduled Automation (infra) |
| [Remote MCP Server](remote-mcp-server/) | A public remote MCP server for AI connector directories — custom-domain proxy, domain verification, tool annotations, MCP Apps widgets, output sanitisation, spoof-proof rate limits | — |
| [Unattended Claude Code Runner](unattended-claude-code-runner/) | Run Claude Code headless on a schedule in a separate clone to work a GitHub issue queue: rules memory does not carry, attribution hook, tool lists, once-a-day guard | — |

## Adding a new AI skill

Use the [skill template](../../contribute/templates/skill-template/) as your starting point. See [CONTRIBUTING.md](../../contribute/CONTRIBUTING.md) for submission guidance.

Claude Code users can run `/mtx capture` in any project to record discoveries, then `/mtx update <skill-name>` from the skills repo to apply them.
