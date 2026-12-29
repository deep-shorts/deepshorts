# studio_script, in full

Part of the `canvas` skill. The one script tool, for the canvas, its timelines and its Image
Editor pictures, alone or together: it adds and changes nodes, gives them content or a file, starts
runs and waits for them, edits a timeline (one it has just added too), stops for you to look at what
was made, and asks the person through a form. One script can make a whole reel.

Scripts run inside Deepshorts in an isolated process. Use the Studio SDK for the selected
canvas. Scripts cannot directly read local files or environment variables, make network
requests or launch other programs. The server checks SDK operations, permissions and
spending limits. If a later step fails, earlier edits can remain. Read `applied` before retrying.

```text
studio_script({canvas, source | script, params?, message?, budget?, skipReviews?, rev?, confirm?, check?})
→ {script: "sr_…", state: "done", applied: [...], runs?: ["rn_…"], run?: {...}, diagnostics?: [...], log?: [...], returned?: …}

studio_script({canvas, resume: "sr_…", answer?, budget?, hold?, confirm?})      // go on with one that stopped for you
```

| You have | Use |
|---|---|
| Many changes at once: nodes, the clips of a timeline, the layers of a picture | `studio_script` |
| Work that crosses them: nodes and the timeline that plays them, content and a run together | One `studio_script` |
| Work with a wait in it: a voice to make before the edit, pictures to look at, a question for the person | One `studio_script` |
| Facts to work out from many nodes or clips | A `studio_script` that only reads (`log`, `return`): it changes nothing |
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

## The whole reel in one script

```js
// Words, your look; voice and pictures, your look; then the edit.
const reel = canvas.addStage("Tides reel");
const assets = canvas.addGroup("Assets", { stage: reel });
const words = canvas.add("text", { group: assets, name: "words", content: params.words });
await review(words, "A strong first line, short sentences, every fact right", { name: "words" });

const voice = canvas.add("audio", { group: assets, name: "voice", recipe: {
  tool: "generate_speech", model: "eleven_v4", settings: { language: "en",
    voices: [{ voice_id: "FZkK3TvQ0pjyDmT8fzIW", text: `{@${words.id}}` }] },
  captions: { model: "scribe_v3", language: "en" } } });
const pictures = params.prompts.map((prompt, i) =>
  canvas.add("image", { group: assets, name: `picture_${i + 1}`, recipe: {
    tool: "generate_image", model: "gemini-3-pro-image", prompt, settings: { aspect_ratio: "9:16" } } }));
await run([voice, ...pictures]);              // goes on by itself once they are made
await review([voice, ...pictures], "Every word clear; one look across the pictures", { name: "assets" });

const edit = canvas.add("timeline", { stage: reel, name: "tides_edit" });
const v = await editor.open(edit);
// Only so the captions know its words: no scene is cut from a voice, it plays on its own track below.
v.source(voice, { durationMs: voice.durationMs, transcript: voice.words, captions: voice });
v.scene(1).hold(voice.durationMs);
const each = Math.floor(voice.durationMs / pictures.length);
pictures.forEach((picture, i) => v.media.insert(picture, { at: i * each, dur: each }));
v.media.insert(voice, { at: 0, dur: voice.durationMs, track: "Voice", volume: 1 });
v.captions({ style: params.style });          // a caption style's ds://library/ ref; left out, Subtitle
return { edit };
```

Sent with `budget`, it answers three times: at the first review, at the second, and when it is done.
You read what it shows you, fix what isn't good, and call it with `resume`.

## What a script has

The source is the body of an async function: plain statements, `await` and `return` at the top level.

