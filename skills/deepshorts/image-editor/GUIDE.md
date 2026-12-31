---
name: image-editor
description: Layered pictures on a Deepshorts canvas (an Image Editor node) - covers, posters, thumbnails, quote cards and carousel slides built from photos, shapes and real text that stay editable, in any script including Hindi. Placing the node, building the picture with a script (studio_script), small text edits (doc_edit), looking at the picture's Draft whole, by layer or close up (node_look with looks), saving and rendering it to a PNG or JPEG. Read before making or changing one.
---

# Image Editor

In an installed copy: if a tool refuses something this guide says, see *When something is refused* in the Deepshorts skill.

An **Image Editor node** is a picture made of layers: photos, words, shapes and colour, each one editable by a person in the editor and by you. Use it when words must be exact, when a person will want to change them, or when the same layout comes again with new words. Use `generate_image` (see `image`) for the photos and cut-outs that go into it: without words in them. Read `canvas` first.

## Start one

Add the node to a group with nothing in it: `<image-editor name="cover" />` with `canvas_edit`, or `canvas.add("image-editor", { group, name: "cover" })` in a `studio_script`. It starts empty, 1080 by 1350; `canvas_view` gives its id.

One script can add the node and build the picture, or several covers at once. The photos in it are made first (`await run(photos)`: `canvas`, `references/studio-scripts.md`).

## The loop

| Step | Call |
|---|---|
| 1. Read | `doc_print({canvas, node})`: the picture as text, its problems, and `pictures`, the canvas's images it can use. Not needed for one your script adds |
| 2. Build | `studio_script({canvas, message, source, params?})`: the way to make a picture or change many things |
| 3. Look | `node_look({canvas, node})`: the picture's Draft as it is now, when you need to see it (a look costs a little) |
| 4. Fix | `doc_edit({canvas, node, message, edits})` for a word or a number, else a small `studio_script`. Look again |
| 5. Render | `run({canvas, target: ["n_…"]})`: the picture, as the next version (a PNG); read elsewhere as `@cover`. Until then it is Live, a Draft. Problems never block it |

Looks (`looks`, up to 4 on one sheet, 4 to 10 seconds): `whole`, `layer:title` (alone), `upto:title` (with all below it), `without:title`, `area:70,110,400,300` (a close crop, for small text: it comes at its real size, never larger). The finished file: `node_look` with `render: "rd_…"`; `node_read` with it gives its width and height.

A JPEG, or twice the size: `node_write({canvas, node, outputs: {image: {format: "jpeg", scale: 2}}})` sets the picture's format and scale, then run it. `version: 3` in the run renders an older version as it is.

## The picture

A picture is layers, drawn from the bottom up, in pixels from its top left. A layer's id (letters, numbers, hyphens) never changes. People change the same picture by hand between your changes.

Build with a **script**. Change a word or a number with a **text edit**. Each goes in whole or not at all.

## A script

```js
const image = await picture.open("n_f3v7c1rq");      // @cover, by its id
image.size(1080, 1350).background("#101820").colors({ accent: "#ffb23e" });
image.picture("photo", canvas.node("n_h7c2x9ed"), { focus: [0.5, 0.4], effects: { exposure: -0.4, warmth: 0.2 } });
image.fill("shade", image.kit.linear(180, [0.5, "#10182000"], [1, "#101820"]));
image.text("title", params.title ?? "Above the clouds", {
  box: [70, 110, 940], font: "Anton", size: 190, line: 1.05, upper: true, color: "@accent",
  shadow: { color: "#000", blur: 40, opacity: 0.5 },
});
const small = { font: "Inter Tight", weight: 600, size: 40, color: "#fff", shadow: true };
image.text("date", "18 and 19 January", { ...small, box: [70, 0, 940] }).below("title", 28);
image.text("days", "2 days", { ...small, box: [0, 0] });
image.text("meals", "Meals included", { ...small, box: [0, 0] });
image.row(["days", "meals"], { box: [70, 1200, 940] });
log(image.layer("title").box.h);
```

A new id goes on top; one that is there is changed and keeps what you don't name. Name a colour with `colors` before a paint uses it: `.colors({ pink: "#f46" }).background("@pink")`. A script makes at most 500 changes to pictures between two `await`s. In words, `\n` breaks a line.

