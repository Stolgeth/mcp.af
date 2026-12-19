# Batch tools

## Creative tools

For both tools below use the active `document_session_uuid`, `spread_index` and `expected_history_position` from design inspection. Start with `dry_run:true`. A successful dry run changes no document state. On a failed write, inspect before doing anything else.

### Editable vectors

Pass an `items` array to `affinity_build_vectors`. Optionally pass an inspected artboard or layer target as `parent`. Omitting it inserts at the spread root. All coordinates use the spread. Shapes use top-left boxes. Stars and polygons start at twelve o’clock and rotate in degrees. Each batch supports 100 uniquely named objects and up to 4096 curve segments in total.

```json
[
  {"kind":"ellipse","name":"Sun","box":{"x":80,"y":50,"width":120,"height":120},"fill":"#F9AC44"},
  {"kind":"star","name":"Flash","center":{"x":245,"y":78},"vertices":8,"radius":38,"inner_ratio":0.55,"fill":"#21414C"},
  {"kind":"path","name":"Wave","start":{"x":40,"y":185},"segments":[{"c1":{"x":110,"y":95},"c2":{"x":210,"y":240},"x":300,"y":140}],"stroke":"#21414C","stroke_width":5},
  {"kind":"art_text","name":"Title","anchor":{"x":40,"y":245},"font_family":"Arial","font_size":36,"text":"Tide","fill":"#21414C"}
]
```

For straight segments supply just x and y. To fill a path, use `closed:true`. A stroke requires both color and width. A polygon uses the same center, radius and vertex count fields as a star. Use six or eight hex digits in RGBA order. Check available font families first. The text anchor is a baseline point. Read measured bounds after insertion.

### Advanced typography

Pass one text `target` and a `ranges` array to `affinity_typeset`. Indices are zero-based Unicode code points with exclusive ends. For a story reading “A😀B Test 42”, the following changes only B and 42.

```json
[
  {"begin":2,"end":3,"before":"B","set":{"italic":true,"tracking":0.04,"fill":"#B44942"}},
  {"begin":9,"end":11,"before":"42","set":{"script":"Superscript"}}
]
```

Set only intended properties. Other options include font family, size, kerning, vertical offset, no-break, capitals, underline and strikeout. Values use SDK units. For alignment, paragraph spacing or indents, use one range covering the full story. Inspect any affected Symbol first and set `allow_symbol_sync` only for intentional shared changes. Linked text needs a separate story-aware workflow. Check returned runs and a matched preview before accepting a revision.

Each successful mutation returns counts, verification and history steps. Failures set `isError:true`. `dry_run:true` preflights existing-document batches without executing commands. Optional `expected_history_position` guards a previously inspected document. Geometry uses spread units; created documents use pixels at 72 DPI.

## New grid

Call `affinity_create_artboard_grid` with `{count:57, columns:9, width:320, height:240, gap_x:40, gap_y:40, center_last_row:true}`. It creates editable fields named `number`, checks the selected font, then creates boards, fields and centers them in three undo units. Defaults: Arial Normal, 48 px. Optional `font_family`, `font_size`, `field`. A second call creates another document.

## Existing artboards

Use `document_session_uuid` from inspection. Supply `artboards:["1","2",...]` in the intended row-major order. `spread_index` is optional; omission uses the current spread. A batch mutation requires its spread to be current; switch through the SDK first when necessary. Artboards and text fields must be direct children and uniquely named. Nested groups are not traversed by these focused tools; general SDK scripts can traverse and edit them.

- Arrange: `columns`, optional `gap_x`, `gap_y`, `origin_x`, `origin_y`, `center_last_row`, `center_field`. Gap and origin default to zero. Supports equal-size, axis-aligned artboards; mixed sizes need a custom layout script. Children travel with their artboard. The named center field is centered using visible bounds; no optical adjustment is implied.
- Number only standalone fields. Linked stories are rejected. Use `field`, optional `start` (1), `step` (1), `prefix` and `suffix`. Replaces the whole field; use a consistently styled number field. Center afterwards if needed.
- Correct: `edits:[{artboard,field,before,after,replacements?}]`. No replacements means whole-story replacement, which can change mixed formatting. Targeted replacements preserve the surrounding formatting.

Example correction:

```json
{"artboard":"12","field":"status","before":"Ready for reviwe","after":"Ready for review","replacements":[{"begin":10,"end":16,"text":"review"}]}
```

Ranges are half-open `[begin,end)` and use Unicode code points. For `A😀 typo`, `typo` begins at 3, despite its UTF-16 index being 4. Before/after checks are exact, including combining marks and whitespace. Invalid, overlapping or conflicting linked-story edits fail before any command is executed. Edits targeting different frames of the same story must have identical before/after/ranges; they execute once per story and are verified through every requested field. Identical independent stories stay independent.

## Readback and previews

Inspection works on ordinary documents as well as artboard documents. It defaults to at most 100 artboards; `offset` and `limit` page them. `include_layers:true` adds a top-level layer inventory and `next_layer_offset`. `include_text:true` includes up to `field_limit` artboard fields (default 500) and 2000 characters per field. Truncation is explicit. Follow a truncated artboard’s continuation object verbatim. For a longer story, pass its node_path with view="text", retain the UUID, spread_index and expected_history_position, and advance text_offset to next_text_offset. Read nested children and selected nodes with view="children" and view="selection".

