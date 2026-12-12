# mcp.af 1.3.0 validation

12 December 2026. Windows x64 native testing used Affinity 3.3.3.5004. The three desktop ZIPs bundle Node 24.21.0.

| Check | Scope |
|---|---|
| Automated tests | 32 passed. Includes late startup without a second tool list, SSE and Streamable HTTP, missing capabilities, pagination, stale identities, Unicode, PNG crop pixels and installer safeguards. |
| Co-design | In disposable Affinity documents, inspected selection, neighbors, paint and installed fonts. Created editable copies, moved a logo independently, transferred an image frame from A to B and undid the transfer. Verified the logo move and unchanged source. |
| Edits | Tested fill, stroke, weight, opacity, transforms, protected properties, dry run, stale-value refusal, font family, italics, size and tracking. Verified native artboard duplication and grouped undo. |
| Visual checks | Exercised isolated and contextual previews, repeated a region after edits, checked dimensions, history and selection. Existing spread, selection and artboard render paths also ran. |
| SDK discovery | Live searches located gradient, tracking, kerning and text-on-path wrappers or examples in the first three results. Signature indexing is incremental and scoped to the current connection. |
| Production fixtures | 57 artboards and 171 text fields, linked-story numbering refusal, controlled linked corrections, ordinary document save and reopen, existing script-library readback, editable and embedded SVG checks. |
| Upgrade | Windows x64 test profile upgraded from 1.2.0. Checked registration, cached files, repeat installation, moved extraction, disabled plugin detection, wrong profile and uninstall/reinstall. |
| Distributions | Windows x64, Windows ARM64 and Apple Silicon archives checked for SHA-256 integrity, CPU type, dependency notices, required assets, matching portable payloads and private-file exclusions. |

## Boundaries

Only the Windows x64 build ran natively for 1.3.0. No second Affinity build, ARM64 device or separate ChatGPT-only installation was available. Earlier platform tests do not establish native coverage for this version. Tests use synthetic documents and do not cover every font, color profile, effect, shared resource or object type.

The bridge checks advertised capabilities at runtime. Unsupported edits can require a custom script or manual work. Pins are connection-local guards for the design edit tool. History grouping is not a transaction. Inspect uncertain results before issuing further changes. PNG previews need Affinity filesystem permission. The packages are unsigned.
