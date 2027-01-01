# Deepshorts MCP tools

The 50 tools of the Deepshorts MCP server, for people who connect it and for directory reviewers.

## Connect

| | |
|---|---|
| Server | `https://mcp.deepshorts.ai/mcp`, streamable HTTP, production |
| Sign-in | OAuth 2.1 with PKCE, in the browser, with Google or email. Clients register themselves, or use a client ID metadata document |
| What a person grants | They choose which workspaces the app can use. There is no read-only choice at sign-in, so clients should use each tool's read or write label |
| Tokens | An access token lasts one hour, a refresh token 30 days. A person can disconnect the app in Settings › MCP |
| Account | A Deepshorts account, 18 or older. Making videos needs a plan or credits: [pricing](https://deepshorts.ai/pricing/) |

## Read, write and sensitive write

- **Read** (27): changes nothing in the workspace.
- **Write** (17): changes the person's own work. Node versions are kept, so an earlier one can be brought back.
- **Sensitive write** (6): can spend the workspace's credits. A client should ask the person each time.

**Credits:** the sensitive writes spend them, and so do `web_search` and `web_scrape`. The tools never take a payment and never buy credits. `estimate` gives the cost first, for free.

**Posting:** no tool sends or schedules a post to a social account. The assistant can prepare one as a draft; a person sends it in Deepshorts.

## The tools

Inputs in **bold** are required. Each tool's full input and output schema comes with `tools/list`.

### Canvases

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `canvas_list` | Read | Lists an organization's canvases: title, flavor, status and link. | cursor, org, q, status |
| `canvas_create` | Write | Starts a new canvas, empty or from a flavor. Nothing runs and nothing is charged. | draft, flavor, org, title, values |
| `canvas_view` | Read | Shows a canvas as text: its stages, groups, nodes, links and states. | **canvas**, full, group, node |
| `canvas_edit` | Sensitive write | Adds, changes, moves or deletes nodes, groups and stages. With `run: true` it also starts the work, which spends credits. | **canvas**, **edits**, confirm, fresh, message, rev, run |
| `canvas_changes` | Read | Lists what others changed on a canvas since a revision. | **canvas**, patch, since |
| `chat_read` | Read | Reads the canvas's chat with the Deepshorts agent. | **canvas**, chat, limit |

### Nodes and files

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `node_find` | Read | Finds nodes by kind, state, name or what they use. | **canvas**, flag, group, kind, limit, maker, name, state, tool, usedBy, uses |
| `node_read` | Read | Reads a node's content. | **canvas**, **node**, from, limit, offset, render, to, version |
| `node_look` | Read | Shows frames or pictures of a node to the assistant. | **canvas**, **node**, area, around, atMs, changed, comment, count, inputs, looks, render, scene, version |
| `node_write` | Write | Makes a node's next version or a new node, from text, a public link or an upload. Older versions are kept. | **canvas**, baseVersion, captionsFrom, content, context, draft, draftRev, edits, fromSkill, fromUpload, fromUrl, fromVersion, group, kind, message, name, node, outputs, remove, schema |
| `node_ask` | Read | Asks the person to fill in a form or add a file, in a card or by a link. | **canvas**, **node**, ask |
| `node_show` | Read | Shows the person what nodes hold, in a card. | **canvas**, **nodes**, ask, pick |
| `upload_media` | Write | Gives a one-time link to upload one file the person gave. | **canvas**, **contentType**, **sizeBytes** |

### Running work

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `estimate` | Read | Says what work would cost in credits. Free, and nothing runs. | **canvas**, by, only, plan, target |
| `run` | Sensitive write | Runs nodes: images, clips, voice, music, captions, renders. Spends credits. It never sends a post. | **canvas**, **target**, changes, confirm, fresh, only, rev, version |
| `run_status` | Read | Shows each node of a run: waiting, running, ready or failed, with the error. | **canvas**, **run** |
| `run_wait` | Read | Waits up to 40 seconds for a run, then answers with its state. | **canvas**, mode, nodes, run, timeoutSeconds |
| `run_cancel` | Write | Cancels a run or some of its nodes. What hasn't reached a provider costs nothing. | **canvas**, nodes, run |
| `studio_script` | Sensitive write | Makes many changes in one script, in a sandbox with no network. It can start runs, within a credit budget given in the call. | **canvas**, answer, budget, check, confirm, hold, message, params, resume, rev, script, skipReviews, source |

### Editing documents

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `doc_print` | Write | Reads a timeline, motion graphic or layered picture as text. A new timeline is made empty the first time it is read, so this is a write. | **canvas**, **node**, from, layer, scene, to |
| `doc_edit` | Write | Changes a timeline, motion graphic or layered picture. | **canvas**, **message**, **node**, edits, ops, rev |
| `doc_check` | Read | Lists a document's problems. | **canvas**, **node**, edits, inputs, ops |
| `doc_history` | Read | Lists what others changed in a document. | **canvas**, **node**, since |

### Library

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `library_search` | Read | Lists the team's and Deepshorts' music, sounds, voices, graphics, pictures and clips. | canvas, cursor, durationMaxMs, durationMinMs, items, language, limit, model, org, provider, query, ratio, scope, set, type, use, vibe, vocals |
| `library_get` | Read | Reads one Library item. | **item**, canvas, org |
| `library_view` | Read | Reads a graphic's code or a track's beats. | **item**, canvas, org |
| `library_use` | Write | Places a Library item on a canvas. | **canvas**, group, inputs, item, name, overrides, pick, rev, stage |
| `library_save` | Write | Saves or updates a private item in the team's Library. | behaviour, canvas, code, description, details, instructions, item, language, look, model, name, node, org, provider, sampleText, settings, speed, type, uploadId, v, vibe, voiceId |
| `library_upload` | Write | Gives a one-time link to upload a file for the Library. | **contentType**, **sizeBytes**, canvas, org |

### Skills and flavors

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `skill_search` | Read | Finds skills and flavors. | canvas, limit, org, query, scope, type |
| `skill_get` | Read | Reads a skill or flavor, or one of its files. | **skill**, canvas, code, draft, file, org, reload, skills |
| `skill_save` | Write | Saves a private skill or flavor as a draft. It never publishes: a person does that in Deepshorts. | baseVersion, files, form, markdown, org, setup, skill |

### Research

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `web_search` | Read | Searches the web, images or news. Changes nothing; spends credits. | **query**, domains, excludeDomains, limit, location, org, read, recency, sources |
| `web_scrape` | Read | Reads one public web page. Changes nothing; spends credits. | **url**, formats, mobile, offset, onlyMainContent, org, query, schema, waitForMs |

### Agents

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `agent_start` | Sensitive write | Starts a Deepshorts agent on a canvas with a task. Spends credits. | **canvas**, **task**, access, agent, confirm, grants, group, inputs, model, name, rev, stage |
| `agent_message` | Sensitive write | Sends an agent a follow-up message, which starts it again. Spends credits. | **canvas**, **message**, **node**, confirm, rev |
| `agent_wait` | Read | Waits for agents to answer. | **agents**, canvas, mode, timeoutSeconds |
| `agent_stop` | Write | Stops an agent. | **agent**, canvas |

### Calendar

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `calendar_list` | Read | Lists planned runs and posts between two days. | channel, from, kind, org, query, routines, state, to |
| `calendar_get` | Read | Reads one item in full. | **item**, org |
| `calendar_save` | Write | Makes or changes a planned run, as a draft. A person approves it in Deepshorts before it can run. It can delete only items that wait for approval, were skipped or failed. | at, delete, flavor, inputs, item, message, name, note, org, paused, runs, skip, when |
| `calendar_run` | Sensitive write | Runs an approved item now. Spends credits. | **item**, org |

### Comments

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `comment_list` | Read | Lists the comment threads on a canvas. | **canvas**, cursor, node, status |
| `comment_read` | Read | Reads one thread. | **canvas**, **thread** |
| `comment_reply` | Write | Adds a reply, which the team sees. | **canvas**, **text**, **thread** |
| `comment_resolve` | Write | Resolves a thread, with an optional reply. | **canvas**, **thread**, reply |

### Used only by our own cards

| Tool | Type | What it does | Inputs |
|---|---|---|---|
| `node_show_read` | Read | Refreshes a card made by `node_show`. | **canvas**, **nodes** |
| `node_ask_link` | Write | Gives a card made by `node_ask` an upload link. | **canvas**, **contentType**, **node**, **sizeBytes**, field |
| `node_ask_send` | Write | Takes one small file from that card. | **canvas**, **data**, **node**, field |
| `node_ask_submit` | Write | Saves the person's answers from that card. | **baseVersion**, **canvas**, **node**, files, upload, values |

## Status, results and errors

- `run` answers at once with the run's id, `etaSeconds` and `checkAfterSeconds`. Call `run_status` after that long. A run is finished only when its nodes are ready.
- Some work needs the person's agreement first, such as a 4K video or a run over 5,000 credits. The call is refused with `NEEDS_CONFIRM` and the cost. Call it again with `confirm: true` only after they agree.
- A job that fails is not charged.

| Code | Meaning | What to do |
|---|---|---|
| `INVALID` | The call doesn't fit | Fix what the message names |
| `STALE`, `CHANGED` | The work changed since it was read | Read it again, then decide |
| `NOT_READY` | Something is still being prepared | Wait a moment, then try again |
| `NOT_FOUND` | No such item, or no access to it | Check the id |
| `NEEDS_CONFIRM` | The person must agree first | Ask them, with the cost |
| `LIMIT`, `BUSY` | Too much is running | Wait for it, or stop some of it |
| `INSUFFICIENT_CREDITS` | The workspace is out of credits | Tell the person |
| `FORBIDDEN` | Not allowed | Tell the person |
| `SERVER_ERROR` | Our fault | Try once more, then report it |

## Limits

- A file upload is up to 2 GB.
- `run_wait` holds a call for up to 40 seconds.

## Help

support@deepshorts.ai · [Privacy](https://deepshorts.ai/privacy) · [Terms](https://deepshorts.ai/terms)