| Name | What it is |
|---|---|
| `canvas` | The canvas: find, add, change, link, move and delete nodes, groups and stages (`references/scripts.md`), with content, files and lengths (below) |
| `await editor.open(node)` | A timeline: scenes, clips, words, captions, music (`editor`, `references/scripts.md`). Its kit is `v.kit` |
| `await picture.open(node)` | An Image Editor picture: its layers and effects (`image-editor`). Its kit is `image.kit` |
| `run(targets, {only?, fresh?})` | Starts work, with the changes above it. `only` names one part or output, as the `run` tool's (`"captions"`, `"video"`). `await run(…)` also waits until it is made |
| `await ready(nodes)` | Waits for nodes that are being made already, whoever started them |
| `await review(nodes, note, {name?})` | Stops for you to look (below) |
| `canvas.addForm(name, fields, {group \| stage})`, `await ask(form)` | Asks the person (below) |
| `params`, `log(...)` | What you passed; lines that come back in `log` |

- **Name a node by its handle**, everywhere: `v.media.insert(shot, …)`; from an id,
  `image.picture("photo", canvas.node("n_h7c2x9ed"), …)`. `run`, `editor.open` and `picture.open` take an
  id too. By name: `canvas.find({ name: "scene_" })`, a list of the nodes whose name holds those letters.
- **Content:** `canvas.add("text", { group, name, content })` (a text, JSON or Caption node; an object
  for JSON). `node.write(content)` makes the next version of one that is there.
- **A file:** `canvas.add("image", { group, name, from: { library: "li_…" } })`, or `from: { upload: "up_…" }`,
  or `from: { url: "https://…" }`: one of them.
- **A Library voice is a node first**, linked by its id, with no `model`: `const narrator = canvas.add("audio",
  { group, name: "narrator", from: { library: "li_…" } })`, then `voices: [{ voice_id: "@" + narrator.id, text }]`.
  A `ds://library/…` link isn't taken as a voice; a provider's own voice id needs a `model`.
- **What is made, read from its handle:** `node.durationMs`, `node.width`, `node.height`, `node.words`,
  `node.beats`, `node.content`. Words or beats that aren't there yet are refused, saying so.
- **Side by side:** `await Promise.all([run(voice), run(pictures)])`, or async functions of your own.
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

## Waiting for work

`await run(voice)` waits until the voice is made; below it, `voice.durationMs` and `voice.words` are
there. A script that waits holds nothing: your call answers, and the script goes on by itself.

```js
// A voice, then the pictures cut to its length.
const words = canvas.add("text", { group: "Visuals", name: "tides_words",
  content: "The Moon pulls the sea. It comes in twice a day, and twice it goes out." });
const voice = canvas.add("audio", { group: "Visuals", name: "tides_voice", recipe: {
  tool: "generate_speech", model: "eleven_v4", settings: { language: "en",
    voices: [{ voice_id: "FZkK3TvQ0pjyDmT8fzIW", text: `{@${words.id}}` }] },
  captions: { model: "scribe_v3", language: "en" } } });
await run(voice);                              // makes the voice only: the text has its words already

const v = await editor.open(canvas.add("timeline", { group: "Visuals", name: "tides" }));
v.source(voice, { durationMs: voice.durationMs, transcript: voice.words, captions: voice });
v.scene(1).hold(voice.durationMs);
const each = Math.floor(voice.durationMs / params.shots.length);
params.shots.forEach((shot, i) => v.media.insert(canvas.node(shot), { at: i * each, dur: each }));
v.media.insert(voice, { at: 0, dur: voice.durationMs, track: "Voice", volume: 1 });
v.captions({ style: params.style });
```

- **Work that fails throws** (`RUN_FAILED`, naming the node). `try { await run(shot); } catch (error) { … }`
  lets the script do something else; uncaught, it ends `failed`.
- **Don't wait for what you only place.** A picture goes on a timeline before it is made: `run(shots)`
  without `await`.
- **The script is run again from its first line to go on**, on the answers it had before. Nothing lands
  or is charged twice. Decide things from `params`, the canvas and what an `await` gave you.

## The budget

**`budget` is the most credits all the script's runs together may cost.** A script that waits for a run
needs one; without it the script is refused before that run starts, with what the run is expected to
cost. Set it a little over that. When the person named a limit, it is theirs. `check: true` gives the
expected cost up to the first `await`, changing nothing. The answers say what is `spent`.

