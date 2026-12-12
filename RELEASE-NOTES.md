# mcp.af 1.3.0 · Co-design in Affinity

Select a design, try two editable variations, move the logo by hand, then ask your assistant to borrow one version’s crop while keeping the other version’s typography and your logo position.

## What's new

- Inspect the selected artwork with its bounds, neighbors, clipping, paint, stroke, effects and type runs. Check available fonts before changing a typeface.
- Compare context, isolated artwork and full-spread PNG previews. Reuse a region to compare the same detail after editing.
- Duplicate native objects, groups and artboards into editable directions. Apply focused changes with a dry run, property checks, optional pins, readback and grouped undo.
- Search the running SDK by design vocabulary and symbol. Results show the current indexing coverage and where matching signatures came from.
- Use bridge-owned tools when Affinity opens after your assistant. Upstream capabilities are checked when needed. Additional native tools may require the host to refresh its catalog.
- Keep large text inventories manageable with byte budgets. Numbering now refuses linked frames. The explicit correction tool continues to support linked stories.

## Compatibility and limits

The existing plugin ID, endpoint settings, batch tools, native forwarding and script modes are retained. The linked-frame refusal is a deliberate safety change. Pins protect guarded design passes during one connection. They do not lock objects in Affinity. Preview export requires filesystem permission in Affinity. Complex paints and rich text can still use the live SDK.

Choose the ZIP matching your computer, compare SHA-256 with the published checksums, and follow INSTALL.md or UPDATING.md. Restart Codex after registration. Windows x64 was exercised with Affinity 3.3.3.5004. Windows ARM64 and macOS Apple Silicon packages were checked as archives. See VALIDATION.md for scope.
