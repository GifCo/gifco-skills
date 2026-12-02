# Building with Penpot

Use the connected MCP overview and API documentation as the authority for signatures and supported properties. These patterns supplement them; they are not a frozen API catalog.

## Connection and session handling

Keep the selected MCP server consistent across documentation, reads, writes, and exports. Local and remote tool namespaces can represent different connections; do not switch between them as an automatic retry.

Select one server before calling any tools. If only one Penpot server is exposed, use it automatically. If multiple Penpot servers are exposed and the user has not named one (or selected one earlier in the conversation), ask which server to use instead of probing or fetching `high_level_overview` from multiple servers. After reading `high_level_overview` once, combine live-session confirmation with the first read needed for the task rather than spending a separate startup probe turn. A successful read with `penpot.currentFile === null` indicates a connected Dashboard session; use `penpotMgmt` only when available and relevant. Reuse the selected server and session on follow-ups, and recheck only when the user switches targets, a session expires, or a tool reports that it can no longer reach the tab.

When the connected tool schema exposes `sessionId`:

- Use the session supplied by the user or already established for the task. With one connected session, the server can select it automatically. If several sessions are reported and no session has been chosen, show their IDs and file labels and ask the user to select one.
- Pass the chosen ID on every session-aware call, including exports. Do not add it to documentation tools or older schemas that do not accept it.
- Retain server/session/file/page together. A browser session can survive navigation to another file; verify the active file and page rather than trusting the session ID alone. Do not silently fall back to another session after disconnection.

When `penpotMgmt` is exposed, check that it is non-null and read `penpot_api_info` for `PenpotMgmt` and the specific operation before using it. It provides file-management capabilities beyond the open file and also works when the browser tab is connected on the Dashboard (`penpot.currentFile` and `penpot.root` are `null`). Use only the operations needed for the user's requested target; switching files is not permission to reorganize projects or create/delete files. After opening or switching files (`await file.open()` or `await penpotMgmt.openFile(fileId)`), re-read file, page, and shape context before design writes. If `penpotMgmt` is absent or null, work within the open file and ask the user to open/connect the intended file when necessary.

For a timeout, suspended tab, or disconnected plugin:

1. Stop writes. Do not assume a failed response means the preceding mutation was rolled back.
2. If the server explicitly reports suspension/disconnection, ask the user to wake the intended Penpot tab and keep its MCP plugin open, reconnecting if needed. For an ambiguous timeout, make one lightweight read-only context check; if that also fails, report the blocker instead of repeatedly retrying.
3. Once the connection is restored, verify the server/session/file/page, re-resolve object IDs, and inspect what persisted. Resume only the remaining work. Rebuild missing `storage` state from the design; do not blindly replay the previous batch.

For save failures, read-only workspace errors, and rollback warnings (2.20+):

- `execute_code` automatically waits for layout and pending saves before reporting success; do not call `await penpot.waitForSave()` at the end of a script (waiting twice risks hitting the tool timeout).
- If a response starts with a rollback warning naming affected files, pages, or shapes, stop trusting prior state, re-read the named pages/shapes, and redo only the missing work. If the same edits are rejected again, stop and report to the user.
- If saves fail and the workspace enters read-only mode, stop retrying in a loop. Once a save fails permanently (`"Changes could not be saved"`), tell the user to reopen the file. Save failures do not undo `penpotMgmt` calls (teams, projects, files) made in the same script—read that state back before retrying them.

Keep routine work moving without approval pauses between verified batches. Do not change browser settings, transports, credentials, Docker images, or server configuration as an automatic recovery step.

## Version-dependent capabilities

Check the exposed tools and live documentation rather than assuming capabilities from a Docker tag or an MCP server name. The app, MCP server, and loaded browser plugin may be on different builds; an updated image does not prove an already-open tab loaded new plugin code.

