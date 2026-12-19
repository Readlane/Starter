# Readlane starter

A documentation site to start from: three pages, a `docs.json`, a placeholder logo and the files AI coding agents read. Publish it with [Readlane](https://readlane.dev).

## Use it

1. Choose **Use this template** above to make your own copy of this repository.
2. Sign in to [Readlane](https://app.readlane.dev), create a site and choose your new repository. Every push to the default branch publishes; every pull request gets a preview.
3. Preview locally while you write:

   ```bash
   npx @readlanehq/cli dev
   ```

   Before you push, check your pages and links:

   ```bash
   npx @readlanehq/cli validate
   npx @readlanehq/cli broken-links
   ```

## What's inside

| File | What it does |
| :-- | :-- |
| `docs.json` | Site name, theme, colours, logo and navigation |
| `index.mdx` | The home page |
| `quickstart.mdx` | A first-steps page to replace with your own |
| `components.mdx` | Accordions, tabs and the addresses agents read |
| `logo/mark.svg`, `favicon.svg` | Placeholder branding: replace them with yours |
| `AGENTS.md`, `CLAUDE.md` | Notes for AI coding agents; never published |

Add a page by creating an `.mdx` file and listing it under `navigation` in `docs.json`.

## Learn more

- Documentation: https://docs.readlane.dev
- Already on Mintlify? Readlane reads your `docs.json`: https://readlane.dev/migrate

## License

MIT-0: use, change and publish it however you like, no attribution needed.
