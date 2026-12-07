# figdoc

English | [台灣中文](README.zh-tw.md)

Formerly `diagram-first`.

> A picture is worth a thousand words. When an agent explains a flow, an architecture, a state machine or a call sequence, it adds a diagram so you understand faster.

`figdoc` is an [Agent Skill](https://agentskills.io). Whenever an explanation involves multiple steps, branches, component relationships, state transitions, call order, timelines or data comparisons, the agent attaches a diagram on its own, without being asked. It is also used when you explicitly ask for a flowchart, an architecture diagram or a sequence diagram.

> This is a personal project. It is not an official Anthropic project.

The skill's instructions are written in Traditional Chinese (Taiwan). Diagram labels follow the language you are using.

## Examples

### ASCII in the chat

> **You:** How does checkout pick a payment method?
>
> **Agent:** The saved default wins while it is still enabled; otherwise the first enabled method is used.
>
> ```text
> Saved default payment method?
> |
> +- Yes -> Still enabled?
> |     +- Yes -> Use
> |     `- No -> Use first enabled method (shows a notice)
> |
> `- No -> Any enabled method?
>       +- Yes -> Use first enabled method
>       `- No -> Reject NO_PAYMENT_METHOD
>
> Last: amount > card limit -> Reject LIMIT_EXCEEDED
> ```

### HTML for larger diagrams

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/html-example-dark.png">
  <img alt="HTML output: a checkout flowchart and a payment sequence diagram, with a table of contents and view controls" src="docs/images/html-example-light.png">
</picture>

- Light / dark mode and Mermaid themes
- Horizontal layout on landscape screens, plus a direction switch for each diagram
- Infinite canvas: drag anywhere or scroll with two fingers on a trackpad to pan; mouse wheel, pinch or Ctrl/⌘ + wheel to zoom; plus fullscreen
- Download as SVG / PNG / JPEG / WebP / PDF at 1x / 2x / 4x / max size, as the diagram alone or a card with title and caption, print a vector PDF, or copy as an image
- Draw on the diagram while discussing it (pen, highlighter, laser pointer), and export it with the ink
- Click or Tab to a node to highlight its upstream and downstream, and copy a node reference or an issue report back to the agent
- Single-diagram view: one diagram fills the window; switch with the contents menu, ‹ ›, or PageUp/PageDown, with buttons and notes floating on top

## Four output paths

```text
              +---------------------+
              | Need a diagram? [1] |
              +---------------------+
                         |
          +--------------+--------------+
          |                             |
          v                             v
 +-----------------+           +-----------------+
 |  Chat     [2]   |           |  Document  [3]  |
 +-----------------+           +-----------------+
     |         |                        |
     v         v                        v
 +-------+ +-------+           +-----------------+
 | ASCII | | HTML  |           | Mermaid block   |
 +-------+ +-------+           +-----------------+
```

Legend: [1] decide whether a diagram helps; [2] explaining in the chat, ASCII or HTML depending on complexity; [3] writing into a README, ADR, design doc and so on.

| Path | When | Output |
|---|---|---|
| **ASCII** | Simple diagrams in the chat: at most 5 nodes, at most 3 exits per branch, no crossing lines, no loops back, one direction | A `text` code block in the chat, with a legend |
| **HTML** | Diagrams in the chat that exceed the ASCII limits | A local HTML file rendered with Mermaid 12.1.0 (ELK layout), opened in the browser (see [Examples](#examples)). Without a local file system it falls back to an Artifact, a sent file, or a Mermaid code block |
| **Doc** | Writing or updating a document | An embedded Mermaid code block using stable diagram types only, plus an ASCII fallback when the target platform needs one |
| **Page** | Handing you something to read that mixes text and diagrams (a proposal, a design note, a report) | A local HTML file: an article with diagrams shown as cards between the paragraphs. Click a card to open the same single-diagram view as HTML; press Esc to go back |

No diagram is added when the answer is a sentence or two, when a diagram carries no more information than the text, when the same diagram was already drawn in the conversation, or when you say you do not want diagrams.

## Installation

### Claude Code (plugin marketplace)

```text
/plugin marketplace add puckwang/puck-orbit
/plugin install figdoc@puck-orbit
```

To update, run `/plugin update figdoc@puck-orbit`. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

### claude.ai

1. Download the source from [Releases](https://github.com/puckwang/figdoc-skill/releases), or clone this repo.
2. Zip the `skills/figdoc/` folder as `figdoc.zip`. The top level of the zip must be the `figdoc/` folder.
3. Upload the zip on the Skills settings page in claude.ai.

### Manual

```bash
git clone https://github.com/puckwang/figdoc-skill.git
cp -r figdoc-skill/skills/figdoc ~/.claude/skills/
```

To use it in a single project only, copy it into that project's `.claude/skills/` instead.

## Layout

```text
skills/figdoc/
+-- SKILL.md                  Entry point: triggers, routing, output flow
+-- references/
|   +-- routing.md            Output target, delivery environment, complexity limits, splitting
|   +-- ascii-spec.md         ASCII rules, templates, self-check
|   +-- mermaid-guide.md      28 diagram types, general rules, examples, troubleshooting
|   +-- doc-embedding.md      Document platforms, ASCII fallback rules
|   `-- doc-page.md           Page structure, allowed HTML, converting from Markdown
`-- templates/
    +-- diagram.html          HTML template (Mermaid 12.1.0)
    +-- doc.html              Page template (shares styles and script with diagram.html)
    `-- doc-section.md        Document embedding template
```

The repository root also holds `.claude-plugin/plugin.json`, the plugin manifest used for marketplace installs. Its `version` matches the release tag and the latest entry in [CHANGELOG.md](CHANGELOG.md). `docs/images/` holds the screenshots used in this README.

The skill contains no scripts. When it produces HTML, the agent only runs `mkdir`, `cp` and `grep` to copy the template and check placeholders, and opens the browser.

### Changing the HTML template

`templates/diagram.html` and `templates/doc.html` are generated; do not edit them directly:

```text
src/
+-- template.html             Single-diagram page skeleton and placeholder notes for the agent
+-- template-doc.html         Article page skeleton and placeholder notes for the agent
+-- viewer.css                Viewer styles (commented)
`-- viewer.js                 Viewer script (commented)
scripts/build-template.mjs    Strips comments and indentation, inlines both, computes the CSP sha256
```

After changing `src/`, run `node scripts/build-template.mjs` (Node 18+, no other dependencies). CI runs it with `--check` to make sure the template matches `src/`.

### Releasing a new version

See [RELEASING.md](RELEASING.md) (in Traditional Chinese).

## Known limitations

- **sankey node names must be ASCII**: the Mermaid 12.1.0 sankey parser rejects non-ASCII text such as Chinese, even in quotes. The skill uses English node names with a legend, or switches to a `flowchart`.
- **Document platforms ship their own Mermaid version**: GitHub, GitLab and similar platforms often bundle an older Mermaid that may not support the ELK layout or beta diagram types. Without ELK the default layout is used silently, so the result can look different. For this reason the Doc path uses stable diagram types only.
- **HTML needs a network connection**: the HTML file loads Mermaid from the jsDelivr CDN and cannot render offline.
- **The agent cannot see the rendered result**: if an error or warning appears at the top of the HTML page, report it back to the agent.

## License

[MIT](LICENSE)
