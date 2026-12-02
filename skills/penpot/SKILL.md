---
name: penpot
description: GifCo's Penpot workflow for creating, editing, or inspecting designs on a page identified by ID or name through an already connected MCP session. Prefer existing design tokens, components, and assets.
---

# Penpot

This is GifCo's maintained skill from `GifCo/gifco-skills`. Use its bundled references; the upstream community link is attribution, not a dependency or an instruction to install or load the upstream skill.

Work in the open Penpot file through the active MCP connection. Assume Penpot is open and the harness already has the required credentials. If the connection is unavailable, report the specific blocker; do not start installation, credential setup, or configuration changes.

## Invocation and page selection

Accept `penpot <page-id or page name> [task]` or `$penpot <page-id or page name> [task]`. Page names may contain spaces; quotes are optional when the intended name is clear.

Examples:

- `penpot Checkout`
- `$penpot "Mobile Screens" refine the checkout form`
- `$penpot 123e4567-e89b-42d3-a456-426614174000 add a settings panel`

1. Choose one Penpot MCP server before calling any tools. If only one Penpot server is available, use it automatically. If multiple Penpot servers are exposed, use the one named by the user or already selected in this conversation; if none was specified, ask which server to use rather than probing or loading docs from multiple servers. Reuse the selected server and session on follow-ups, and only re-resolve if the user switches targets or the session becomes unavailable. See [connection and session handling](references/building.md#connection-and-session-handling).
2. Read the chosen server's `high_level_overview` once per conversation before calling `execute_code`. Call it separately from other documentation and reference reads (if your tool runner can filter output, surface only the sections relevant to the task). Use `penpot_api_info` only for types or members not already covered by `high_level_overview` (or after an error).
3. On initial use or after reconnecting, combine session confirmation with the first read needed for the task (list pages and IDs when resolving a new target; reuse verified file/page context on routine follow-ups). When the tool schema exposes `sessionId`, retain the chosen browser session and supply it on calls that support it. If `penpot.currentFile` is `null` on the Dashboard, use `penpotMgmt` when available to open an explicitly requested file, or ask the user to open the target file. Resolve the supplied page ID exactly or match the complete page name; if no exact name matches, accept a unique case-insensitive match. For duplicates, missing pages, an unclear file, or an ambiguous boundary between the page name and task, show the relevant names or IDs and ask which to use. Create a missing page only when requested.
4. If `penpot.currentPage?.id` is not already `targetPage.id`, await `penpot.openPage(targetPage)` in a separate call from design writes, then verify the active file and page IDs and inspect the target page in the next call. Keep the server, session (when supported), file, and page as the task scope. Check the active file and page inside each write call before changing anything. A stable session ID does not mean the user is still in the same file.
5. If only a page was supplied, inspect it and summarize the available design system and readiness to work. Do not invent a design task. If a task was supplied or established in the conversation, proceed with it.

Pages belong to files. Resolve within the selected file, not every file in the project. For an explicitly requested different file, use `penpotMgmt` only if available and documented by the connected server, as described in the reference. Otherwise explain which file needs to be connected.

## Design tokens and reuse come first

- **Always use design tokens where possible.** Inspect existing token sets, active themes, and bindings before styling. Choose tokens by semantic purpose, not merely by matching values. Bind tokens to supported shape properties; copying a resolved hex value or dimension is not a token binding.
- Preserve existing token bindings and theme behavior. Direct property writes can remove bindings. Do not change shared token definitions or activate another theme just to style a local element.
- **Always look for a suitable asset or component before building from scratch.** Search the local library, connected libraries, and relevant existing page content for components, variants, icons, images, colors, and typography styles. Prefer a component instance and its existing variants/overrides; preserve its link to the source.
- If no suitable token or asset exists, follow the file's established conventions and the user's brief. Add only the missing reusable definitions needed for the task, checking for duplicates first. Use direct values only when a binding is unsupported or no suitable token can reasonably be used, and briefly report the exception. Do not impose a new palette, spacing grid, or component system on an existing design.
- Treat edits to component sources and shared tokens as changes affecting their consumers. Keep page work scoped to instances unless the requested change calls for a shared update.

## Build and verify

Read the relevant sections of [Building with Penpot](references/building.md) when creating or modifying designs. Consult its prototyping section only when wiring interactions.

Inspect the relevant boards and describe the intended change briefly, then carry out authorized work. Group work into meaningful logical milestones (e.g., a token system setup, a board or major section, a binding pass) rather than fragmenting one unit across many tiny turns. When your tool runner can execute sequential `execute_code` calls within a single turn, chain ordered sub-steps (such as shell → content → bindings) inside one turn so the canvas updates incrementally without extra model round-trips. Return changed IDs and verify at milestone boundaries or after any timeout/partial failure; avoid duplicate shapes, assets, and interactions.

If the tab suspends, the connection drops, or the server reports a save failure or rollback warning, stop writes and follow the reference's recovery procedure. Small batches and verification do not require repeated user approval; involve the user when the tab needs waking/reconnecting, the file needs reopening, or the intended target is unclear.

Use the file's naming and layout conventions. Prefer Flex/Grid for structured layouts, maintain component links, and preserve content outside the requested scope.

Verify structure, token bindings, component reuse, and text/layout bounds. Export the changed board or shape for visual inspection when supported. If export fails, report the visual verification gap and complete structural checks; do not claim a visual pass.

Finish with the page name/ID, what changed, what was reused, and any missing tokens/assets or verification gaps. Keep it brief.

Adapted from [Ahmed Rehan's penpot-mcp skill](https://github.com/ar27111994/penpot-mcp/tree/main/penpot-mcp); see [upstream license](LICENSE).
