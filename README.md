# Site Starter Template

Copy this whole folder to start a new VantageWorks website project. Each copy is a fully
independent project (its own git repo, its own Vercel deployment, its own Claude Code memory).
Everything is bundled — **no terminal and no install step are needed.**

## Start a new site (drag-and-drop, no terminal)

1. In **Finder**, open `~/Documents/VantageWorks`.
2. Click the `_site-template` folder once, then press **⌘+D** to duplicate it
   (you'll get `_site-template copy`).
3. **Rename** the copy to the new project, e.g. `Acme-Landing-Page`.
4. **Open that folder in Claude Code** and start building. Done.

The duplicate already includes the rules (`CLAUDE.md`), the tools, and their dependencies
(`node_modules/`), so it works immediately — no `npm install`.

## Equivalent terminal version (optional)

```sh
cd ~/Documents/VantageWorks
cp -R "_site-template" "Acme-Landing-Page"
# then open the new folder in Claude Code
```

## What's in here

| File / folder        | Purpose |
|----------------------|---------|
| `CLAUDE.md`          | The project rulebook Claude Code follows. **Fill in the Vercel URL / repo placeholders once set up.** |
| `Web Design.md`      | Standalone copy of the frontend design rules (reference notes). |
| `serve.mjs` / `serve`        | Local static server → `http://localhost:3000`. |
| `screenshot.mjs` / `screenshot` | Puppeteer screenshot tool (full page, 1440px @2x). |
| `index.html`         | Placeholder starting page — replace with the real design. |
| `brand_assets/`      | Drop the client's logo / colors / style guide here. |
| `node_modules/`      | Bundled dependencies (the screenshot tool). Already installed — leave it. |
| `package.json`       | Declares `puppeteer-core`. |

## Deploy pipeline (per project)

local edits → (on explicit go-ahead) push to GitHub `main` → Vercel auto-deploys → live.

Set up once per new site: `git init`, create the GitHub repo, connect it to Vercel,
then record the live URL in `CLAUDE.md`.
