<p align="center">
  <img src="assets/logo.svg" alt="Diagram Design Plugin Icon" width="96" height="96" />
</p>

# Antigravity Diagram Design

**Editorial diagram design for Google Antigravity — 54 diagram types as self-contained HTML + inline SVG in your brand, with brand onboarding & saved profiles, draw.io / Mermaid / Excalidraw / PlantUML import, automated geometry & accessibility verification, and SVG / PNG / PDF export. Works both as a local Antigravity plugin and in Cloud Remote Agents (Antigravity Mobile & Web). Free, MIT.**

> **Thank you, Cathryn Lavery!**
> This plugin was directly inspired by, and ported for Google Antigravity from, **Cathryn Lavery's** [diagram-design](https://github.com/cathrynlavery/diagram-design) ([diagramdesign.dev](https://diagramdesign.dev), upstream `v2.6.294`). Thank you to Cathryn Lavery for the original 54-type editorial diagram system, typography-driven design philosophy, brand onboarding & profile workflows, import extractors, geometry verifier, and zero-dependency MCP server.

`skills/diagram-design` `skills/diagram-doctor` `skills/diagram-export` `skills/diagram-import-drawio` `skills/diagram-import-excalidraw` `skills/diagram-import-mermaid` `skills/diagram-import-plantuml` `skills/diagram-profile`

---

## What This Antigravity Port Adds

| Area | Upstream (`cathrynlavery/diagram-design`) | Antigravity Diagram Design (`cognyv/antigravity-diagram-design`) |
| --- | --- | --- |
| **Plugin manifest & icon** | `.claude-plugin/`, `.codex-plugin/`, `.factory-plugin/`, `.qoder-plugin/` | Native root `plugin.json` using strict Antigravity schema, 3 `suggestedPrompts`, and official `assets/logo.svg` |
| **Slash commands** | Top-level `commands/*.md` (Claude Code format) | 7 native Antigravity slash-command skills (`skills/diagram-*/SKILL.md` with `disable-model-invocation: true`) |
| **Bundled MCP server** | Manual stdio registration of `scripts/mcp_server.py` | Pre-wired `mcp_config.json` using `${PLUGIN_ROOT}` exposing `check`, `render`, and `export` |
| **Cloud Remote Agents & Mobile** | Local install only | `.agents/skills.json` exposes all 8 skills automatically from `skills/` (zero duplication) + `.agents/environment.json` auto-installs Playwright + Chromium for cloud PNG/PDF export |

---

## Installation & Usage

### Option A: Cloud Remote Agents (Antigravity Mobile & Web — PC can be off)

Attach this repository directly as a GitHub resource in a **Remote** project:

1. In **Antigravity Mobile** (select **Remote** in the composer → **From GitHub repo…**) or on [antigravity.google.com](https://antigravity.google.com) (**Projects → New Project → GitHub**), attach **`cognyv/antigravity-diagram-design`** (`main` branch).
2. `.agents/skills.json` automatically loads all 8 skills from `skills/`, and `.agents/environment.json` automatically installs Playwright + Chromium for PNG/PDF export.
3. Start a new conversation and type `/diagram-design` (or describe the diagram in natural language and ask for an HTML artifact to preview it directly on your phone).

*(Tip: You can also attach `cognyv/antigravity-diagram-design` alongside your own app repo in the same Remote project if both belong to the same GitHub owner, or copy `skills/diagram-design/` into your repo's `.agents/skills/diagram-design/`.)*

### Option B: Local Global Plugin (Desktop App, CLI & Remote Control)

**macOS / Linux:**
```bash
git clone https://github.com/cognyv/antigravity-diagram-design.git ~/.gemini/config/plugins/diagram-design
python3 -m pip install playwright
python3 -m playwright install chromium
```

**Windows PowerShell:**
```powershell
git clone https://github.com/cognyv/antigravity-diagram-design.git "$env:USERPROFILE\.gemini\config\plugins\diagram-design"
```

> **Windows note:** If `python3` is not on your Windows `PATH`, create a dedicated `.venv` inside the plugin folder with `playwright` installed and update `"command"` in `mcp_config.json` to `${PLUGIN_ROOT}/.venv/Scripts/python.exe` (or its absolute path).

### Option C: Workspace Plugin (Per-Project)

```bash
git clone https://github.com/cognyv/antigravity-diagram-design.git .agents/plugins/diagram-design
```

---

## Included Skills & Slash Commands

- **`/diagram-design`** *(auto-invocable)* — Main skill covering all 54 editorial diagram types, brand onboarding, templates, and verification.
- **`/diagram-export`** — Export a diagram HTML file to `.svg`, `.png`, `.pdf`, or `.registry.json`.
- **`/diagram-import-mermaid`** — Redraw `.mmd` or Markdown fenced Mermaid diagrams.
- **`/diagram-import-drawio`** — Redraw `.drawio`, `.xml`, `.drawio.png`, or `.drawio.svg` diagrams.
- **`/diagram-import-excalidraw`** — Redraw `.excalidraw` scenes.
- **`/diagram-import-plantuml`** — Redraw `.puml` / `.plantuml` / Markdown fenced PlantUML diagrams.
- **`/diagram-profile`** — Save, load, list, inspect, update, reset, or delete reusable brand profiles.
- **`/diagram-doctor`** — Run read-only environment diagnostics.

## Bundled MCP Tools (`diagram-design`)

When installed as a local plugin, `mcp_config.json` runs `skills/diagram-design/scripts/mcp_server.py` and exposes:
- **`check`** — Runs `self_check.py` + `verify_geometry.py` and reports exact pixel fixes.
- **`render`** — Rasterizes the diagram HTML to a PNG preview via Playwright.
- **`export`** — Exports `.svg`, `.png`, or `.pdf` beside the HTML source.

---

## License & Attribution

MIT License — Copyright (c) 2025 Cathryn Lavery. See [LICENSE](LICENSE), [PRIVACY.md](PRIVACY.md), and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

Upstream source: [https://github.com/cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
