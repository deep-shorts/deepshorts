# Timeline scripts

Part of the `editor` skill: the timeline part of a `studio_script` (the tool itself, its waits and
its limits: `canvas`, `references/studio-scripts.md`). A script is the right tool for a first
assembly or a change across many scenes or clips; for a few changes, use `doc_edit`. What it does to
a timeline between two `await`s lands as **one change** (one revision, one Undo). Print a timeline that
is there already first (`doc_print`): the change stands on your read mark, and is refused `CHANGED`
when someone else changed the same thing since. One the script adds needs no print.

## Shape of a script

```js
const v = await editor.open("n_e4t7k2vb")          // @edit, by its id, as it is now
for (const [i, title] of params.titles.entries())
  v.op("clip.rename", { clipId: params.clips[i], name: title })
log("renamed", params.titles.length)
```

- Plain statements, no function around them. `await editor.open(node)` gives the timeline to change
  (a handle or an id; `const edit = canvas.add("timeline", { group: "Edit", name: "edit" })` adds
  one first). `v.op(name, args)` adds one operation, the same `{name, args}` as `doc_edit`'s `ops`.
  `v.select({ scene, type, track, at })` and `v.item(id)` find what's there.
- `params` is what you passed as `params`; `log(...)` lines come back in the answer. A script that
  only reads and logs changes nothing.
- **A script a flavor or skill ships** gets its timeline as a param
  (`params: {edit: "n_e4t7k2vb"}`): the `canvas` skill, `references/scripts.md`.
- At most 2,000 operations and 256 KB between two `await`s; on a timeline over 500 KB, 200 operations.
- A thrown error comes back with your line number; nothing since the last `await` lands.

## The canvas's nodes in a timeline

**A node goes in by its handle:** `canvas.node("n_…")`, or what `canvas.add` answered. Every clip made
from it follows the node: a newer version later shows in the edit. By name,
`canvas.find({ name: "scene_" })` lists the nodes whose name holds those letters; for one exact name:
`canvas.find({ name }).find((node) => node.name === name)`.

| Node | What its handle gives |
|---|---|
| Image, video, audio (a Library one placed with `library_use` too) | `durationMs`, `width`, `height`; a voice or a video with captions also `words`, as a Caption node's, so `captions: voice` lays its captions; a sound or video whose beats were found also `beats` (seconds from the start of its file), read on the timeline's clock with `v.beats(clip)` (below, "Cutting on the music's beats") |
| Image Editor node | placed as an image is: its newest render |
| Caption (a transcript) | `words`: `[{id, word, start, end}]` in **seconds** (`id` is the word's, what a link names) |
| JSON (a plan, a word list) | `content`, parsed |
| Motion graphic | a graphic for `scene.graphic(...)` (below) |
| Caption style (a Library caption style placed with `library_use`: a graphic node with role `caption`) | `v.captions({ style: v.choice('caption_style', canvas.node("n_s4y8k3wd")) })` draws the captions with it and follows the node; `v.captions({ style: "ds://library/li_…", inputs, text, keywords })` a Library one by its ref. Left out, Subtitle. Another style later: `v.op("caption.setGraphic", …)` (the skill, "Caption style graphics") |

- **Another timeline's render** is read from the open timeline's kit, by that timeline's id:
  `const cut = v.kit.node("n_c7t2k9vb").outputs.video` (each output by name). It is its newest ready
  render, placed as a video is, with `durationMs`, and its captions as `words` when its output asks for
  them (`captions: true`). A timeline can't play its own render.
- **To keep a version,** place its ref with its type:
  `v.media.insert({ type: "image", ref: "ds://node/n_k3f9qm2t@1" }, { at: 0, dur: 3000 })`.
- A picture or a video that isn't made yet can be placed, with a length. Anything else that isn't made
  is refused: `NODE_NOT_READY` where you place it, `@voice has no words yet: …` where you read its
  words or beats. `await run(node)` first.
- A JSON node over 256 KB isn't sent to a script (`Read @plan with node_read …`), and the words and
  beats of a canvas come to 2 MB at most, those of the nodes the script names by id first.

Cut a talking head by its words, then caption it:

```js
const raw = canvas.node("n_t5n7c3hb")               // @input_video
const said = canvas.node("n_d7q4h2yn")              // @transcript, the Caption node made from it
const v = await editor.open("n_e4t7k2vb")
const src = v.source(raw, { durationMs: raw.durationMs, transcript: said.words, captions: said })
v.scene(1).cut(src, v.words(0, 11, { expect: 'Stop treating' }))   // words 0 to 11, padded
v.scene(2).cut(src, v.words(12, 30, { expect: 'civil war' }))
v.captions({ style: v.choice('caption_style', canvas.node("n_s4y8k3wd")) })
log(v.words(0, 11).text)
```

`v.words(from, to, { expect })` takes word indices from the Caption node (`node_read` it first) and
refuses `WORDS_MISMATCH` when the words there aren't `expect`; `v.phrases(from, to)` splits a range at
its pauses.

## One scene per storyboard scene

A timeline has **one scene for each storyboard scene**, named after it (its `title`), cut where
its words start. A storyboard scene is one picture: shots and cuts are scenes of their own, a drawing
that fills up is one (the editor skill, "Scenes follow the picture"). Captions, music and sound
effects go on the main timeline's tracks, across the scenes. With a storyboard over the cut's
render's captions (`"words_from": "@cut.video.captions"`, the cut's output with `captions: true`),
its word ranges are the scenes (the cut rendered by itself):

