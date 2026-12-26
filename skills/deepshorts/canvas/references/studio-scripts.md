# studio_script, in full

Part of the `canvas` skill. One script that works on the canvas, its timelines and its Image
Editor pictures together: it adds nodes, gives them content or a file, starts runs, opens a
timeline it has just added and places pictures that aren't made yet.

```text
studio_script({canvas, source | script, params?, message?, rev?, confirm?, check?})
→ {state: "done", applied: [...], runs?: ["rn_…"], run?: {...}, diagnostics?: [...], log?: [...], returned?: …}
```

| You have | Use |
|---|---|
| Work that crosses documents: nodes and the timeline that plays them, content and a run together | `studio_script` |
| Many nodes, nothing inside a timeline or a picture | `canvas_script` (`references/scripts.md`) or this |
| Many clips of one timeline, or one picture | `doc_script` (`editor`, `image-editor`) |
| One or two changes | `canvas_edit`, `node_write`, `doc_edit` |

## A reel in one call

```js
// Five pictures, three seconds each, on a new timeline.
const reel = canvas.addStage("Reel");
const pictures = canvas.addGroup("Pictures", { stage: reel });
const shots = params.prompts.map((prompt, i) =>
  canvas.add("image", { group: pictures, name: `shot_${i + 1}`, recipe: {
    tool: "generate_image", model: "gemini-3-pro-image", prompt, settings: { aspect_ratio: "9:16" } } }));
const edit = canvas.add("timeline", { stage: reel, name: "reel" });
run(shots);                                   // starts them; the script goes on

const v = await editor.open(edit);            // the nodes and the run land here
shots.forEach((shot, i) => v.media.insert(shot, { at: i * 3000, dur: 3000 }));   // milliseconds
return { edit, shots };                       // a node comes back as its id
```

The clips are there at once and show their pictures as each is made. Until then the answer's
`diagnostics` say so (`CLIP_NODE_NOT_MADE`): nothing to fix. Render the timeline when they are Ready.

## What a script has

The source is the body of an async function: plain statements, `await` and `return` at the top level.

| Name | What it is |
|---|---|
| `canvas` | The canvas, as in `canvas_script` (`references/scripts.md`), with content, files and lengths (below) |
| `await editor.open(node)` | A timeline: what `video.open()` gives in a `doc_script` (`editor`, `references/scripts.md`). Its kit is `v.kit` |
| `await picture.open(node)` | An Image Editor picture: the `image` of a `doc_script` (`image-editor`). Its kit is `image.kit` |
| `run(targets, {only?, fresh?})` | Starts work, with the changes above it. `only` names one part or output, as the `run` tool's (`"captions"`, `"video"`). Don't await it |
| `params`, `log(...)` | What you passed; lines that come back in `log` |

- **Name a node by its handle**, everywhere: `v.media.insert(shot, …)`; from an id,
  `image.picture("photo", canvas.node("n_h7c2x9ed"), …)`. `run`, `editor.open` and `picture.open` take an
  id too. There is no `kit.node("name")` to look up first.
- **Content:** `canvas.add("text", { group, name, content })` (a text, JSON or Caption node; an object
  for JSON). `node.write(content)` makes the next version of one that is there.
- **A file:** `canvas.add("image", { group, name, from: { library: "li_…" } })`, or `from: { upload: "up_…" }`,
  or `from: { url: "https://…" }`: one of them.
- **What is made, read from its handle:** `node.durationMs`, `node.width`, `node.height`, `node.words`,
  `node.beats`, `node.content`. Words or beats that aren't there yet are refused, saying so.
- Not there: `fetch`, timers, `Promise.race`, `Promise.any`.

```js
// A text, and a cover with real words over a picture that is made.
canvas.add("text", { group: "Visuals", name: "caption", content: "Two tides a day, and why." });
const cover = canvas.add("image-editor", { group: "Visuals", name: "tides_cover" });
const image = await picture.open(cover);
image.size(1080, 1350).background("#101820");
image.picture("photo", canvas.node(params.photo), { focus: [0.5, 0.4] });
image.fill("shade", image.kit.linear(180, [0.5, "#10182000"], [1, "#101820"]));
image.text("title", params.title, { box: [70, 110, 940], font: "Anton", size: 190, color: "#fff" });
return cover;
```

```js
// A timeline that is there already (doc_print it first): one more picture, over its first three seconds.
const v = await editor.open(params.edit);          // its id
const beach = canvas.add("image", { group: "Visuals", name: "beach", recipe: {
  tool: "generate_image", model: "gemini-3-pro-image", prompt: "The beach, empty", settings: { aspect_ratio: "9:16" } } });
run(beach);
v.media.insert(beach, { at: 0, dur: 3000 });
```

A voice's length isn't known until it is made, so a voice under pictures takes two scripts:

