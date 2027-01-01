# Deepshorts: make and edit videos from your agent

![Deepshorts](assets/cover.png)

Tell Claude Code, Codex, ChatGPT or Cursor what the video is about. It works on a Deepshorts canvas: researches, writes the script, makes the pictures, clips, voice, music and motion graphics, and edits them together. You open the same canvas in your browser, change any step, and run only that step again.

**Nothing to set up.** No Remotion project, no Blender, no model keys. The tools run on Deepshorts.

## Start in one minute

In Claude Code:

```
/plugin marketplace add deep-shorts/deepshorts
/plugin install deepshorts@deepshorts
```

Then `/mcp` to sign in, and say: *"Start a Deepshorts canvas and make a 30 second explainer on how EMIs work."*

[Claude chat, Codex, Cursor and other agents](#other-agents)

## What your agent can do

| | |
|---|---|
| **Research and script** | Searches the web, keeps its sources, writes the script |
| **Pictures and clips** | The newest image and video models, picked for the job (40+ AI models in all) |
| **Motion graphics** | Coded animation that stays editable: change a word or a colour, not the code |
| **Voice, music, sound** | Narration, Hindi too, music, sound effects, cuts on the beat |
| **Edit** | A timeline you and the agent both work on, captions, export |
| **Post** | Drafts for YouTube, Instagram and Facebook, now or on a calendar. Nothing is posted without your approval |

## Looks and motion graphics it can use

More than 50 ready-made skills, each with samples: [see them all](https://deepshorts.ai/skills/). For example [Marker board](https://deepshorts.ai/skills/marker-board/), [Blueprint](https://deepshorts.ai/skills/blueprint/), [Kinetic type on the beat](https://deepshorts.ai/skills/kinetic-type-on-the-beat/), [Everyday screens](https://deepshorts.ai/skills/everyday-screens/) and [Paper stop-motion](https://deepshorts.ai/skills/paper-stop-motion/).

They stay on Deepshorts, as do your team's own skills and looks: your agent reads them once you sign in.

## What it costs

The plugin is free and MIT. Making videos needs a Deepshorts account with a plan, [from $5 a month](https://deepshorts.ai/pricing/); your agent spends its credits.

## Other agents

**Claude chat and Cowork:** Customize › Plugins › Add › Add marketplace, with this repository's URL. Connect Deepshorts on the plugin's Connectors tab.

**Codex**

```
codex plugin marketplace add deep-shorts/deepshorts
```

Then open `/plugins`, install Deepshorts and start a new session.

**Cursor and any other agent**

```
npx skills add deep-shorts/deepshorts
```

This installs the skill only. Add the MCP server in your agent's settings: streamable HTTP at `https://mcp.deepshorts.ai/mcp`. You sign in with Google in your browser the first time a tool is used.

## Update

Claude Code: `claude plugin update deepshorts@deepshorts` (`deepshorts@deepshorts-skills` if you installed it under the old name). To get updates on their own, type `/plugin`, open **Marketplaces**, pick **deepshorts** and turn on auto-update. Claude chat: Customize › Plugins › Check for updates. Codex: `codex plugin marketplace upgrade`. Others: `npx skills update`.

## What it connects to

Only Deepshorts: its MCP server at `https://mcp.deepshorts.ai/mcp`, and its file storage when your agent uploads a file you gave it. The plugin runs no scripts and no hooks. [Privacy](https://deepshorts.ai/privacy) · [Terms](https://deepshorts.ai/terms) · [Help](https://deepshorts.ai/contact/)

## Try

- "Start a Deepshorts canvas and make a 30 second explainer on how EMIs work."
- "Which image models does Deepshorts offer?"
- "Run my weekly market flavor every Wednesday at 9."

## For maintainers

`python3 tools/stamp.py <version>` writes the version everywhere; `python3 tools/check.py` must print `ok` before a commit.

## Licence

MIT. The Deepshorts name and logo are not part of the licence.
