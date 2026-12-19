# mcp.af 1.4.0

Create editable artwork, refine type and turn a repeat task into an Affinity script with its own settings dialog.

## What’s new

- **Editable vectors.** Build rectangles, ellipses, stars, polygons, open paths, closed paths and cubic Bézier curves. Add artistic text in the same batch. Inspect the result or undo the batch in one step.
- **Typography.** Format exact text ranges without replacing the surrounding copy. Adjust font, tracking, kerning, baseline offset, color, capitals, underline, strikeout and super/subscript. Full-story formatting adds alignment, spacing and indents.
- **Reusable scripts.** Preview the complete source of a native dialog with text, number, choice and checkbox fields. Saving checks the preview digest, looks for a title collision and reads the saved source back. Saving does not execute the script.
- **SDK research.** Consult the running SDK and optionally search shared hints using fixed generic questions. The free-text query stays local. Use `shared:false` to skip shared lookup.
- **Native Symbols.** Find placed instances, duplicate them across artboards and opt into shared edits. On the tested build, creating a new definition still needs one Create action in the Symbols panel. The connector prepares and verifies the selection.
- **Compatibility.** A transient missing SDK file gets one retry. Registration checks use the local marketplace filter when the host supports it. The skill prioritizes MCP and requests explicit permission before resorting to Computer Use.

## Install or update

Choose the Windows x64, Windows ARM64 or Apple Silicon ZIP. Compare it with SHA256SUMS.txt. Follow INSTALL.md or UPDATING.md, restart Codex and open a new local task. Existing users keep the same plugin identity and profile. Download the platform package rather than a GitHub-generated repository snapshot.

See [validation details](https://github.com/Stolgeth/mcp.af/blob/v1.4.0/VALIDATION.md) for native testing and platform limits.
