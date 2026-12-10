---
name: figma-ui-build
description: Design and build clean UI on Figma Desktop using gethopp/figma-mcp-bridge (auto-layout, components, variants, styles, run_script, and screenshot verification). Use when creating or editing UI frames, components, or layouts in Figma via figma-mcp-bridge.
---

# Figma Bridge UI (`gethopp/figma-mcp-bridge`)

Use this skill whenever designing, building, or editing UI in **Figma Desktop** through `gethopp/figma-mcp-bridge`.

## 0. Preflight & Connection

1. Confirm **Figma Desktop** is open and the `figma-mcp-bridge` plugin is running in the target file.
2. Call `list_files` first to get connected `fileKey`s (pass `fileKey` on calls when multiple files are open).
   - **ACP fallback (when `call_mcp_tool` is not exposed, e.g. `agy` ACP threads):** send JSON requests to `POST http://127.0.0.1:1994/rpc` with payload `{"tool":"<tool_name>","args":{...}}`.
   - **`Disconnected` / `Unknown file` triage:** if `GET http://127.0.0.1:1994/ping` is healthy but the plugin still shows `Disconnected`, trigger a `selectionchange` on the Figma canvas (click/select a node or toggle selection) for plugin builds prior to the `request-ui-state` patch.
3. If creating new frames, shapes, SVGs, or variables not covered by dedicated tools, confirm `run_script` is enabled (`FIGMA_BRIDGE_ENABLE_RUN_SCRIPT=1`). If disabled, inform the user instead of failing silently.

## 1. Inspect Before Building

Before creating anything new:
- Call `get_metadata` and `get_document` (or `get_selection` / `get_design_context`) to inspect existing pages, frames, and naming.
- Call `get_styles` and `get_variable_defs` to reuse existing paint/text/effect styles and design tokens.

## 2. Build Section by Section + Verify

- **Never** generate an entire multi-section page in one blind script call.
- Build **one section or component at a time** (e.g. Header → Hero → Cards → Footer).
- After each section, call `get_screenshot` (or `save_screenshots`) and inspect spacing, alignment, contrast, shadow edges (no clipping), and text clipping before moving to the next section.
- **Separate screen-state artboards:** never embed `Loading`, `Empty`, or `Error` state strips inside the main screen (`Screen 1`); place screen-level states on separate variant artboards (`Screen 1b`, `Screen 1c`, `Screen 1d`).

## 3. Auto Layout, Sizing & Spacing Rules

- Apply `set_auto_layout` to **every `FRAME` container with children**.
  - Never call `set_auto_layout` on a `SECTION` node (Figma API does not support auto-layout on sections; use `fit_to_content` for `SECTION` only).
- **Shadow clipping (`clipsContent`):** `create_frame` defaults to `clipsContent: true`, which cuts off `DROP_SHADOW`. Set `clipsContent = false` on all wrapper, grid, and section frames containing shadowed children (keep `true` only on root viewport frames and media/thumbnail frames).
- Use `set_node_constraints` (`MIN`, `MAX`, `CENTER`, `STRETCH`, `SCALE`) only on children of non-auto-layout frames or absolute-positioned auto-layout children.
- Follow a consistent spacing scale (`0, 4, 8, 12, 16, 24, 32, 40, 48, 64`).
- **Nested radius rule:** when a child container sits inside a padded parent (`padding < 32`), compute:
  `inner_radius = outer_radius - padding` (apply when result `> 2`, e.g., `16px` card with `8px` padding → `8px` inner radius).

## 4. Typography, Styles & Color

- Prefer linking existing local styles via `apply_paint_style` (`fill` / `stroke`).
- For direct styling, use `set_solid_fill`, `set_gradient_fill`, and `set_effects`.
- For text updates on existing nodes, use `set_text_content` and `set_text_properties` (automatically loads current font).
- Inside `run_script`, always check `await figma.listAvailableFontsAsync()` and call `await figma.loadFontAsync(...)` before setting `characters` or `fontName`.
- **Product & catalog imagery:** use item-matched, natural-color photos for product cards/catalogs (avoid random or grayscale placeholders such as random Picsum unless monochrome is explicitly requested).

## 5. Components & Variants

1. Build and style the base `FRAME` first.
2. Convert it with `create_component_from_node` (note: this returns a **new `nodeId`**; the old ID is replaced).
3. For variants, name each component `Property=Value` (e.g., `State=Default`, `State=Hover`), then group them with `combine_as_variants` (`ROW` or `COLUMN`, default `gap: 100`).
4. **Consistent state showcases:** when displaying component states (`Normal`, `Hover`, `Disabled`), use the **same** sample item/content across every state with an explicit `State: <Name>` label above each variant (never swap different products or badges like `NEW` / `LIMITED` / `SOLD OUT` between states).

## 6. Safe Execution, `run_script` & Deletions

- When calling the HTTP RPC fallback (`Invoke-RestMethod` / `curl`), always enforce a timeout (`-TimeoutSec 15` / `--max-time 15`). **Never** send `run_command` to the background and end the turn in ACP threads.
- `run_script` body runs as an async function with `figma` in scope; always `return` a **JSON-serializable** object (e.g., `{ id: node.id, name: node.name }`).
- Prefer dedicated tools (`set_node_properties`, `set_auto_layout`, `set_solid_fill`, `set_text_properties`) over `run_script` whenever available.
- Use `delete_nodes` (`confirm: true`) for deletions; avoid `.remove()` inside `run_script` unless explicitly needed (`allowRemove: true`).
