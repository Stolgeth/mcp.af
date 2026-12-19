# Technical reference — mcp.af 1.4.0

## Installation and configuration

Use the desktop ZIP matching your native OS and CPU. It includes the required
runtime, connector and installation tools; no separate Node.js or npm setup is
needed. Follow the [installation guide](../INSTALL.md) and its explicit
Codex desktop-profile selection. The installer generates the correct local MCP
configuration and verifies the cached skill and runtime path.

The server communicates through MCP on stdin/stdout; diagnostics use stderr.
Launching it alone in a terminal does not provide an interactive application.
Use the documented environment settings below for configuration. After changing
plugin registration, restart Codex and open a new local task.

## Discovery and other local MCP clients

The default upstream transport uses SSE. For a server offering Streamable HTTP, set `AFFINITY_MCP_TRANSPORT=streamable-http` and set `AFFINITY_MCP_SSE_URL` to its advertised endpoint. Transport selection applies before a tool call. Status reports upstream identity, advertised capabilities, and total tool count across pages. The original first-page count remains available. When Affinity starts late, the bridge retries catalog reads with backoff and notifies the client when discovery recovers.

Any local MCP client supporting stdio can launch the extracted package. In its server settings, use the absolute path to `runtime/node.exe` on Windows or `runtime/bin/node` on macOS as the command. Supply the absolute path to `server/app/connector.mjs` as the single argument. Keep the package together. Client configuration formats vary.

## Tools and call economy

| Tool | Work performed in one client call |
|---|---|
| `affinity_research` | Search live modules and optionally consult the shared hint service |
| `affinity_build_vectors` | Create editable shapes, paths and artistic text |
| `affinity_typeset` | Format exact Unicode ranges and whole-story paragraph styles |
| `affinity_build_script` | Preview a native dialog script or save a reviewed definition and verify the source |
| `affinity_create_artboard_grid` | New document, N numbered artboards, editable centered text, full readback |
| `affinity_inspect_document` | Artboards, nested layers, design values, session targets, font lookup and story pages |
| `affinity_preview` | Full spread, isolated selection or a repeatable region as PNG |
| `affinity_create_variants` | Editable copies at explicit offsets |
| `affinity_list_symbols` | Search native Symbol instances on the active spread by name or selection |
| `affinity_place_symbol` | Duplicate a verified instance to absolute positions, optionally on a different artboard or layer |
| `affinity_prepare_symbol` | Check and select the artwork for one native Create action |
| `affinity_verify_symbol` | Check the replacement, selection, parent, geometry and history after Create |
| `affinity_pin_properties` | Replace or clear in-memory guards for design passes |
| `affinity_apply_edits` | Preflight, apply, verify and optionally preview a revision |
| `affinity_read_preamble` | Current scripting instructions, including after a late start |
| `affinity_arrange_artboards` | Ordered grid, optional text centering, geometry and hierarchy verification |
| `affinity_number_artboards` | Number existing fields, skip matching text, verify every target |
| `affinity_correct_text` | Guarded batch corrections, linked-story grouping, exact readback |
| `affinity_preview_artboard` | Cropped inline PNG via native export, temporary file cleanup |
| `affinity_search_sdk` | Rank design terms and live SDK symbols, or search selected topics |
| `affinity_execute_native` | Original script arguments and output schema advertised by Affinity |
| `affinity_status` | Cached connection/catalog status with freshness information |

