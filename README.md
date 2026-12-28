# GroupOpacityBerth

[配布ZIPをダウンロード](./GroupOpacityBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local, reversible SVG compatibility adapter for **isolated group opacity** on fixed, opaque axis-aligned rectangular artwork. It partitions the group's covered area into disjoint rectangles using the last originally painted color at each point, then applies the group alpha once per tile. Surrounding artwork, group identity (optional ID), stacking position, viewport and all bytes outside the original group are retained. The original child objects can be restored byte-for-byte using the receipt.

## Why

According to SVG 2 rendering model §3.6, partial group opacity is applied after compositing the group's contents. If two opaque rectangles overlap inside a group of opacity 0.5, the overlapping area has the top rectangle's color with alpha 0.5 (not two layers of half-opacity paint).

There is an observed difference in the Qt 5.15.15 numeric-opacity rendering path, independently documented earlier in [SvgOpacityPctBerth](https://github.com/Masanori-Spec/svg-opacity-pct-berth/blob/main/README.md): a normal synthetic 52×40 group with two overlapping opaque red/blue rectangles yielded red single coverage (255,0,0,127) and mixed overlap (85,0,170,191). Inkscape 1.4 produced red single coverage and blue overlap both at alpha 128. That project explicitly only normalized percentage syntax and excluded group isolation. The earlier probe source is not included or replayed here. FlatBlendBerth instead handles opaque blend modes over an opaque backdrop; this adapter addresses ordinary source-over group alpha.

This tool intentionally fixes one narrow geometry case. It is unnecessary when a renderer already implements the required isolation correctly. It is not a general SVG compositor or a substitute for rasterizing arbitrary artwork.

## Use

Python 3.10+ standard library, offline; no external dependencies for the converter.

~~~
python3 group_opacity_berth.py inspect examples/000/source.svg
python3 group_opacity_berth.py convert examples/000/source.svg converted-000 --partition-isolated-group
python3 group_opacity_berth.py restore converted-000/candidate.svg converted-000/receipt.json restored-000.svg
cmp examples/000/source.svg restored-000.svg
~~~

Inspect is read-only. Convert requires the explicit choice flag and a new directory; the original is never overwritten. Restore requires a new filename. HOLD (exit 2) means outside scope or no positive-area overlap/partial group alpha requiring this correction; no candidate is written for a semantic HOLD. IO_ERROR (exit 1) reports filesystem issues; a newly created partially written directory may remain after an interrupted write.

## Exact model

Let G be an opacity-p group, with 0 < p < 1. Each child is fully opaque with an explicit RGB fill. At any point off the rectangle boundaries, let C be the last covering child color, or no color if no child covers the point. The isolated group's premultiplied source contribution is (pC,p) over covered points and (0,0) elsewhere. Repainting that same point once from a disjoint tile of C and fill-opacity p has exactly the same contribution. For a backdrop with premultiplied color B and alpha a, source-over yields pC+(1-p)B and p+(1-p)a. Later siblings are unchanged. No color values or alpha values are rounded by the converter.

The algorithm forms the Cartesian grid of child boundary coordinates, chooses the topmost child for every covered cell, merges adjacent same-color horizontal cells and compatible vertical bands, and leaves holes absent. It verifies disjointness and coverage/topmost RGB with a separate integer-cell map. It does not guarantee the fewest possible tiles. A single fill-only tile has no stroke or effects, so relocating group opacity into its fill opacity does not multiply overlapping contributions: tiles do not overlap in area. The group remains in its original stacking position, with group opacity removed and optional ID preserved.

This is an exact continuum, pointwise paint-equivalence proof away from zero-area boundaries under the specified sRGB/source-over model. Pixel antialiasing can depend on decomposition, subpixel viewport transforms, zoom, device and compositing implementation. Actual validation is at the fixed integer viewport, 1x and 2x only. Do not interpret the proof as arbitrary-scale, cross-renderer, color-management or editability equivalence.

## Scope / HOLD

- One ASCII SVG document, optional ordinary XML declaration, one default SVG namespace, integer width/height 1..512, optional identity viewBox, explicit color-interpolation="sRGB", optional SVG version 1.1/2.0. Source <=120,000 bytes.
- Exactly one direct g, 2..32 nonempty self-closing rect children. Group has only explicit numeric opacity and optional simple ID. Strict partial opacity, decimal literal with up to 12 fractional places, no clamping or rounding. At least one positive-area child overlap; boundary touching alone is HOLD.
- Root siblings may be ordinary opaque literal rectangles (up to 33 total direct root children including the group). All rectangle x/y/width/height are nonnegative integer positions and positive integer dimensions within the viewport, all explicit six-digit hex fill. No child IDs.
- No CSS, group opacity elsewhere, nested groups, transforms, gradients, strokes, child opacity, rounded corners, opacity percentages, non-sRGB color space, image/text/path, clipping/filter/mask/blend effects, external references, scripting, entities, DTD, extra namespace, comments or unknown attributes. Endpoint opacity 0 or 1 and nonoverlapping children need no fix and are held rather than changed.
- Generated group has at most 4,096 disjoint rectangles; group geometry is intentionally rewritten. Original separate child objects/editing semantics are retained only in the restore receipt. This is not content removal, redaction, sanitization, or a universal renderer compatibility promise.

The receipt contains the exact original group bytes including covered portions, source and candidate SHA-256, candidate span offset and size. Keep candidate and receipt unchanged. Restore checks all hashes, spans, source structure and exact forward replay. Hashes check consistency, not authorship or trust. Neither source nor receipt should be assumed to conceal artwork.

## Verification

See verification（配布ZIP内: docs/verification.md） and JSON. Independent source painter, scanline reference constructor, and exact premultiplied source-over oracle validate full integer-cell interior coverage, overlaps, transparent and opaque backdrop, later siblings, exact alpha including tiny/high decimals, source byte round-trip and HOLD cases.

Native tests render **normal converted candidates and separately authored normal scanline references only** through Qt 5.15.15 and Inkscape 1.4, comparing every RGBA byte at 1x and 2x. They also compare to independently calculated rounded premultiplied sample codes and report the actual quantization discrepancy separately. This is not equality across different renderers or arbitrary AA settings. The documented earlier discrepancy is distinct from the new normal test suite.

Optional verification with preinstalled Python, PyQt5/QtSvg, Inkscape and Pillow:

~~~
sh tests/verify_release.sh ../new-replay-directory
~~~

The converter requires none of the native dependencies. The tests regenerate original synthetic fixtures and do not send any original unsupported/held examples to native applications.

MIT; retained FlatBlendBerth MIT attribution for the adapted partition/guard/receipt structure. All included art is original static synthetic rectangles.
