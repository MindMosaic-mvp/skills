---
name: mindmosaic
description: How to write into MindMosaic through its MCP tools so the graph stays a graph, not a pile of documents. Use whenever you create or change anything in MindMosaic (create_concept, create_element, create_relationship, log_gap, create_sticky_note, create_group, update_*), including importing documents, notes or web research into it. Open questions become gaps, "related" lists become relationships, tables become tables.
---

# Writing into MindMosaic

MindMosaic is a graph. Its value is in the parts a document can't hold: **relationships, gaps, sticky notes and groups**. When you write into it, put each thing in its own kind of node. Text that *describes* a connection, an unknown or a comment is a mistake: make the connection, log the unknown, attach the comment.

The tools are on whichever MindMosaic connection is set up (e.g. `mcp__mindmosaic__…`, `mcp__mindmosaic-local__…`). If a tool shows as deferred, load it with ToolSearch (`select:<full tool name>`); never conclude it's missing.

## The one table to remember

| What you have | Make this | Never this |
|---|---|---|
| A topic someone would look up on its own | **Concept** (noun-phrase title, an icon) | A heading inside another concept |
| A section, point, step or detail of a topic | **Element** (block) in that concept; nest for sub-sections | A new concept for every paragraph |
| Rows and columns of facts | **Table** element inside a block, one **row** element per row | A Markdown table or aligned text in a block |
| "X depends on / causes / extends / replaces / is part of Y", when a person would act on it | **Relationship** from X to Y, with a verb and the reason | A "Related" or "See also" element listing names |
| A connection to something in another project | **Relationship** between the two projects (`create_relationship`; each end is a project or a concept) | A sentence naming the other project, or an element as an end |
| An open question, unknown, TBD, "we haven't decided", a missing number | **Gap** (`log_gap`), near the nodes it's about | An "Open questions" element, "TBD", "?" in text |
| A doubt, reminder, caveat or comment *about* a node or a passage | **Sticky note** on that node (with `quote` for a passage) | A sentence in the content itself |
| A status or flag on the whole thing ("Not built", "Just an idea", "Draft", "Deprecated", "Public info only") | **Sticky note** on the concept | An untitled element or a `>` callout at the top |
| A set of concepts that belong together across the map (a theme, a team, a phase) | **Group** | A concept that lists other concepts |

## Before you write

1. **Look first.** `get_scope`, then `search` for the topic. If a concept already covers it, add to it (or `update_*` it) instead of making a duplicate.
2. **Plan the nodes, not the prose.** From your material, list: the concepts, the elements under each, the tables, the relationships (who → verb → whom, and why), the gaps, the notes, the groups. Then write.

## Writing each kind

**Concepts.** One per distinct topic. Short noun-phrase title ("Refund Policy", not "Notes on how refunds work"). Pick the closest icon.

**Elements.** A block has a title and text, and every block you make gets a title: an untitled block is almost always a status line or a comment that belongs in a sticky note. Use the title as the section heading; don't repeat it as a `#` heading in the text. Nest blocks for sub-sections. Text is Markdown: lists for lists, **bold** for key terms, a sentence or two plain. Max 10,000 characters per block: split long sections into several blocks.

**Tables.** `create_element` with `kind: "table"` and `columns` inside a block, then one `kind: "row"` per row with `cells` keyed by column label. Never put a Markdown table in a block's text (it won't render as a table).

**Relationships.** Make few, and only the ones a person would use. Every extra line on the graph hides the ones that matter, and AI's habit is to make far too many. The test for each one: **would a person act on this, or be misled without it?**
- Yes: a dependency, something that breaks or must change when the other changes, a replacement, a cause, a limit.
- No: "relates to", "is similar to", "is mentioned with", "is also about", or anything the hierarchy or a group already shows.

People use relationships in two ways: some map dependencies only, others also use them to make meaning. Read the relationships already in the project to see which this one is, or ask. When you can't tell, keep to dependencies.

For each one you do make: `from`, `to`, a short verb ("depends on", "extends", "triggers", "replaces", "is limited by") and one or two plain sentences on why it holds. Direction matters: the subject is `from`. A relationship can join two elements, or an element and a concept, not just concepts. A "Related" list in your material is not a reason to make relationships: make one for each item that passes the test, leave the rest out (never as a "Related" block), and name what you left out in your report.

**Gaps.** Anything not known yet is a gap, logged with `log_gap`:
- `question`: the question as someone would ask it.
- `missing`: one sentence on what the content doesn't say.
- `near`: the nodes it's about, closest first (the concept you just made counts).
One gap per question. If your material has an "Open questions", "TBD", "To decide" or "Unknowns" section, every item in it becomes a gap and the section itself is not written. When *answering* from MindMosaic, log a gap for any part of a question the content doesn't answer, before you reply.

**Sticky notes.** Commentary, not content: "Finance wants 14 days, not decided", "Check this number before sharing". Put it on the node it's about; on an element, pass `quote` with the exact passage.

**Groups.** After creating several concepts in a project, group them by theme so people can focus. A node can be in several groups. Every concept should end up in at least one.

**Relationships between projects (Project Layer).** The same tool, `create_relationship`, with ends in two different projects: each end is a project or a concept, never an element (use the concept that holds it). Same rules: few, each with a verb and the reason. `get_scope` lists them under `relationships`.

## Editing

Read the node first (`get_node`), change only what was asked, send back the whole text with the `rev` you read, and keep its formatting. You can't delete through the MCP: if something should go, say which node and let the person delete it in the app.

## Never

- Invent facts, numbers or names to fill a node. Log a gap instead.
- Write "Related", "See also", "Open questions", "TBD" or "Notes" elements. (See the table above.)
- Put Markdown tables in text.
- Make a relationship only because two things are mentioned together or seem related.
- Create a concept that already exists.

## Check before you say you're done

Go through what you wrote and confirm:
- [ ] Every open question or unknown is a **gap**, and no element lists questions.
- [ ] Every **relationship** you made, inside a project or between two, is one a person would act on. Loose "related to" connections were left out, and no element lists related things.
- [ ] Every table is a **table** with rows.
- [ ] Comments, doubts and status flags ("Not built", "Draft") are **sticky notes**, not body text or untitled blocks.
- [ ] Every element has a title.
- [ ] New concepts are in a **group**.
- [ ] Nothing duplicates a concept that was already there.

Then tell the person what you made in plain words: the concepts, how many relationships and gaps, the connections you left out, and anything they should delete or check in the app.