All upstream tools remain available, and unfamiliar future tool names are forwarded without a fixed allowlist. Resources, resource templates and prompts are proxied when exposed upstream. `execute_script` supports verified synchronous/promise execution and unchanged native mode. See [the skill's batch reference](batch-tools.md) for the optional shortcuts.

## Creative workflows

See [editable vector and typography examples](batch-tools.md#creative-tools) and the [dialog builder](scripts-and-brand-kit.md#configurable-dialogs). Use `affinity_research` for unfamiliar tasks. Its optional query stays local. Shared lookup sends only the preset question for the subject. Set `shared:false` to skip it. The bridge caches successful answers by subject for ten minutes in memory and discards them on a catalog reset. Confirm advice in live modules. Posting a hint or bug report is separate and requires permission.

## Native Symbols

Start with MCP. Check `affinity_status.upstream_symbol_tools` and live SDK topics for newer native commands. On Windows build 3.3.4.5118, the SDK exposed placed instances as groups with a built-in description of Symbol. This fallback depends on the type labels returned by the running build. Treat unknown labels as unconfirmed. The connector does not use a layer name as evidence, infer a common definition from names, or enumerate panel-only entries.

Use the session and spread returned by `affinity_list_symbols`. Set `expected_history_position` to its `history_position`, choose the desired instance by `target`, and pass a `positions` array of up to 50 distinct top-left spread coordinates. For example, `[{"x":460,"y":40},{"x":620,"y":40}]` places two linked instances. Use `dry_run:true` first. The default destination is the original parent. Changing parent requires the `destination` target from design inspection and takes one extra undo step. If any verification fails, inspect the document before continuing.

For new artwork, inspect the object or group and pass the same identity fields to `affinity_prepare_symbol`. The selection step returns `created:false`. In builds without a native MCP or SDK action, the user presses Create once in the Symbols panel. Pass `verify_args` unchanged to `affinity_verify_symbol` before using the instance. The recorder rejected Add symbol on the tested build. Manual creation does not require desktop automation.

Only opt into `allow_symbol_sync` for intended edits to shared children. Native sync and partial overrides control propagation. The placement postcondition checks geometry, structure and instance type without changing artwork to test propagation.

The connector retries an explicit File not found response from `read_sdk_documentation_topic` once. Persistent misses appear under `unavailable`. Automatic scans defer those topics for 30 seconds. Explicit topic requests can try them again immediately.

## Co-design

Inspect the selected objects with design view and compare matching context previews. Duplicate independent artwork before exploring directions. Read the actual property values, specify protected elements, dry-run the intended edits and verify readback. See [co-design examples](batch-tools.md#co-design-examples).

Bridge-owned tools are discoverable before Affinity starts. Use the status capability flags to check availability. A tool appearing in the list does not guarantee upstream support. Document IDs and pins are session-specific. The current assistant connection holds pins in memory, and only the design edit tool enforces them.

## Artboard example

Create the common 57-board layout with one call:

```json
{"count":57,"columns":9,"width":320,"height":240,"gap_x":40,"gap_y":40,"center_last_row":true}
```

Send this to `affinity_create_artboard_grid`, then one `render_spread` call for the overview. The built-in operation loads the SDK preamble internally once per connection; warm calls need only one upstream script request. Geometry-dependent creation uses three compound undo units inside that script. Existing-document batches use one compound command and verify the result in the same script. This removes per-artboard and per-field client calls; it is not a claim that Affinity itself became faster.

## Error and consistency contract

- Requests are serialized per bridge process. Separate clients/processes and interactive user edits are not globally locked. UUID/active-document checks, optional history guards and exact source checks help catch stale plans.
- Commands are never automatically replayed after transport errors or timeouts. A missing reply does not prove that a mutation failed to happen.
- Raw script responses contain `structuredContent: {ok,value,logs,logsTruncated}` and matching JSON text. Native exceptions set `isError:true`. Missing/duplicate terminal envelopes are unconfirmed errors. Ordinary console text containing “Error” is not treated as failure.
- Verified code runs inside a function; use `return` for a JSON-serializable value. Locals do not persist between calls. A returned promise is awaited; `async:true` also enables top-level `await`. Await all asynchronous work whose completion you need verified. Unawaited callbacks are outside the completion contract. Execution success does not verify edit postconditions.
- `mode:"native"` forwards the original script unchanged and preserves upstream results. Use it for scripts requiring the original execution context. Its `_meta.affinityExecutionVerified` is false; native error flags may be unreliable, so require explicit success output/readback. Do not combine native mode with `async:true`.
- Built-in tools additionally verify their requested postconditions. Preflight covers every target before execution. A compound command is an undo unit, not transactional rollback; native errors can still leave partial changes.
- Correct-text ranges use **Unicode code-point offsets**, not UTF-16 indices. They are half-open and story-global. Full-story replacement can change mixed formatting; targeted ranges preserve surrounding runs. Independent stories are never deduplicated by their text.
- `affinity_preview_artboard` writes only its uniquely named temporary file inside Affinity's permitted root. It reads the bytes through the app, removes that file and leaves selection/history unchanged. Permission denial is reported. If cleanup fails, the response identifies the remaining file.

By default, `execute_script` returns a structured execution envelope rather than unclassified console output. Set `mode:"native"` for original source/result semantics, or adapt async code to return/await its completion. Status result fields use snake_case. Other upstream tools' result formats remain unchanged.

## Script library and placed SVG workflows

For new dialog scripts, preview and save with `affinity_build_script`. For existing entries, use the app's library tools. Use `list_library_scripts`, inspect the exact title with `read_library_script`, execute reviewed self-contained source, and verify saved source after `save_script_to_library`. Listing format remains upstream plain text. Do not assume title splitting, overwrite semantics or bundle-aware invocation.

`Environment.resources` exists in Affinity 3.3.3; its bundle was empty in the tested MCP context. Required resources and configuration must be checked before mutation. Reading and executing library source does not carry its associated bundle, including in native mode. MCP protocol-resource forwarding is a separate mechanism.

Placed SVG work uses actual document nodes. Editable vectors support verified whole-artwork transforms and targeted fill changes; embedded internal vector edits are declined unless a separate route has been established. Preserve clipping, hierarchy, selection and unrelated artwork. No Brand Kit panel browsing, placement or setting control is claimed. Acceptance uses equivalent editable and embedded SVG representations, not Brand Kit-origin detection. See [scripts and placed artwork](scripts-and-brand-kit.md).

## Configuration and scope

| Environment variable | Default |
|---|---|
| `AFFINITY_MCP_SSE_URL` | `http://localhost:6767/sse` |
| `AFFINITY_MCP_CONNECT_TIMEOUT_MS` | `5000` |
| `AFFINITY_MCP_REQUEST_TIMEOUT_MS` | `60000` |

Timeouts accept integers from 100 to 300000 milliseconds. Use the loopback default for normal local use. Pointing the adapter at another host makes that host the execution environment; this package does not add authentication to Affinity's server. Raw SDK access remains powerful and is governed by Affinity's permissions. The adapter adds no telemetry, network listener, or external reporting. Upstream tools that publish SDK hints/issues remain available and should only be used with the user's authorization.

Focused batch tools target directly contained, uniquely named artboards and fields. Layout targets must have equal sizes; rotated boards, nested group traversal and general-purpose rich-text formatting are outside the tested scope. Preview output is bounded to 2048 pixels and 10 MB. Tests cover specific workflows, not the entire Affinity SDK. See [the validation record](../VALIDATION.md) for platform evidence and exact app builds. Multiple competing bridge processes are not covered by these tests.

## References

This connector depends directly on the official MCP TypeScript SDK rather than modifying a dependency in `node_modules`.

Structured results, tool errors, annotations, pagination and list-change notifications follow the [MCP tool specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools). SDK behavior was checked against documentation served by the running Affinity app. See [Affinity 3.3 SDK notes](sdk-notes.md) for the verified app features and official release sources.
