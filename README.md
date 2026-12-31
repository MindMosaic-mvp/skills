# MindMosaic skills

[MindMosaic](https://www.mindmosaic.dev) is a knowledge graph controlled by humans and consumed by AI. These two skills teach your AI to write into it as a graph, so what it saves doesn't turn into a pile of documents.

| Skill | What it does |
|---|---|
| [`mindmosaic`](skills/mindmosaic/SKILL.md) | The rules for writing into MindMosaic. Topics become Concepts, sections become Elements, open questions become gaps, comments become sticky notes, and only the connections a person would act on become Relationships. |
| [`mindmosaic-import`](skills/mindmosaic-import/SKILL.md) | Point it at the documents you already have (Notion pages, Google Docs, Markdown files, pasted notes) and it turns them into a graph. It also tidies a project that still reads like documents. |

## Before you install

1. Create a free account at [app.mindmosaic.dev](https://app.mindmosaic.dev).
2. Connect your AI to MindMosaic. The steps for Claude, Claude Code, Cursor and others are at [mindmosaic.dev/mcp](https://www.mindmosaic.dev/mcp#setup).
3. Turn on writing for that connection in Settings. A new connection is read-only, and these skills are about writing.

## Install

### Claude Code

```
/plugin marketplace add MindMosaic-mvp/skills
/plugin install mindmosaic@mindmosaic
```

### Claude on the web, desktop and phone

Download each skill as a zip and upload it in Claude's skill settings.

- [mindmosaic-skill.zip](https://www.mindmosaic.dev/mindmosaic-skill.zip)
- [mindmosaic-import-skill.zip](https://www.mindmosaic.dev/mindmosaic-import-skill.zip)

### Anything else that reads skills

Copy the two folders in [`skills/`](skills) to wherever your tool keeps its skills. For Claude Code without the plugin, that is `~/.claude/skills`.

## Try it

- "Import my onboarding notes into MindMosaic."
- "Bring these three Notion pages into the Product project."
- "Tidy the Features project: it still reads like documents."

The import skill reads everything first, shows you a plan when it is a big one, and ends with a list of what it made and what it left out.

## License

[MIT](LICENSE)
