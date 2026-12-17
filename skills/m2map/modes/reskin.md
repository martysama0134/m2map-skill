# reskin — rebias a map to another biome

Keep the terrain shape, the layout and the spawns; swap the palette, the props
and the lighting. The cheap way to get a snow version of a field map.

## What changes and what does not

| Kept | Replaced |
|---|---|
| `height.raw` | textureset + `tile.raw` |
| `water.wtr` | `areadata.txt` (props swapped by family) |
| regen and spawn files | `.msenv` |
| `MapSize`, `BasePosition` | `attr.atr` + `server_attr` (footprints moved) |

Re-runs stages 5 (texture), 6 (objects), 7 (attr) and 8 (finish).

<EXTREMELY-IMPORTANT>
**Attr must re-run.** The original design re-ran texture, objects and finish and
left collision untouched, which leaves invisible blockers where the old
buildings stood and no collision under their replacements. Object footprints are
an input to attr.
</EXTREMELY-IMPORTANT>

## Swapping props by family

Load the target archetype doc and map each source family to its counterpart:
broadleaf to conifer, field rock to snow rock, and so on.
`catalog/objects.json` groups props by family and folder, which is what makes
this mechanical rather than a guess.

Rules:

- **Match by family and role, not by name similarity.** `PropertyName` is not
  unique — 130 names are shared by 263 properties with different CRCs, and
  `temple/` vs `12temple/` is a re-authored copy with identical names and
  different CRCs.
- **Preserve position, roll and height bias** unless the replacement's footprint
  differs enough to intersect something.
- **A prop with no counterpart is a decision, not an error.** Either drop it and
  say so, or keep it and say so. Do not substitute something unrelated.
- **Never invent a CRC** (rule 2).

## Option B: the same props, recoloured in place

When the brief is "this map, other colours" (a themed copy of a dungeon: same layout, same props, blue instead of red),
do not swap families: recolour the props themselves.

1. **List the props the map uses** with their kind: buildings are `.prb`, **effect props are `.pre`** (same `YPRT`
   header, an `effectfile` line instead of `buildingfile`) - a lister that only reads `.prb` reports the fires / auras
   as missing. Count placements per CRC across every sector's `areadata.txt`.
2. **Recolour the textures** of each model into a new folder (the shipped ones stay untouched: other maps use them).
3. **Re-export each gr2** with the new texture paths into a new folder (m2blender: set `gr2_texture_path` on every
   material; copy the `.mdatr` the client resolves by pack priority, not the one beside the source file).
   Effect props: copy the `.mse` (and its textures) recoloured.
4. **New property files**: a copy of the original with the new `buildingfile` / `effectfile`, a new `propertyname`
   and a **new unique CRC**. The client reads the CRC from line 2 of the file (no formula): pick a number unused by
   every `.prb` / `.pre` in the property pack and in `property/reserve`, and check it. This is not "inventing a CRC"
   (rule 2): the CRC is new because the property file is new, and both ship together.
5. **Swap the CRCs** in every sector's `areadata.txt` (old -> new, position / rotation / height untouched).
6. **Ship the property pack.** The client loads properties only from the `property` pack (one pass at start): a new
   property file in a loose art / hot-reload folder is never read. Repack `property` and put it in the patch, with the
   pack holding the models.

Keep the generator as a script (mapping old CRC -> new CRC, recolour parameters) so the map can be rebuilt after a
change upstream.

## Texture remap by role

Do not map texture-to-texture by index. Map by **role**: the source's `base`
becomes the target's `base`, `cliff` to `cliff`, and so on. The snow textureset
family in the corpus is exactly this — a mechanical motif substitution that
keeps slot count and UV scales and only changes the art folder.

## Verify against the target, not the source

Render previews and compare the statistics to the **target** archetype: base
share, run length, object density, block fraction. A reskin that keeps the
source's density reads as the old biome wearing new textures.