`affinity_preview_artboard` takes UUID, `artboard`, optional `spread_index` and `max_dimension` (default 1024, maximum 2048). It exports a PNG to a unique temporary filename in Affinity's first allowed filesystem root, reads it inside Affinity and removes that file. It returns an inline image, dimensions and byte count. Filesystem permission is required. A cleanup warning identifies a file that remains. Selection and document history are unchanged. `render_selection` is unsuitable for cropped artboard previews on the tested 3.3 build.

Limits: at most 500 new artboards, 1000 targeted existing artboards, 5000 correction targets and 2 million input characters. These are request bounds, not performance guarantees. Batch tools do not save automatically. Inspect after uncertain failure; a native command failure can leave partial changes.

## Co-design examples

### Inspect and compare

Call `affinity_inspect_document` with `{"view":"design"}` on a selection or supply `node_path` and `expected_node_id` for an object. Read up to 12 items per page with `offset` and `limit`. Colors include native space and an RGBA rendering. The first 10 glyph runs, 16 gradient stops, 12 effects and four nearby siblings are the maximum returned per object. For a font lookup add `"font_query":"Georgia"`. Inspect again if the object moves in the tree. Never transfer identifiers between document sessions.

Use the current `document_session_uuid` and `spread_index` for all examples. The illustrative target below must come from the live inspection. Keep IDs as exact strings.

```json
{
  "document_session_uuid":"SESSION",
  "spread_index":0,
  "target":{"node_path":[1,0],"node_id":"245","parent_id":"128","spread_id":"112"},
  "mode":"context",
  "padding":24,
  "scale":1,
  "max_dimension":1024
}
```

Pass this to `affinity_preview`. Omit the target to use the selection. Choose `mode:"isolated"` for just the selected content or `mode:"spread"` for the composition. Default context uses a crop from a spread export. Zero padding with a selection can use native selection-area export. Repeat the returned `preview.region` with the same scale and size limit for comparisons. Region coordinates are clipped to the spread. Output is capped at 2048 pixels per side, the intermediate image at 4096 pixels per side and nine megapixels. Check `actual_scale` before judging fine detail. PNG tools need an allowed Affinity filesystem root and remove their temporary exports. Use native render tools where available if filesystem permission is off.

### Create and revise directions

For `affinity_create_variants` supply the document, spread, current `expected_history_position`, target and `offsets:[{"x":440,"y":0},{"x":880,"y":0}]`. Check free space first. Duplicate an independent group, layer, artboard or object. Use the returned copy targets to find each copy’s children again. Offsets are spread units relative to the original. Each subsequent design pass is its own undo step. Duplicating linked resources can preserve an external reference. Check shared dependencies before editing a resource. Do not assume a copied resource has independent contents.

For `affinity_apply_edits`, the target, property values and region must come from current inspection and preview results. Example of a single color change with a protected logo placement:

```json
{
  "document_session_uuid":"SESSION",
  "spread_index":0,
  "dry_run":true,
  "edits":[{
    "target":{"node_path":[1,0],"node_id":"245","parent_id":"128","spread_id":"112"},
    "before":{"fill":"#465FCDFF"},
    "set":{"fill":"#920AC5"}
  }],
  "protect":[{
    "target":{"node_path":[1,1],"node_id":"246","parent_id":"128","spread_id":"112"},
    "values":{"box":{"x":200,"y":35,"width":110,"height":70}}
  }],
  "preview":{"region":{"x":20,"y":20,"width":320,"height":220}}
}
```

Run the checked plan with `dry_run:false` when authorized. Up to 50 distinct targets can be changed together. Check `ok`, `conflicts`, `history_steps` and the image. A separate `preview_error` after an applied edit calls for another preview only. A compound command groups undo and does not guarantee rollback.

- `box` transforms spread bounds. `frame` transforms a nested object's bounds relative to its parent, preserving the clipping structure. For matching masks, copy A's frame value into B's set and use B's current frame in before. Check aspect and mask size before transferring a crop.
- `name`, `visible`, `opacity` (0–1), solid `fill` and `stroke` (#RRGGBB or #RRGGBBAA), and `stroke_width` use the available inspection values. A missing stroke can be reported as `"none"`. Setting a color creates an RGB solid. Preserve spot colors, complex paints, color spaces and gradient transforms through specific SDK operations instead.
- `font_family`, `font_size`, `tracking` and `italic` apply to a single uniform unlinked story. Use the SDK’s glyph height and character spacing units. Inspect mixed runs and linked flows separately. Recheck line breaks after formatting.
- Set `affinity_pin_properties` with document, spread and `pins` in the same format as `protect`. It replaces the list for that session and spread. Pass an empty array to clear it when requested. Pins are in memory for the current upstream connection and do not lock the Affinity UI, batch tools or scripts. The design view reports current pins.
- A strict history guard rejects all intervening changes. To preserve an unrelated move, refresh the affected targets, check their identities and expected values, then use property guards. Resolve conflicts with the designer before replacing their work.

### SDK and inspection limits

Search terms such as gradient, kerning, tracking and text on a path lead to live wrappers or examples. `affinity_search_sdk` reads a small number of matching topics to index signatures. Use `scan_more:true` to extend the in-memory index by up to 12 files per call. Check `index.complete` and search exact filenames for evidence. A miss in a partial index is inconclusive. The bridge clears the index on catalog changes and reconnects. `affinity_read_preamble` is available even if the host cached its initial tool list before Affinity started.

For large artboard inventories the default field budget is 196608 UTF-8 bytes. The design view defaults to 98304. Override with `byte_budget` from 16384 to 500000. This budget counts serialized rows. Metadata and one oversized first row can exceed it. Follow each field continuation before advancing. IDs are strings even if a particular SDK declares them as numbers.