```js
const v = await editor.open("n_e4t7k2vb")
const cut = v.kit.node("n_c7t2k9vb").outputs.video  // @cut, rendered: its captions are its words
const board = canvas.node("n_d3m8w2qa").content     // @storyboard: the plan, scene by scene
const src = v.source(cut, { durationMs: cut.durationMs, transcript: cut.words, captions: cut })
board.scenes.forEach((s, i) => {
  const scene = v.scene(i + 1)
  if (s.words) scene.cut(src, v.words(s.words.from, s.words.to))
  else scene.hold(s.duration * 1000)
  scene.named(s.title || 'Scene ' + s.id)
})
v.captions({ style: v.choice('caption_style', canvas.node("n_s4y8k3wd")) })
log(board.scenes.length, 'scenes')
```

### Scenes over a voice-over

A narrated video (a voice-over, no recording with a picture): the voice is sound, so no scene is
cut from it. Each scene is a `hold` from its first word to the next scene's first word (the
first from 0, the last to the voice's end), its visual full frame and silent, and the voice plays
whole on a Voice track. `source()` is still called, only so the captions know the words. The
voice carries its captions (`captions` on its recipe), so it gives its own `words`; an old
canvas's voice with a Caption node beside it takes that node as `said`:

```js
const voice = canvas.node("n_m5b2k8xc")             // @voice, an Audio node with captions
const said = voice                                  // its words: voice.words
const board = canvas.node("n_d3m8w2qa").content     // @storyboard: "words_from": "@voice.captions"
const named = (name) => canvas.find({ name }).find((node) => node.name === name)
const v = await editor.open("n_e4t7k2vb")
v.source(voice, { durationMs: voice.durationMs, transcript: said.words, captions: said })
const spoken = board.scenes.filter((s) => s.words)  // over a voice-over every scene has words
let at = 0
spoken.forEach((s, i) => {
  const next = spoken[i + 1]
  const end = next ? Math.round(said.words[next.words.from].start * 1000) : voice.durationMs
  const scene = v.scene(i + 1)
  scene.hold(end - at)
  scene.named(s.title || 'Scene ' + s.id)
  if (s.extra && s.extra.visual) scene.media(named(s.extra.visual), { slot: 'full', volume: 0 })
  at = end
})
v.media.insert(voice, { at: 0, dur: voice.durationMs, track: 'Voice', volume: 1 })
v.music(v.choice('music', canvas.node("n_m7u2s5ic")))   // the bed under the voice (0.15 by default), one pick for the video
v.captions({ style: v.choice('caption_style', canvas.node("n_s4y8k3wd")) })
log(board.scenes.length, 'scenes')
```