**A new script's budget starts afresh:** what an earlier script spent isn't counted. When you write a
script for the rest of a job, take what was `spent` off the person's limit yourself.

## When it stops for you

Your call ends as soon as the script needs you or the person, or is over. Look at `state`; `next` says
what to do about it, and `log` what the script has printed so far:

| `state` | What to do |
|---|---|
| `waiting`, `running` | Nothing: it goes on by itself. Never send the script again. Wait as below |
| `review` | Look at each node in `reviews` (`node_look`, `node_read`) for what its `note` asks. Fix what isn't good with the usual tools, then `resume` |
| `needs input` | Give the person the link in `forms`, or show the form with `node_ask`. It goes on by itself once they send it: don't `resume` |
| `on hold` | Read `hold` (below), then `resume` |
| `done` | Read `returned` and `diagnostics`. After `check: true` it means only that the check passed: nothing ran and nothing landed |
| `failed` | What `landed` lists is there. Write a script for the rest |
| `stopped` | `error` says why: somebody stopped it (`STOPPED`), nobody answered it for 7 days (`LIMIT`), whoever started it has no access any more (`FORBIDDEN`), or the canvas was deleted (`NOT_FOUND`). What `landed` lists stays |

**Waiting for it.** If your client shows the call as a task, wait for the task: don't poll as well. You
may then never see `waiting`: the call comes back at the first review, with the work before it made. If not,
wait `checkAfterSeconds`, then `run_status({canvas, run: "sr_…"})`; `run_wait` with the same id only if you
can't wait. Each answers as `studio_script` does. `run_cancel` with the id stops the script and what it is
making. `canvas_view` lists the scripts of the canvas that haven't ended, so you can take over one that
another agent left.

### A review

```js
// Two covers; you choose, and the script goes on with yours.
const covers = ["bold", "quiet"].map((name) =>
  canvas.add("text", { group: "Visuals", name: `title_${name}`, content: `Two tides a day (${name})` }));
const { pick, note } = await review(covers, "The one that says it in one look", { name: "title" });
canvas.add("text", { group: "Visuals", name: "title", content: (pick ?? covers[0]).content });
return note;
```

- **Nothing below a review is done before you `resume`.** Work started above it goes on: put what must
  wait for your look below it.
- **`resume` approves the versions `reviews` shows you.** A node that isn't Ready can't be approved.
- **To change something, just change it** (`node_write`, `run`) and wait until it is Ready. The script
  reads the nodes as they are then. When a node has changed since the review was shown, by you or by
  anyone, the first `resume` is refused `[STALE]` with the review as it is now: look at that, then
  `resume` again.
- **`answer: {pick: "n_…", note: "…"}`** with `resume` is what `await review(…)` gives the script: `pick`
  as a node, or `null`.
- **Should the person decide?** Follow what they said, then what the flavor says. If it is theirs, show
  them the nodes and `resume` after their answer.
- **`changed: true`** on a review: someone changed what you had approved, and the next step reads it.
  Nothing of that step was done. Look, then `resume`.
- **If the plan was wrong,** stop the script with `run_cancel` and write a new one for the rest.
- **`skipReviews: true`** (or a list of names) passes them without stopping. Only when the person wants no
  stops.

### A question for the person

```js
// The person answers on the canvas; the script goes on when they press Send.
const form = canvas.addForm("from_you", {
  tone: { title: "Tone", choices: ["calm", "bold"], required: true },
  extra: { title: "Anything to add?" },
}, { group: "Visuals" });
const answers = await ask(form);
canvas.add("text", { group: "Visuals", name: "brief", content: `Tone: ${answers.tone}` });
```

- **A field:** `title`, `type` (`text` when left out, `number`, `boolean`, `image`, `video`, `audio`),
  `required`, `choices` (words to choose from), `ratio` for an image or a video (`"9:16"`), `maxSeconds` for a
  video or an audio.
- **An answered file is a node:** `v.media.insert(answers.take, { at: 0, dur: 5000 })`.
- **A flavor's own form** is asked the same way: `await ask(canvas.node(params.inputs))`. One that is
  answered already passes at once.
