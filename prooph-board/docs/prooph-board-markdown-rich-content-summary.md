# Markdown & Rich Content in prooph board — Summary

**Source:** [prooph board Docs – Markdown & Rich Content](https://flow.prooph-board.com/docs/markdown-content)

---

## Overview

**prooph board** supports rich content inside both **element descriptions** (directly on the canvas) and **element details** (in the right sidebar)—spanning basic Markdown, Mermaid diagrams, interactive HTML wireframes, deep-link navigation, and reusable documentation templates.

---

## 1. Basic Markdown Formatting & Formatting Toolbar

- **Supported Syntax:** Bold (`**text**`), italic (`*text*`), strikethrough (`~~text~~`), bullet/numbered lists, inline/fenced code blocks, links (`[text](url)`), images (`![alt](url)`), blockquotes (`>`), and tables (`|`).
- **Quick-Access Toolbar:** Appears at the bottom when editing descriptions with shortcuts for **Bold**, **Italic**, **Link** (pre-selects URL), **Code Block**, and **Image**.
- **Drag-and-Drop / Paste Images:** Pasting or dropping an image uploads it directly to workspace storage and inserts the Markdown syntax automatically.

---

## 2. Mermaid Diagrams & Deep Links

- **Interactive SVG Rendering:** Wrap Mermaid code in a fenced `mermaid` block to render flowcharts, sequence diagrams, class/state/ER diagrams, Gantt charts, and more.
- **Controls:** Click to open in a fullscreen pan/zoom viewer, hover to copy source, or press **`Ctrl + E`** (`Cmd + E`) inside a block to open the split-pane **Edit + Preview** dialog.
- **Clickable Mermaid Nodes:** Use the `click` directive inside a `subgraph` block with an element deep link URL (`.../link/{workspaceId}/{chapterId}/element/{elementId}`) to jump directly to elements on the canvas (or `Ctrl/Cmd + Click` to open in the Side-by-Side sidebar).

---

## 3. HTML Previews, Fullscreen JS & Connect Mode

- **Inline HTML Previews:** Wrap HTML in a fenced `html` block to render a sandboxed, read-only iframe preview on the canvas (JavaScript is disabled inline; use inline `style` attributes). Click to open fullscreen, double-click to edit, or resize slices/sidebars to auto-scale.
- **Fullscreen JavaScript & Wireframe Deep Links:** Opening an HTML preview in fullscreen enables JavaScript execution inside the sandboxed iframe for interactive prototypes. Clicking `<a href="...">` element deep links automatically closes the viewer and navigates to the target element.
- **Connect Mode (Visual HTML-to-Model Binding):**
  - Toggle **Connect Mode ON** in the fullscreen HTML toolbar to click any HTML node and link it to an event model element (one element per HTML node; default link/form actions are suppressed).
  - Connected elements display type-colored highlights and badges; when **Connect Mode is OFF**, hovering reveals the badge with a **`↗`** navigation button (`Ctrl + Click` opens in the sidebar).
  - Bindings are saved directly in the HTML code block as `data-pb-element-id` and `data-pb-element-type` attributes when closing the viewer.

---

## 4. Images, Fullscreen Viewers & Documentation Templates

- **Images:** Upload via drag-and-drop, paste, or toolbar button (up to 5 MB) and click any image to inspect in fullscreen.
- **Fullscreen Viewers:** Shared controls for images, Mermaid diagrams, and HTML previews—press `Escape` or click outside the modal to close.
- **Documentation Templates:** Use `%% ... %%` placeholders and `%%optional%% ... %%endoptional%%` conditional blocks, and seed task comments automatically when applying templates.