- **2.19 release line:** official notes include inactive-tab reconnect fixes (#11510), page-navigation crash fixes (#11001), the `fontFamilies` token-binding fix (#11405), layout-wait integration, MCP SDK v2, and removal of legacy SSE endpoints. Do not introduce a `/sse` fallback. Keep using the configured connection and documented layout waits; these fixes do not eliminate the need to verify writes.
- **Development / 2.20-era features:** `sessionId` routing, `penpotMgmt`, and automatic save-wait / rollback notices are documented in 2.20+ sources. Use them only when exposed by the connected server; do not require them for older servers or infer that 2.20 is installed.
- A Compose default such as `${PENPOT_VERSION:-2.18}` is not proof of the running version because environment overrides and deployed images can differ. Version inspection or upgrades are separate troubleshooting work when requested, not part of normal page editing.

Sources checked 2026-12-02: [2.19.0 release notes](https://github.com/penpot/penpot/releases/tag/2.19.0), [official MCP documentation](https://github.com/penpot/penpot/blob/develop/mcp/README.md#working-with-multiple-files), and [development execution-tool schema](https://github.com/penpot/penpot/blob/develop/mcp/packages/server/src/tools/ExecuteCodeTool.ts). Development links can change; the connected server remains authoritative for supported operations.

## Inspect only what the task needs

- List pages using `penpotUtils.getPages()` and resolve the chosen page by ID with `penpotUtils.getPageById(id)`. Listing first detects duplicate page names that a first-match helper would hide.
- Inspect a page with `penpotUtils.shapeStructure(page.root, 3)`, then drill into relevant boards. Scope `penpotUtils.findShapes(predicate, root)` to that page or board rather than searching globally by name.
- Inspect `penpot.library.local` and `penpot.library.connected` for components, colors, and typographies. Include library ID, asset ID, path, and name in candidate summaries so similarly named assets remain distinguishable.
- Inspect `penpot.library.local.tokens`, its sets/themes, and `penpotUtils.tokenOverview()`. Follow up on the tokens relevant to the work rather than dumping the entire file.
- Use `storage` for the target file/page IDs, selected shape IDs, and progress across calls within the chosen session. Re-resolve IDs and confirm scope before writing. If storage is lost, rediscover context; do not treat missing progress as completed work.

## Apply real token bindings

`high_level_overview` already documents `TokenCatalog`, `TokenSet`, `TokenTheme`, `TokenProperty`, and the `penpotUtils` token helpers; only call `penpot_api_info` for token types or members not covered there. Check active sets, precedence, and aliases before choosing a token. `penpotUtils.findTokensByName(name)` exposes same-name definitions across sets; `findTokenByName(name)` finds the applicable token. When `penpot.library.tokensSource` is present (2.19+) and points to a connected library instead of `penpot.library.local`, that external library's catalog is read-only; inspect tokens and toggle active sets/themes through `penpot.library.local.tokens`.

After resolving the intended shape and semantic token, apply bindings in one call and verify them in the next call (`applyToken` updates asynchronously and `shape.tokens` / resolved fills may still appear empty in the same call even after `waitForLayoutUpdate()`):

```javascript
// Call 1: apply bindings (shape and token are already resolved for this batch).
shape.applyToken(token, ["fill"]);
return { id: shape.id, applied: { fill: token.name } };

// Call 2: verify persisted bindings and resolved values.
const s = penpotUtils.findShapeById(id);
return { id: s.id, bindings: s.tokens, fills: s.fills };
```

Use the explicit `TokenProperty` for the intended effect, such as `fill`, `strokeColor`, `rowGap`, `paddingLeft`, or `fontSize`; check compatibility with the token type. Avoid applying to every property implicitly. For bulk bindings across many shapes, group shapes by `(token, properties)` and call `token.applyToShapes(shapes, properties)` instead of calling `shape.applyToken` one-by-one. When binding or setting a single-side child margin (such as `marginBottom`), also set `shape.layoutChild.marginType = "multiple"` if Penpot leaves it on `"simple"`. On boards and rectangles, binding `strokeWidth` also populates `strokeWidthTop`/`Right`/`Bottom`/`Left` in `shape.tokens`, and resolved stroke widths live on `shape.strokes[0]` rather than directly on the shape.

Verify both the binding in `shape.tokens` and the resulting value after updates settle. Setting `shape.fills` or another bound property directly can remove its binding, so apply necessary structural/default styling before token bindings and check the result again after later edits.

When creating a needed token:

- Check the intended set for its name, type, and value before creating it. A same-name definition with a conflicting type/value needs resolution, not a duplicate or an automatic overwrite.
- Follow the existing naming and alias structure. Reference tokens using the documented alias syntax, such as `{color.brand.primary}`, and verify resolution.
- Preserve active sets/themes unless their modification is part of the task. Activation can affect the entire file.
- Library color/typography styles are reusable assets but are not proof of a design-token binding. Use existing styles where appropriate and distinguish them when reporting token coverage.

## Reuse components and assets

Search by function as well as label: an existing field, card, navigation item, or icon may already solve the requirement under a different name. Inspect candidate structure and variants before choosing.

- Create an instance using `component.instance()`. Use a matching variant or documented instance overrides for content and state changes.
- Inspect `variantProps` to select a variant; use `instance.switchVariant(pos, value)` only after discovering the variant property's position and values.
- Preserve component links. Do not detach merely to bypass an inconvenient edit; detach only when the task requires an independent design.
- Reuse image fills and existing icon assets where suitable. Check the tools actually exposed before planning image import; do not assume a remote server can read local files.
- When a new reusable component is needed, inspect `Library.createComponent` and create it from the intended source shapes. Account for their existing placement/parentage; do not move unrelated content to manufacture a source.
- For new variant groups, prefer the documented `penpotUtils.createVariantContainer` helper when available instead of guessing the low-level creation order.

## Layout, geometry, and text

- `width` and `height` are read-only; use `shape.resize(width, height)`.
- `x` and `y` are absolute page coordinates. `parentX` and `parentY` are computed/read-only; use `penpotUtils.setParentXY(shape, x, y)` for parent-relative placement. Check layout constraints before setting positions.
- Reparent with `appendChild` or `insertChild`, not `remove()`. Reparenting preserves absolute position; set the intended relative position afterward when needed.
- Inspect existing `board.flex` or `board.grid`. Layout-controlled children should be positioned through layout settings, gaps, padding, and child sizing instead of manual coordinates.
- Use `penpotUtils.addFlexLayout(container, dir)` when converting a container with existing children; it preserves their visual order. For new containers, use the documented layout methods. Do not assume every column layout reverses child order.
- Use documented Flex/Grid properties such as `rowGap`, `columnGap`, and side padding. For Grid layouts, add tracks with `grid.addColumn(type, value?)` / `grid.addRow(type, value?)` (`type`: `"flex" | "fixed" | "percent" | "auto"`) and place children with 1-based `grid.appendChild(shape, row, column)`. Inspect `LayoutChildProperties` for child sizing and margins; their names differ from token property names.
- Use `auto`, `fill`, or `fix` sizing deliberately. Avoid invisible spacer rectangles when layout gaps/padding express the design.
- `penpot.createText()` can return null; check it before styling. `resize()` changes the text box, not font size, and resets `growType` to `fixed`. Restore `auto-width` or `auto-height` when that is the intended behavior.
- Use existing typography styles and confirm fonts/variants through `penpot.fonts`. Do not guess an installed weight or confuse library typography property names with text-shape properties.
- Await `penpot.waitForLayoutUpdate()` before reading geometry affected by a change in the same call. Check rendered `textBounds`, clipping, and wrapping rather than only formal width/height; treat sub-pixel glyph metric overhang (`<= 1px`) in `textBounds` as normal rather than overflow.
- Avoid browser-bound globals like `structuredClone` inside `execute_code` (they throw `Illegal invocation` in Penpot's plugin sandbox); use `JSON.parse(JSON.stringify(...))` or shallow object copies instead.
- Replace fill/stroke arrays as documented rather than mutating individual read-only entries. Check current `Fill`, `Stroke`, `Shadow`, and `Blur` definitions when adding effects; avoid copying version-specific effect recipes blindly.

## Batches, retries, and verification

Size each `execute_code` call to one meaningful logical unit (for example: setting up token sets and themes, building a board/section, or applying a binding pass)—avoid both monolithic whole-file loops and over-splitting a single card or token catalog into many separate model turns.

When your harness runs tools inside a programmatic runner (such as a JS `exec` environment), you can `await` multiple ordered `execute_code` steps sequentially inside one model turn (for example: create shell → populate content → apply token bindings) so the Penpot canvas updates live step-by-step with zero extra model round-trips. Stop the sequence and return immediately if any step throws or fails a guard check. On standard single-tool-call harnesses, keep each logical unit in one call and verify at milestone boundaries.

At the start of each mutation, use the selected server/session and confirm the active file/page IDs match the recorded target. Return changed shape/asset IDs and verify persisted results at milestone boundaries (and always after a token-binding pass, timeout, or partial failure). After a partial failure, inspect what persisted and finish only the remaining work. Search before creating; do not clear and rebuild a page as a retry strategy.

Check the changed subtree for:

- Correct parentage, intended layer order, and retained component links.
- Expected token bindings and resolved values, with no unintended shared definition changes.
- Text wrapping, clipping, overlap, and containment. Decide whether content or container sizing is wrong before adjusting either.
- Consistency with nearby content, including readable text, contrast, and the requested interaction states.

Export affected boards/shapes with `export_shape` using explicit shape IDs rather than `"page"` (`shapeId: "page"` exports `penpot.root`, which can time out in Penpot's exporter) and inspect the returned image directly when possible—do not write verification exports to disk. Structural checks and visual inspection answer different questions; neither alone proves the other passed.

## Prototyping, when requested

Inspect existing flows and interactions, including those on nested controls. Read `Page.createFlow`, `ShapeBase.addInteraction`, and the required action/animation types before wiring.

Resolve trigger shapes and destination boards by ID within the intended scope. Add navigation to the actual control unless the whole board is meant to be clickable. Reuse existing equivalent interactions instead of duplicating them on retries, and preserve unrelated interactions.

Use the file's existing motion conventions. Do not impose fixed durations or rename boards to a new flow naming scheme. Include `easing` (e.g., `"ease"` or `"linear"`) on interaction animations—Penpot's validator rejects animations with `duration` alone. For overlays, verify opening, closing, and outside-click behavior required by the brief.

Verify destination IDs for navigation/overlay actions. Actions such as close-overlay or previous-screen do not require an explicit destination. Inspect nested controls as well as boards; a board with no direct interaction is not necessarily a dead end. Report the structurally checked flows and paths. Verify through Penpot MCP tools only—do not open or automate browser or desktop UI to test playback unless explicitly requested.

## Source and adaptation

Reviewed the upstream [SKILL.md](https://github.com/ar27111994/penpot-mcp/blob/main/penpot-mcp/SKILL.md) and all four [references](https://github.com/ar27111994/penpot-mcp/tree/main/penpot-mcp/references) on 2026-11-06:

- `penpot-api-patterns.md`: retained discovery, page switching, token application, reuse, geometry/text, session state, and retry patterns; corrected conflicting API claims against connected MCP documentation.
- `design-system-workflows.md`: retained inventory, semantic token mapping, and reuse-before-creation; omitted prescribed palettes/scales, full-system audits, and per-batch approval gates.
- `prototyping-workflows.md`: retained scoped triggers/destinations and interaction verification; omitted forced naming, bulk resets, and arbitrary coverage scores.
- `design-to-code-workflows.md`: reviewed but not included; application code generation is outside this skill's page-design workflow.

Setup, credential handling, model selection, generic prompt templates, and platform-specific starter layouts were also omitted. Adapted material is covered by the [upstream MIT license](../LICENSE).