**image:** `size` `width` `height` `background(paint)` `colors` `clear()` · `text(id, words, {…})` `picture(id, node, {…})` (the photo's node: a handle, or `canvas.node("n_…")`) `shape(id, kind, {…})` `fill(id, paint, {…})` `effects(id, { grain: 0.1 })` (changes all below it, so put what you add later under it) `group(id, ids)` · `layer(id)` `has(id)` `layers()` · `row(ids, { box, gap, align })` `column` `grid(ids, { columns, box, gap })`

**A layer:**
- `.set({…})` `.words("…")` `.effect(name, value)` `.noEffect(name)` `.shadow({…})` `.glow({…})` `.innerShadow({…})` `.innerGlow({…})` `.bevel({ size })` `.overlay(paint)` `.copy(newId)` `.hide()` `.show()` `.remove()` `.over(id)` `.under(id)` `.front()` `.back()`
- `.below(id, gap)` `.above` `.rightOf` `.leftOf` `.align("center", id or margin)` place it by where things are now: call them again after a change.
- `.crop([x, y, w, h])` (`null`: all of it) `.mask(part, { oval, feather, invert })` `.erase(part)` `.unmask()` `.part(newId, part)`; a part is `[x, y, w, h]` or a line `[[x, y], …]`, in the picture's pixels, where the layer shows now. A line drawn around someone cuts them out of a plain background.
- `.box` is where it shows, `{ x, y, w, h }`; `.settings` reads the rest.
- `.move(dx, dy)` `.scale(k)` `.turn(degrees)` (a group's layers go along) add up: run twice, they happen twice. To run a script again, set `box` and `rotate`.

**Settings** (`null` takes one off)
- Any: `box` `[x, y, width, height]` (none: the whole picture; it may run past the edges) `rotate` (degrees, around its middle) `opacity` `blend` (multiply, screen, overlay, soft-light, color…) `clip` (shows only on the layer right below; several in a row share it) `hidden` `locked` `name` `effects` `shadow` `{ color, blur, x, y, opacity, blend }` (it darkens what is under it: `blend: "normal"` for a bright one) `glow` `{ color, blur, opacity }` `innerShadow` `innerGlow` `bevel` `overlay`, or `styles` whole. A group takes them too
- Text: `font` (any Google Fonts family) `size` `weight` `italic` `stretch` (width of the letters in %, 50 to 200, on a font that comes in widths such as Archivo; the nearest of 50, 62.5, 75, 87.5, 112.5, 125, 150, 200) `color` `align` `valign` `upper` `curve` (the circle's radius in px: 350 bends gently, 100 tightly, minus the other way) `outlines` `[{ width, color }]`, `line` (1.1) and `spacing` (0.05) in parts of the size, `fit: true` to fill its box, `strike` (true, or a colour) to cross the words out. `valign: "middle"` centres words in a box with a height. Otherwise leave the height out, and the width too for one line. Words may be parts: `[{ text: "₹3,499 ", strike: true }, { text: "₹2,999", color: "@accent", size: 1.4 }]`.
- Picture: `fit` (cover, contain, fill) `focus` `[0.5, 0.5]` `zoom` `flip` `flipY` `radius` `outlines`. A cut-out's box holds its see-through edges too: look where it really ends.
- Fill: `fill`, its paint
- Shape: box, oval, polygon, star (`sides` `inner`), line, path (`d` `view: [24, 24]`); `fill` `stroke` `{ width, color, dash }` `radius`. A path is SVG `d` drawn in its `view` and stretched to the box, so an icon is one path, and a picture that asks for icons gets real ones: `image.shape("clock", "path", { box: [70, 900, 48, 48], view: [24, 24], d: "M12 6v6l4 2M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0", stroke: { width: 4, color: "@accent" } })`

**Paints:** a CSS colour, `"@accent"`, or from `const kit = image.kit`: `kit.linear(180, "#111", [0.6, "#f50"], "#fff")` (180 runs down), `kit.radial([0.5, 0.5], 0.7, …)` `kit.conic([0.5, 0.5], 0, …)` `kit.mesh([x, y, colour, reach], …)` `kit.pattern("dots", { size, color })`

**Effects:** `{ blur: 12 }` sets the first setting, `{ grain: { amount: 0.1, size: 2 } }` several, `false` takes it off; those you don't name stay. Sizes are px; `warp` (`{ wave: 0.012, waves: 5 }`) is in parts of the whole picture, not of the layer, so keep it tiny on words. `levels` `{ black, white, gamma }`, `curves` `{ rgb: [[0, 0], [1, 1]] }` (or `red`, `green`, `blue`), `color-grade` `{ shadows, shadowsAmount, midtones, midtonesAmount, highlights, highlightsAmount }`, `keep-color` `{ hue, width }`, `ribbed-glass` `{ width: 36, bend: 0.5, shape: "prism", angle: 0, soft: 0.1 }` (`shape` prism, lens or wave; `angle: 90` lays the ribs down; a `seed` other than 0 makes their widths uneven), `frosted-glass` `{ amount: 24, grain: 3, tint: "#fff", strength: 0.12, shine: 0.3 }` (`strength` is the tint's), `lens` `{ amount: 0.5, size: 0.8, center: [0.5, 0.5], fringe: 0 }` (`amount` bulges, below 0 it pinches; `size` is its width in parts of the layer's shorter side), `spin-blur` `{ amount: 20, middle: 100, fade: 200, center: [0.5, 0.5] }` (degrees; sharp for `middle` px round the centre, then `fade` px to full blur), `color-split` `{ amount: 8, direction: "angle", angle: 0 }` (red goes that way, blue the other; without `direction` they run out from the middle), `printed-dots` `{ size: 12, shape: "lines", angle: 45 }` (`shape` dots, squares, lines or rings; `grid` square or honeycomb; `soft` 0 to 1; its angle turns anticlockwise, the other effects' clockwise), `four-color-print` `{ size: 10, dots: "round", shift: 3 }` (`dots: "fine"` keeps small things sharp; `shift` px puts the inks out of line), `dither` `{ size: 4, pattern: "8x8", steps: 2, ink: "#111", paper: "#fff" }` (`pattern` 8x8, 4x4, 2x2 or random; `keep: true` keeps the picture's colours). An effects layer over one part only takes a mask, not a box: `image.effects("glass", { "ribbed-glass": 36 }).mask([0, 0, 540, 1350])`.
exposure contrast brightness clarity fade shadows-highlights levels curves glow rays vignette · saturation vibrance warmth grayscale tint two-colors color-wash color-grade keep-color one-hue hue invert posterize threshold · blur motion-blur zoom-blur spin-blur sharpen grain paper printed-dots four-color-print dither pixelate wear color-split perspective warp displace ribbed-glass frosted-glass lens

The answer: how many changes landed (`applied`), the problems in `diagnostics` (words cut off, too small, over other words; never words over a photo or a shape: look for those) and your log; or a refusal with its line. Where a layer shows: log its `.box`, or `doc_print`.

**A script a flavor or skill ships** (`skill_get` lists it in `files`) runs by name, its params checked and its defaults filled; read its header first (`skill_get` with `file`). A node param takes a node's id or name:

```text
studio_script({canvas, message: "The poster", script: "event-kit/scripts/poster.studio.js", params: {poster: "cover", photo: "mountain", title: "Above the clouds"}})
```

## Changing what is there

Name only what changes. `image.size()` moves nothing: place the layers again after it.

```js
const image = await picture.open("n_f3v7c1rq");
image.colors({ accent: "#00e08a" });
image.layer("title").words("Over the clouds").set({ size: 170 });
image.layer("date").below("title", 28);
image.layer("meals").copy("guide").words("Guide");
image.row(["days", "meals", "guide"], { box: [70, 1200, 940] });
```

Or edit its text. A tag is a layer, the top one first, with its effects, styles and masks inside:

```xml
<text id="title" box="70 110 940" font="Anton" size={170} color="@accent" line={1.05} upper visible="70 119 575 340 (read-only)">Over the clouds
  <style kind="shadow" color="#000" blur={40} opacity={0.5} />
</text>
```

```json
[
  { "old": "18 and 19 January", "new": "25 and 26 January" },
  { "old": "<effect kind=\"warmth\" amount={0.2} />", "new": "<effect kind=\"grayscale\" amount={1} />" }
]
```

Copy each `old` exactly, long enough to be in one place only. Take a layer's whole tag out to delete it (a line inside it is one effect, style or mask), move it to reorder. In words a line break is `<br/>`, and `<` is `&lt;`.

`doc_edit` also takes `ops`, the picture's own edits, each `{name, args}`: `layer.set {id, set: {…settings}}` changes one layer (`{ id: "title", set: { size: 120 } }`); the others are `layer.add` `layer.delete` `layer.copy` `layer.order` `layer.group` `layer.ungroup` `layer.move` `layer.scale` `layer.turn` `layer.crop` `layer.part` `layer.keep` `picture.set` `color.set` `color.delete` `mask.add` `mask.set` `mask.delete` `effect.add` `effect.set` `effect.order` `effect.delete`. A script or a text edit is usually simpler. `doc_print` with `layer` takes a layer's id or its name.

## CHANGED

What a person changed since you last read the picture is theirs. A script that would undo it (a setting, `clear()`, a removal, the order) is refused: "Asha changed Title's place just now." Leave that out, or read the picture again and keep what they did, unless you were asked to change it.

- `[STALE] Print the picture first (doc_print), then change it.` You haven't read it: print it.
- `[CHANGED] …` names who changed what. After three on the same thing, stop and ask.

## Look, then fix

The answer can't say whether it looks good. Look at the whole picture, then at phone size: what is read first, words that don't stand clear of the photo, anything covered, uneven gaps and edges. Fix it with a small change, then look again.

- One thing is read first: make it much bigger than the next, not a little.
- Two fonts at most, and two or three colours; name them with `colors` so they change in one place.
- Words on a photo need a calm place: the empty part of the photo, a `fill` that fades to a colour behind them, or a shadow.
- Keep one margin (70 of 1080 works) and line things up with it. The app's own buttons cover the bottom of a 9:16 cover: keep words out of the last fifth.
- Hindi: a Devanagari font (Baloo 2, Mukta, Rozha One, Tiro Devanagari Hindi), `line` 1.2 or more, no `spacing` and no `upper`.
