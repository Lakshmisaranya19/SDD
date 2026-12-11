# Plugins (Beta) in prooph board — Summary

**Source:** [prooph board Docs – Plugins (Beta)](https://flow.prooph-board.com/docs/plugins#plugins-troubleshooting)

---

## Overview

**Plugins** *(beta, `pb.apiVersion 1`)* let you embed live, interactive HTML and JavaScript components inside almost any Markdown field in **prooph board**—such as QA checklists, calculators, or custom model helpers.

- **Live Inline Execution:** Unlike static `html` code blocks (which require opening fullscreen for JS), `plugin` blocks run live directly where they sit—allowing users to click, type, and toggle items immediately.
- **Persistent State:** User inputs are stored inside the Markdown block itself, surviving reloads and appearing in the changelog.
- **Theme-Aware & Model-Connected:** Plugins can inherit active board themes and read or modify chapters, slices, and elements across the workspace.
- **Where They Work:** Element descriptions, element/slice/lane details, comments, milestone descriptions, custom sidebars, **Presentation Mode**, and **Exploration Mode** (everywhere except the documentation pages).
- **AI-Assisted Creation:** Can be generated quickly using the `prooph-plugin` skill with an AI coding agent and pasted into a snippet or code block.

---

## 1. Quick Start & Live Editor

1. Open the details of a slice or an element description in edit mode.
2. Add a fenced code block starting with ```` ```plugin ```` (with no extra text on the opening fence line).
3. Include top-level HTML comment directives (such as `<!-- @permissions storage -->` and `<!-- @theme -->`) and wrap initialization inside `await window.pb.ready`.
4. Exit edit mode to interact with the live component.

> **Editor Tip:** While the cursor is inside a `plugin` block, press **`Ctrl + E`** to open the HTML editor with a live read-only preview (testing in preview does not overwrite saved data) and the snippet manager.

---

## 2. Reusing Plugins with Snippets

Save reusable plugin code once as an **HTML Snippet** (`Ctrl + E` → **Manage Snippets**), which generates a slug (e.g., `qa-list`), and import it across blocks:

```html
<!-- @import qa-list -->
```

- **Code vs. Data Separation:** Multiple blocks importing the same snippet share one codebase while each block stores its own independent state. Updating the snippet updates every block importing it.
- **Directive Resolution:** Directives like `@permissions` and `@theme` can live inside the snippet (`@import` is resolved first). Snippets cannot import other snippets.
- **Workspace Scope:** Snippets belong to a single workspace. Because **custom sidebars** follow you across workspaces, put plugin code directly inside custom sidebar blocks rather than using `@import`.

---

## 3. Permissions, Storage & Security

### Permissions (`<!-- @permissions ... -->`)

| Permission | Capabilities Granted |
| :--- | :--- |
| `storage` | Read and write the plugin's own JSON state via `pb.storage`. |
| `model.read` | Read chapters, slices, and elements; search the model; jump to elements on the canvas; and subscribe to model change events. |
| `model.write` | Add, edit, and move elements; update slice statuses; and add comments (logged in the changelog and revertible; rate-limited to **10 writes/sec**). |

*(Theme, sizing, and fullscreen controls require no permissions.)*

### Storage (`pb.storage.get()` / `pb.storage.set(obj)`)
- **Embedded JSON State:** Stored inside the `plugin` code block as `<script type="application/json" data-pb-state>{ ... }</script>`, making it exportable, versioned in the changelog, and editable by humans or agents.
- **Saving & Limits:** Writes are debounced by **0.5 seconds** (also flushed when leaving the page or opening fullscreen) with a **64 KB limit per block** (store IDs/references rather than large blobs).

### Security & Trust
- **Strict Capability Gate:** Any undeclared API access is denied with an explicit permission error.
- **Network Access:** Plugins can make external server requests and load external scripts—a plugin with `model.read` can transmit read model data externally.
- **Trust Warning:** Only run plugins you wrote or trust, and inspect `@permissions` before using imported workspaces (there is no confirmation prompt when a plugin modifies the model).

---

## 4. Theme, Sizing & Fullscreen

- **Theme Opt-In (`<!-- @theme -->`):** Injects live-updating theme variables (`--pb-background`, `--pb-foreground`, `--pb-primary`, `--pb-muted`, `--pb-border`, `--pb-destructive`, `--pb-radius`, plus element colors `--pb-command`, `--pb-event`, `--pb-information`, `--pb-automation`, `--pb-hotspot`, `--pb-ui`), JS helpers (`pb.theme.get()`, `pb.theme.onChange(cb)`), and ready-made CSS classes (`pb-card`, `pb-btn`, `pb-btn-primary`, `pb-input`, `pb-table`, `pb-badge`, `pb-muted`, `pb-error`).
- **Dynamic Sizing:**
  - Automatically spans available width and adjusts height between **40 px and 1200 px**.
  - Set fixed or auto height via `pb.ui.setHeight(300)` or `pb.ui.setHeight('auto')`.
  - In **custom sidebars**, use `<!-- @height fill -->` (or `pb.ui.setHeight('fill')`) to fill all remaining vertical space.

---

## 5. Troubleshooting Guide

| Symptom | Resolution |
| :--- | :--- |
| Block renders as plain code | Ensure the opening fence is strictly ```` ```plugin ```` with no extra text on that line. |
| Nothing happens on click | Check the browser console for errors and verify your script awaits `window.pb.ready`. |
| `Method ... needs permission ...` | Add the missing permission (`storage`, `model.read`, or `model.write`) to `<!-- @permissions ... -->`. |
| Changes are not saved | Check if the board is in read-only mode, `pb.storage.set()` was called, and `storage` permission is declared. |
| `PluginStorageLimitError` | Reduce stored state below **64 KB** (store element/slice IDs instead of full text). |
| `"The embedded plugin state is not valid JSON"` | Fix syntax errors in `<script type="application/json" data-pb-state>`. |
| Plugin looks unstyled | Add `<!-- @theme -->` and apply `pb-*` helper classes or `--pb-*` CSS variables. |
| Imported plugin does not appear | Verify the snippet slug in `<!-- @import name -->` exists in the current workspace. |