With no storyboard, name the word each scene starts at (read them with `node_read` on the voice);
the rest is the same:

```js
const starts = [0, 14, 31]                          // each scene's first word
const pictures = ["n_k3f9qm2t", "n_p4w8d2nh", "n_w6x3j8re"].map((id) => canvas.node(id))
starts.forEach((from, i) => {
  const at = i === 0 ? 0 : Math.round(said.words[from].start * 1000)
  const end = i + 1 < starts.length ? Math.round(said.words[starts[i + 1]].start * 1000) : voice.durationMs
  const scene = v.scene(i + 1)
  scene.hold(end - at)
  scene.media(pictures[i], { slot: 'full', volume: 0, effect: 'zoomIn' })
})
```

A graphic over a scene: `scene.graphic(graphic, { box?, slot?, layer?, words? })`.

```js
const card = canvas.node("n_j2r6v9pf")              // @title_card
const title = v.scene(1).graphic(card, { box: { x: 90, y: 300, width: 900, height: 360 }, layer: 'overlay' })
if (title.placed) title.item.inputs.set({ look: 'pop' })    // its inputs; its layers' words: set={{ … }} in doc_edit
```

- For the whole scene, full frame, unless `box` (in the canvas's pixels) or `slot` says where.
  `layer: 'overlay'` puts it over the pictures. One for a whole scene.
- **Several in one scene, a row each** (the components of a drawn picture): make the scene, then
  `v.media.insert(spoon, { at, dur, track: 'Metal spoon', box })` for each (`spoon` the graphic node's
  handle), `at` in ms on the timeline. `track` names its row; the first one inserted is on top. It answers the clip's handle:
  `.inputs.set({…})`, and `v.op('code.setOverride', { clipId: placed.item.clipId, elementId: 'Label',
  patch: { text: 'wood' } })`.
- `words: v.words(12, 18)` plays it while they're said, only in a scene **cut** from a source: on a
  `hold` (a voice-over's scene) it's refused. There, place it with `doc_edit` at the words' times.

`scene.media(…, { effect: 'zoomIn' })` pushes a still in slowly; a clip longer than its scene is
trimmed, a shorter one slowed (not below 0.25×).

- `scene.named(title)` names a scene once `.cut()` or `.hold()` has made it. Renaming one later:
  `{name: "clip.rename", args: {clipId: "<the scene's id>", name: "Hook"}}` (a scene's id stands
  for its clip), or `name="Hook"` on its `<scene>` line in the text.
- A scene with a `duration` and no words (a title card, a cutaway) is a `.hold(ms)`; put what it
  shows on its own tracks (`scene.graphic(...)`, `scene.media(...)`).

## Cutting on the music's beats

When the music leads the video, a script cuts on the song's beats (getting them: `music`, "A
track's beats"; planning in bars and the rules: `music-and-sound`, "When the music leads").
`v.beats(clip)` answers where the beats of the song a clip plays fall on the timeline, in ms,
through the clip's start, trim and speed. The order is fixed: **the song goes on the timeline
first, then `v.beats`, then the cuts.** `v.music()` can't come first (it needs the picture), so
place the song with `v.music.insert`:

```js
const song = canvas.node("n_m7u2s5ic")                 // @music
const v = await editor.open("n_e4t7k2vb")
const bed = v.music.insert(song, { at: 0, dur: song.durationMs, volume: 0.4 })   // 1. the song
const m = v.beats(bed)                                 // 2. its beats on the timeline
if (!m) throw new Error('No steady beat under this clip')   // the timeline stays as it was
const shots = ["n_k3f9qm2t", "n_p4w8d2nh", "n_w6x3j8re"]
let at = 0
shots.forEach((id, i) => {                             // 3. the cuts: a new shot every second bar
  const scene = v.scene(i + 1)
  scene.hold(m.bar(2 * i + 2) - at)
  scene.media(canvas.node(id), { slot: 'full' })
  at = scene.endMs
})
v.op('item.trim', { itemId: bed.id, edge: 'end', atMs: at })   // 4. the song ends with the last shot
bed.animate('audio.volume', [{ at: at - 1000, value: 0.4 }, { at, value: 0 }])   // and fades out
log(m.bpm, m.perBar, m.bars)
```

| `v.beats(clip)` gives | Is |
|---|---|
| `beats`, `bars`, `hits` | Every beat, the start of every bar and the strongest moments inside the clip: lists of ms on the timeline |
| `beat(n)`, `bar(n)` | One of them by its number, from 0. Past the last is refused: "That music has 16 beats in the timeline: beat(40) isn't one. n is a whole number from 0." |
| `near(ms)` | The beat closest to a time |
| `parts` | The song's stretches inside the clip, `{from, to, energy}`, energy `quiet`, `middle` or `full` |
| `bpm`, `perBar` | The tempo as it plays (the file's, times the clip's speed) and the beats in a bar |

- **`v.beats` can be `null`: check it.** The song has no steady beat under that clip, or its
  beats were never found (`node_read` on the song says which, in `outputs.beats`). With no steady beat, cut on the
  song's sections and jumps instead: `song.beats.sound.sections` (`{from, to, level}`) and
  `.sound.jumps` (older beats have no `sound`: read `parts` and `hits`). `.sound.curve` is its loudness a second (`curve[i]` is second i to i + 1; 1 is its loud level).
  They are in **seconds from the start of the file**, so on a clip placed at 0 with
  no trim a section's `from` is `from * 1000` ms. Never make up beat times from a tempo.
- **A song's intro often has no steady beat** (one track has none for its first 30 s): `v.beats`
  counts only inside the song's `steady` stretches, so check `steady` and `firstBars` before you pick
  the trim, and start the clip inside a steady stretch when the cuts follow the beat.
- **The clip** is what `v.music.insert()` or `v.music()` answered, or a song already on the
  timeline, `v.select({ track: 'Music' })`.
- **Start later in the song** (at its full part, past a long intro) with `trim`, the ms of the file
  to leave out: `v.music.insert(song, { at: 0, dur: song.durationMs - from, trim: from, volume: 0.4 })`.
  Take `from` from `firstBars` or a part's `from` in the song's map, times 1000. `v.beats` counts
  from there, so `bar(0)` is the first bar that plays. `v.music.insert` also takes `rate` (speed).
- **Count each cut from a beat's own time**, as `m.bar(n) - at` does above: a scene ends on a
  whole frame, and lengths added up one after another drift off the music.
- **Cuts stay where the script put them.** After another song ("swap the music"), or a new trim or
  speed of this one, build the edit again on a fresh timeline (the skill, "A script makes scenes once"). A
  graphic that reads the beats or the sound follows by itself (`graphics-code`, "Moving on the music's
  beats" and "Moving with the sound").
- **A graphic clip follows the graphic's newest version, but keeps the input values it was placed
  with.** A change to a graphic's code is a draft until the graphic is rendered (`run` with
  `only: "video"`); the timeline plays it from then. Its inputs were copied onto the clip when it was
  placed: after renaming, adding or dropping an input, set the clip's again
  (`placed.item.inputs.set({…})` on what `scene.graphic` answered).
- **You can't hear the result: check it by its numbers and its frames.** Log `m.bars` and compare
  them with the scene starts `doc_print` shows (each within a frame of a bar). In a render, look
  at the frames just before and after a cut, `node_look` with `atMs` (`canvas`, "Finding and
  looking"): the picture changes between them. A time inside a frame answers the next frame, so
  ask about 50 ms either side of the cut.

## After it lands

Read the answer's `diagnostics` (the timeline's problems) and fix each error, then `doc_print` the parts
you changed. `applied` says how many changes the timeline took ("@edit: 12 changes").