```js
// Script one: the words, and the voice that says them, with its captions.
const words = canvas.add("text", { group: "Visuals", name: "words",
  content: "The Moon pulls the sea. It comes in twice a day, and twice it goes out." });
const voice = canvas.add("audio", { group: "Visuals", name: "voice", recipe: {
  tool: "generate_speech", model: "eleven_v4", settings: { language: "en",
    voices: [{ voice_id: "FZkK3TvQ0pjyDmT8fzIW", text: `{@${words.id}}` }] },
  captions: { model: "scribe_v3", language: "en" } } });
run(voice);                                  // makes the voice only: the text has its words already
return { voice };
```

```js
// Script two, once that run is done: the pictures over the voice, and its captions.
const voice = canvas.node(params.voice);     // the id script one returned
const v = await editor.open(canvas.add("timeline", { group: "Visuals", name: "tides" }));
v.source(voice, { durationMs: voice.durationMs, transcript: voice.words, captions: voice });
v.scene(1).hold(voice.durationMs);
const each = Math.floor(voice.durationMs / params.shots.length);
params.shots.forEach((shot, i) => v.media.insert(canvas.node(shot), { at: i * each, dur: each }));
v.media.insert(voice, { at: 0, dur: voice.durationMs, track: "Voice", volume: 1 });
v.captions({ style: params.style });         // a caption style's ds://library/ ref; left out, Subtitle
```

## What to know

1. **Everything lands at every `await`, and at the end.** Up to there, all of it is checked first, then
   lands: the canvas and its runs, new content, then each timeline and picture.
2. **A picture or a video can be placed before it is made**, with a length (`dur`). A voice or a song
   can't: its length isn't known. Run it, wait for it (`run_status`), then place it in a second script.
   An Image Editor picture takes only pictures that are made.
3. **After an `await` handles read the canvas as it is then.** A node someone deleted is refused where
   it is used.
4. **A timeline or a picture the script didn't add is read first** (`doc_print`), as before a `doc_edit`.
5. **Waiting for a run isn't there yet.** Leave out `await` and the run starts. What needs the result
   goes in the next script.
6. **Try it first with `check: true`** when it costs or is long: it runs up to the first `await`, changes
   nothing, and answers what it would do with the `estimate` of its runs. It refuses what the script
   would be refused for, but for a file it brings in, the person's OK and the credits left.
7. **`message`** names the change in the canvas's and each document's history ("Lay out the reel";
   a second change to the same one, "Lay out the reel, step 2").
8. **`confirm: true`** holds for as long as nothing of the script has landed (opening a timeline lands
   nothing by itself). Once something has, a run that needs the person's OK stops the script: put
   such a run with the first changes.

## When it stops

Refused before anything landed, it is an error like any other and nothing changed: fix it, send it
again. Refused after a part landed, the answer is `state: "failed"`:

```text
{state: "failed", error: {code: "CHANGED", message: "Asha changed … just now. Not landed: @reel (5 changes).", line: 12},
 landed: ["The canvas: 7 changes, 1 run started."], runs: ["rn_q7m2c9xe"], …}
```

**Don't send the whole script again**: what `landed` lists is there. Write a script for the rest, with
the nodes by their ids (`canvas_view`).

| It says | Do |
|---|---|
| `[STALE] Read the canvas first.` | `canvas_view`, then send it again |
| `[STALE] Line 2: editor.open: Print the timeline first (doc_print), then edit it.` | `doc_print` that node, then send it again |
| `[CHANGED] …` | Someone changed the same thing. Read it again, keep what they did unless asked not to |
| `[INVALID] Line 7: editor.open: await it, like "const v = await editor.open(edit)".` | Add the `await` |
| `[INVALID] The script ended while it was still waiting: await every step.` | Await every `async` part |
| `[INVALID] Line 9: run: Waiting for a run isn't available yet: …` | The run has started: don't start it again. Leave out the `await` next time; what comes after goes in a new script |
| `NODE_NOT_READY: 'voice' has no ready version yet …` | A sound is placed once it is made: wait for its run |
| `@late isn't made yet, and a picture is put in by its size: wait for it first.` | The same, for an Image Editor picture |
| `[NEEDS_CONFIRM] …` | Ask the person. Nothing landed: send it again with `confirm: true`. A part landed (`state: "failed"`): a new script for the rest, with `confirm: true` |
| `[INSUFFICIENT_CREDITS] …` | Tell the person |
| `[LIMIT] …` | Split it |

**Limits:** 10 seconds of the script's own time, 2 minutes with landing its changes, and 100 awaits a
call. Between two awaits: 200 changes to
the canvas, 10 runs, 2,000 edits to timelines, 500 to pictures. 16 KB returned, 50 lines printed.

## Scripts a flavor or skill ships

`*.studio.js` in a flavor's or skill's `scripts/` runs by name, its params checked and its defaults
filled as `canvas_script`'s (`references/scripts.md`):
`studio_script({canvas, script: "tide-reel/scripts/reel.studio.js", params: {prompts: ["A low tide"]}})`.
