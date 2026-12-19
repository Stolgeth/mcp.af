# mcp.af 1.4.0 validation

19 December 2026. Native checks ran on Windows x64 with Affinity 3.3.4.5118 and bundled Node 24.21.0.

| Area | Evidence |
|---|---|
| Automated checks | 41 tests passed in the source suite and again with the packaged runtime and transport. Coverage includes input validation, dialog generation, malformed and stale writes, hint privacy and caching, library verification, symbols, packaging, discovery and connection recovery. |
| Live SDK and hints | The packaged connector exposed 33 tools with the tested app. A local-only SDK lookup, a generic shared lookup and its cached result passed. |
| Graphics | One insertion created seven editable objects on an artboard. Tests covered rectangle, ellipse, polygon, star, straight and cubic paths, and artistic text. Checks covered placement, color, stroke, stale targets and undo. |
| Typography | Styled disjoint Unicode ranges after an emoji. Verified tracking, kerning, superscript, decoration, color, baseline offset, capitals, paragraph spacing, alignment and indents. Overlap and stale text were rejected. Repeating the same formatting added no history step. |
| Reusable dialogs | Created native text, numeric, choice and checkbox controls. The harness supplied OK and Cancel results in place of manual clicks. The repeat script produced three correctly spaced copies in one undo step. A real script library save and exact source readback passed. Interactive rendering of the modal window was not independently verified. |
| Design and production | Live tests covered matched PNG previews, protected edits, editable copies, crop transfer, selection and spread rendering, nested artwork, PNG and SVG export, save and reopen, native and embedded SVG, async execution, linked text, 57 artboards and 114 targeted corrections. |
| Symbols | Preview development verified native detection, duplication on two artboards and shared child-fill propagation. The stable automated suite checked identification, placement preflight and creation guards. The native Create action was not repeated for the stable package. |
| Installation | Windows x64 isolated profiles covered the 1.3.0 upgrade, actual registration and Affinity connectivity, repeated installation, disabled and missing cache entries, uninstall and recovery. Both skills passed validation. |

## Other platforms

Windows ARM64 and Apple Silicon macOS packages received archive checks for CPU type, integrity, executable permissions where applicable, portable payload consistency, dependency notices and exclusion of private project files. Native execution of 1.4.0 on those platforms remains unverified.

## Limits

The app controls SDK capabilities and file, network and AI permissions. Only run reviewed library code. The bridge cannot guarantee full undo of external operations, automatic rollback or that a third-party script will work in every document. Native Symbol creation still requires the Symbols panel on the tested build. The studio workflow uses native controls and does not automate Affinity’s desktop interface.