- **Ask once, for everything,** near the start. Never ask for what you can find out.

### On hold

What `hold.message` is about hasn't started. `hold.why` says what it needs:

| `why` | Do |
|---|---|
| `budget` | `resume` with a higher `budget`, if the work is worth it. When the limit was the person's, ask them first |
| `consent` | Ask the person what `hold.message` asks. After their yes: `resume` with `confirm: true` and `hold: hold.id`. It covers that step only |
| `credits` | Leave the script on hold. Follow “Out of credits” in the main skill. Only resume when credits are available and the person asks to continue |

A script waits 7 days for you or the person, then it stops.

## What to know

1. **Everything lands at every `await`, and at the end.** Up to there, all of it is checked first, then
   lands: the canvas and its runs, new content, then each timeline and picture. A run that renders goes
   last, so `await run(edit)` right after your edits renders them: no `await` is needed in between.
2. **A picture or a video can be placed before it is made**, with a length (`dur`). A voice or a song
   can't: its length isn't known, so `await run(voice)` first. An Image Editor picture takes only
   pictures that are made: `await` those too.
3. **After an `await` handles read the canvas as it is then.** A node someone deleted is refused where
   it is used. What someone else changed since the script began stays theirs: when the script changes the
   same field or content, that step doesn't land and the script ends `failed` (`CHANGED`).
4. **A timeline or a picture the script didn't add is read first** (`doc_print`), as before a `doc_edit`.
5. **`await run(…)` only when what follows needs what it makes.** Everything else can be placed at once,
   and the script is over sooner.
6. **Try it first with `check: true`** when it costs or is long: it runs up to the first `await`
   (`editor.open` and `picture.open` too), changes nothing, and answers `done` with what it would do
   (`applied`), the `estimate` of its runs, and no `script`: send it again without `check` to run it. It
   refuses what the script would be refused for, but for a file it brings in, the person's OK and the credits left.
7. **`message`** names the change in the canvas's and each document's history ("Lay out the reel";
   a second change to the same one, "Lay out the reel, step 2").
8. **`confirm: true`** holds for as long as nothing of the script has landed and it hasn't waited.
   After that, what needs the person's OK puts the script on hold.
9. **At most three unfinished scripts on one canvas** (`LIMIT` names them): wait for one, or stop it. It
   holds up only a script that can wait (`await run`, `ready`, `review`, `ask`). One without a wait
   isn't counted.

## When it is refused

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
| `[INVALID] … needs a budget …` | Send it again with `budget` |
| `[RUN_FAILED] … @voice failed: …` | Fix what it names. What landed is there: a new script for the rest |
| `[NOT_REPEATABLE] The script didn't repeat the same way.` | It decided something from what isn't the same each time. A new script for the rest |
| `@voice has nothing made yet: run it first …` | A sound, or a picture in an Image Editor node, is used once it is made: `await run(voice)` first |
| `@voice is still being made: wait for it first …` | `await ready(voice)` |
| `[NEEDS_CONFIRM] …` | Ask the person, then send it again with `confirm: true`. Nothing landed |
| `[INSUFFICIENT_CREDITS] …` | Stop and follow “Out of credits” in the main skill |
| `[LIMIT] …` | Split it |

**Limits:** 10 seconds of the script's own time, 2 minutes with landing its changes, and 100 awaits a
script. Between two awaits: 200 changes to
the canvas, 10 runs, 2,000 edits to timelines, 500 to pictures. 16 KB returned, 50 lines printed.
At most 30 of the awaits wait for work, a review or an answer, and the work each waits for may take a day.
"This script has too much behind it to go on": all it did before is gone over each time it goes on, and
that took too long. Write a new script for the rest.

## Scripts a flavor or skill ships

`*.studio.js` in a flavor's or skill's `scripts/` runs by name, its params checked and its defaults
filled: `studio_script({canvas, script: "tide-reel/scripts/reel.studio.js", params: {prompts: ["A low tide"]}})`.
More: `references/scripts.md`, "Scripts a flavor or skill ships".
