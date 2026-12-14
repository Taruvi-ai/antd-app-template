# Taruvi Refine Template (Ant Design)

A [Refine](https://refine.dev) v5 + [Ant Design](https://ant.design) starter wired to the [Taruvi](https://taruvi.ai) backend (data, auth, storage, app, user providers).

## Getting started

```bash
npm install          # also fetches the frontend agent skill (postinstall)
# One-time, for your AI agent: install the TaruviBase plugin (MCP + backend skill)
npx plugins add Taruvi-ai/taruvibase-plugin   # Claude Code: see "For AI agents" below
# Then ask your agent: "setup taruvibase"  → writes .env (site URL + app slug)
npm run dev
```

The app needs `TARUVI_SITE_URL` and `TARUVI_APP_SLUG` (see `.env.example`); it throws at startup if either is missing. "setup taruvibase" fills both. `TARUVI_API_KEY` is only needed for `npm run deploy` (get it from TaruviBase Console → your app's **Settings → Connect**); it is never bundled into the browser app.

## Scripts

| Script | What it does |
|---|---|
| `npm run dev` | Start the dev server (browser errors are logged to `logs/frontend.ndjson`) |
| `npm run build` | Type-check and build for production |
| `npm run deploy` | Build, zip `dist/`, and upload to the Taruvi frontend workers API |

## Project layout

```
src/
  App.tsx                 Refine setup, routes, resources
  providers/              Taruvi providers (data, auth, storage, app, user, access control)
  components/             CustomSider, ErrorBoundary, UnsavedChangesDialog, ListPageShell, ConsoleLogDrawer
  contexts/               color-mode (antd ConfigProvider theme), app-settings
  theme/themeOptions.ts   Design tokens — brand the app here
  pages/examples/         Copy-from CRUD examples (list/create/edit, Zod forms, access control)
  pages/{home,login,...}  App pages
  utils/                  storage/function helpers, client error logger
```

## For AI agents

Install the [TaruviBase plugin](https://github.com/Taruvi-ai/taruvibase-plugin) for your agent — it provides the Taruvi MCP server, the `taruvi-app-developer` (backend) skill and `setup taruvibase`. Claude Code: `/plugin marketplace add Taruvi-ai/taruvibase-plugin`, then `/plugin install taruvibase@taruvibase`. If you added the Taruvi MCP by hand before, remove it so tools aren't loaded twice. The frontend skill (`taruvi-refine-providers`) is fetched by `npm install`; if that was offline, run `npx skills add Taruvi-ai/taruvi-skills --skill taruvi-refine-providers`.

`AGENTS.md` (all agents) and `CLAUDE.md` (Claude Code subagent flow) define the working rules: functional-app default, plan in `docs/spec.md`, Taruvi skill preflight, Zod forms, antd usage. References: `docs/antd-reference.md`, `docs/zod-reference.md`.

## Learn more

- [Refine docs](https://refine.dev/docs) · [Refine + antd](https://refine.dev/docs/ui-frameworks/antd/tutorial/)
- [Ant Design](https://ant.design/components/overview)

## License

MIT
