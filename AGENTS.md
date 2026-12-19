# AGENTS.md — My Docs

This folder is a Readlane documentation site: `.mdx` pages plus `docs.json` (config and navigation).
This file is for AI coding agents and is never published.

## Work like this
- Read `docs.json` and the pages near the one you change before writing. Match their voice and structure.
- Every page starts with frontmatter: `title` (required) and `description`.
- Add new pages to `navigation` in `docs.json`, or readers can only reach them by link.
- Use only Readlane components with their documented props. No `import`/`export`, no `<script>`.
- Link pages with root-relative paths (`/guides/auth`). Never invent endpoints, parameters, limits or prices.
- Preview with `npx @readlanehq/cli dev`, check with `npx @readlanehq/cli validate` and `npx @readlanehq/cli broken-links`.
- Don't publish, roll back or delete without the team's go-ahead.

## Skills
Focused guides, available through the Readlane connector (`list_skills`, `read_skill`) or as a download
from Settings → Account → Agents:

- `writing-pages`: Load before writing or rewriting any page: structure, voice, frontmatter, links.
- `components`: Load when a page needs callouts, steps, tabs, cards, code groups, API fields or landing blocks.
- `docs-json`: Load before changing docs.json: navigation, tabs and groups, theme, colours, logo, redirects, icons.
- `api-reference`: Load for API pages: OpenAPI files, endpoint pages, parameters and response fields.
- `migrate-from-mintlify`: Load when importing or converting a Mintlify site, or when Mintlify-specific syntax appears.
- `publish-and-preview`: Load when asked about publishing, previews, pull requests, rollbacks or checking a site.
- `agent-features`: Load for questions about llms.txt, Markdown routes, the docs MCP server or agent analytics.
