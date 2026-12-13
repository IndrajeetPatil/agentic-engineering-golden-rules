# Deck artwork

## Checklist for new or changed illustrations

Follow these steps with any coding agent's built-in image generation. The
slide layout and palette are specified in [DESIGN.md](../DESIGN.md).

1. **Canvas:** generate a landscape image at 16:9 or wider. Compose the
   artwork to fill the canvas edge to edge; content around 2:1 fills the slide
   stage best, and narrower than 16:9 leaves empty space at the sides.

2. **Palette:** bright ivory (`#fdfaf3`) canvas with a uniform, flat border
   area, very pale warm-stone (`#e9e5db`) panels, near-black linework and
   text, and gold for hairlines and arrows only. Match the brightness of
   `agent-autonomy.webp`.

3. **Style:** match `devex-agentex.webp`, `one-command-setup.webp`,
   `session-hygiene.webp`, and `know-thy-tools.webp`: restrained editorial pen
   and ink, square-cornered panels, sparse shading, and no painterly or
   photoreal scenes, saturated colour, dark backgrounds, emoji, logos, or
   watermarks. Never include decorative whiskers, attention rays, sparkles,
   or radiating accent strokes around objects; keep only meaningful contours,
   connectors, and arrows.

4. **Text:** never repeat the slide title or lede, and add no overall title
   inside the art. Keep labels short, readable at slide size, and accurate.

5. **Save:** convert to WebP in `media/` (`cwebp` for PNG or JPEG output),
   then run `just trim-art media/<name>.webp`. It trims blank canvas to an even
   margin and updates the image's `width` and `height` in `index.qmd`.

6. **Describe:** update the slide's `fig-alt`, its speaker notes, and the
   prompt section for the file below.

7. **Verify:** run `just render` and compare the slide with its neighbours at
   slide size; the artwork should fill the stage without clipping. Check that
   every connector terminates at the intended object, with a small consistent
   gap, rather than floating in whitespace or stopping at a panel border.
   Keep routes clear of labels and unrelated diagram elements.

## Style notes

All slide illustrations use built-in image generation and a shared editorial
style. `agent-autonomy.webp` sets the canvas and panel brightness for every
asset: a bright ivory (`#fdfaf3`) canvas and very pale warm-stone (`#e9e5db`)
panels with subtle contrast. Keep large background fills light; reserve other
colours for small semantic accents. `devex-agentex.webp`,
`one-command-setup.webp`, `session-hygiene.webp`, and `know-thy-tools.webp`
guide the remaining visual style for new and restyled art.
The quality-gates practice example shows an agent repeating strict checks
until they pass, then handing the change to a human reviewer. Context rot and
its management are shown in a paired illustration sequence. The setup contrast
illustrates a shared one-command entry point.
The automation examples demonstrate dependency updates and PR screenshot
workflows. The tool-affordance examples were checked against current official
docs. Final assets are WebP, trimmed with `just trim-art`; the prompts below
describe the generation canvas before trimming. The social card is the deck's
typography and palette reference. The social card already matched the theme
and was retained.

## Clean illustration silhouettes

All illustrations used by the deck have clean silhouettes without decorative
whiskers or attention rays. Use the matching asset as the sole edit target with
this built-in image-generation prompt and its asset-specific constraint below.
Keep functional symbols such as the audio waveform, VPN signal arcs, clock
ticks, chip pins, question marks, and diagram connectors.

```text
Use case: precise-object-edit. Remove all decorative whiskers, attention rays,
sparkles, and disconnected radiating accent strokes around objects. Replace
removed marks with the matching flat background; do not add marks elsewhere.
Preserve every word verbatim, font sizes, arrangement, aspect ratio, colours,
meaningful object contours, expressions, icons, screen contents, panel
boundaries, functional connectors and arrowheads, and bottom captions. Keep
the existing bright ivory #fdfaf3 background, pale stone panels, near-black
editorial pen-and-ink linework, serif headings, and sans-serif labels. Change
only decorative whisker and attention-ray marks; no redesign, box removal,
text alteration, added objects, or simplification of the content. No decorative
rays anywhere in the output.
```

| Asset | Asset-specific constraint |
| --- | --- |
| `one-command-setup.webp` | Remove the gold rays around the happy human's raised thumb and the happy robot's head and thumb. Preserve the left panel's question marks and complete ten-step checklist. |
| `deterministic-tooling.webp` | Remove the gold rays around the calm robot's head. Preserve the left panel's question marks, tangled cables, dashed arrows, and examples, all seven harness labels, and every output card, including human review. |
| `context-rot.webp` | Remove the gold rays beside the left robot and above the current-requirement card, and the black rays beside the right robot. Preserve the question mark, battery gauge, percentages, arrows, cards, and labels. |
| `session-hygiene.webp` | Remove the gold rays around the left speech bubble and the middle and right robots. Preserve workflow arrows, braces beneath panels, all three panels, and their labels. |
| `common-artefacts.webp` | Remove rays beside the four document icons; preserve the exact paths, line breaks, and descriptions. |
| `prepare-codebase-for-agents.webp` | Remove rays around people, robots, code stacks, and the orderly repository; preserve dashed copying arrows, branch structures, tangled cables, checks, and labels. |
| `define-done.webp` | Remove rays around robots, the goal sheet, UI cursor, and Test A/Test B cards; preserve bug legs, clock ticks, status symbols, requirements, comparison arrows, and charts. |
| `know-thy-tools.webp` | Remove rays around robots, the UI cursor, and the speaker, and sparkles near the artwork; preserve the audio waveform, microphone, arrows, icons, ellipsis, CLI names, commands, and captions. |
| `model-change-maintenance.webp` | Remove rays beside chips, documents, windows, robots, and thumbs-up gestures; preserve chip pins, bullets, strike-throughs, code labels, arrows, brackets, and the three-column flow. |
| `sdlc-bottlenecks.webp` | Remove gold rays around people, robots, queues, and the rocket; preserve expressions, sweat droplets, Review and Verify queues, directional arrows, exhaust, and stage labels. |
| `agent-autonomy.webp` | Remove rays around the autonomy slider and mouse hand; preserve the cursor, permissions, toggles, all three panels, product names, commands, architecture, trade-offs, and arrows. |
| `guardrails-autonomy.webp` | Remove rays beside the deletion document, blocked branch node, and laptop; preserve VPN signal arcs, crosses, branches, padlock, isolated environments, toggles, arrows, and checks. |
| `software-factory.webp` | Remove black rays beside Change request, UI screenshots, and the completed Web App button; preserve labels, seven panels, fix/retry loop, approval icons, diff markers, quality checklist, and connectors. |
| `constituents-of-success.webp` | Remove rays above the quality-gate badge and guidance card; preserve all five panels, operators, arrows, shields, checks, status symbols, and bottom connector. |
| `giga-factory.webp` | Remove rays above the chimney, daemon status dot, agents, and maintainer; preserve the factory, daemon loop, conveyor flow, status circles, checks, Next project branches, ellipsis, and labels. |

## common-artefacts.webp

The glossary presents four file patterns used while developing codebases with
coding agents: `AGENTS.md`, skills with related assets, `DESIGN.md`, and reusable
GitHub Copilot prompt files. The four matching cards are evenly sized in a
two-by-two grid.

```text
Create a 16:9 editorial glossary illustration with exactly four equal cards in a centred, symmetrical 2-by-2 grid. Label them exactly: "AGENTS.md" / "Repository guidance for coding agents"; ".agents/skills/<skill-name>/SKILL.md" / "Reusable workflow instructions, with related scripts, references, templates, and assets"; "DESIGN.md" / "Project design decisions for agents to follow"; and ".github/prompts/<prompt-name>.prompt.md" / "Reusable focused tasks for GitHub Copilot". Keep all four file names slightly smaller than the earlier version, use consistent type sizing, and wrap the longer paths neatly over at most two lines. Use a bright ivory canvas, pale warm-stone square-corner cards, fine near-black pen-and-ink linework, restrained gold hairlines, readable dark text, and sparse shading. Match the deck's friendly editorial illustration style. No extra cards or unrelated project files, overall title, logos, or watermark.
```

## guardrails-workflow.webp

The quality-gates practice workflow shows two rounds of checks. The first
finds lint errors, failing tests, and coverage below target; the agent fixes
the issues and retries. The second round passes all checks before a human
reviews and merges the change.

```text
Create a spacious 16:9 landscape diagram in the deck's ivory and warm-stone
editorial style, with near-black ink, gold hairlines and arrows, serif stage
headings, legible sans-serif labels, and a friendly coding-agent robot and
human reviewer. Use a bright ivory (#fdfaf3) canvas, pale warm-stone
(#e9e5db) panels, near-black ink (#141414), and restrained gold (#dac284) for
hairlines and arrows. Show two rounds: round one reports "Lint: 8 findings",
"Tests: 3 failing", and "Coverage: below target". Return findings to the
tireless coding agent to edit and retry. Round two reports "Lint: 0",
"Tests: pass", and "Coverage: target met". Then send the passing change to
human review and merge. Make the feedback loop and forward progression
unmistakable, with sparse, readable text. No Ruff branding, title, slogan,
footer, decorative rays, or watermark.
```

## sdlc-bottlenecks.webp

The SDLC pipeline illustrates coding agents accelerating implementation while
human queues build at both Review and Verify. It is used on rule 08, “Identify
and remove bottlenecks”. The slide subtitle states the Amdahl’s law takeaway;
the illustration lets the pipeline and queues carry the explanation, and the
following practice slide shows possible interventions.

```text
Create a 16:9 landscape presentation illustration in the deck's editorial
style: flat ivory canvas, square warm-stone panels, near-black pen-and-ink
linework, restrained gold borders and arrows, serif headings, legible labels.
Show a left-to-right pipeline labelled Plan, Code, Review, Verify, Release.
Keep a human at Plan and coding-agent robots quickly producing code at Code.
Show a growing pull-request queue at Review and one clearly human reviewer,
visibly flustered and overwhelmed by the backlog. Show a second growing queue
at Verify and a second clearly human person, visibly flustered while manually
checking browser behaviour and tests. The two queues coexist to show that more
coding capacity can leave Review and Verify overloaded. Finish with a Release
rocket. Centre the pipeline vertically with balanced, generous whitespace
above and below. Let the pipeline and people convey the problem without
explanatory headline panels or extra text. This is only the problem state; do
not show an author/reviewer agent loop, automation, or any remedy. No footer,
gradients, rounded cards, bright colours, logos, or watermark.
```

Final built-in image edit: brighten the panels toward ivory, reduce brown fill
and heavy shadows, and use refined gold borders and arrows. Preserve the stage
labels, delivery queues, overwhelmed human reviewers, coding agents, and rocket.

## bottleneck-examples.webp

Three practical responses to queues in software delivery: use Rust-based
Python tools for slow lint and type checks; split or stack large pull requests
before an LLM author/reviewer loop; and replace repeated manual behaviour
checks with E2E tests. Each panel uses compact chips to label the bottleneck and
its intervention. Ruff, uv, and ty are named in the first panel's illustration,
so its intervention chip describes them collectively as Rust-based tools.

```text
Use case: productivity-visual. Revise the supplied three-panel illustration
in the deck's editorial style: flat ivory canvas, warm-stone panels, near-black
pen-and-ink linework, restrained gold hairlines and arrows. Preserve the three
scenes. Use compact rounded outline label chips, with modest sans-serif type and
ample vertical spacing before each scene. Top chip labels: “Slow lint/type
checks”, “Pull request queues”, and “Manual behaviour checks”. Bottom
intervention chips: “Rust-based tools”, “LLM review loop”, and “E2E tests”. Do
not repeat Ruff, uv, or ty in any chip; they are already visibly listed in panel
one. Show a queue and slow clock before Ruff, uv, and ty; smaller changes
entering a two-way LLM author/reviewer loop after a review queue; and repeated
manual browser checks automated by an E2E agent that runs the same three checks
shown above. Match the three manual browser windows with three automated browser
test cards below, each with a clear completion check. Keep labels aligned and
panels balanced, accurate, and spacious. No oversized headings, duplicated
information, overall title, caption, or watermark.
```

The three panels make waiting, review overload, and repetitive manual checks
visible through queues and human expressions. Decorative emphasis marks are sparse.

## constituents-of-success.webp

The equation shows three complementary safeguards adding up to low-touch
feature delivery. Quality gates lead to high code quality, a
verification harness establishes verified behaviour, and an independent LLM
reviewer surfaces issues early and exchanges findings and revised changes
with an implementer agent in a two-way loop. A person focuses on higher-level
work and retains oversight. The exact panel labels are “Quality gates → High code quality”, “Verification harness →
Verified behaviour”, “LLM reviewer → Issues surfaced early”, and
“Low-touch feature delivery”. Large plus and equals signs make the
relationship explicit.

```text
Edit the supplied presentation illustration to show an explicit equation.
Make the first three safeguard panels additive inputs, with a large “+” sign
between the first and second, another “+” between the second and third, and a
large “=” before the result panel. Remove the arrow connectors between panels
but retain two-way arrows between the independent reviewer and implementer
inside the reviewer feedback loop, plus the bottom quality rail. Keep the
existing scenes and the deck's bright ivory canvas, pale warm-stone panels,
square gold frames, fine near-black linework, and restrained gold accents.

Use these exact panel labels and outcomes: “Quality gates” followed by
“→ High code quality”; “Verification harness” followed by
“→ Verified behaviour”; “LLM reviewer” followed by
“→ Issues surfaced early”; and the final panel “Low-touch feature delivery”.
Give each outcome line smaller but comfortably readable type.
Keep plus and equals signs centred in spacious gutters, and preserve a calm
human focusing on higher-level work in the result panel. No title, subtitle,
footer, extra words, logos, or watermark. Avoid crowded boxes, bright green
checks, gradients, dark panels, painterly or photorealistic rendering, or
implying the reviewer is the coding agent.
```

## software-factory.webp

The closing example shows a change request flowing through coding, a pull
request with UI screenshots and a code diff, automated quality gates, an
independent review, and agent-led merge. Dashed reviewer and QA feedback sends
the coding agent back to fix and retry the current pull request. A separate
reviewer-findings loop updates skills and `AGENTS.md` for future pull
requests. The coding agent's verification harness is labelled “tests · types ·
screenshots”. The magnified “QUALITY GUARDRAILS” checklist is grouped into
Correctness, Security, and Style; an ellipsis indicates the checks continue.
The slide notes distinguish representative gates from the wider CI workflow
and explain that checks provide evidence for human judgement. The final panel
labels the delivered result “Completed Change”.

```text
Edit the supplied software-factory illustration. Preserve the seven-panel
hand-drawn workflow, characters, panel order, typography, and warm ochre,
off-white, and black palette. Label the developer's card “Change request”.
Rename the existing feedback label to “Reviewer findings” without changing its
arrow or “Adjust skills & AGENTS.md” box. Add a distinct dashed teal “Fix and
retry” loop from automated QA and the independent reviewer back to the coding
agent, routed below the existing loop without crossings. Add a rounded
“Verification harness” tag with the smaller line
“tests · types · screenshots” below the coding robot and keep “Repository”.
Add “(different model)” beneath “Independent Reviewer Agent” in the style of
“(by Coding Agent)”. Keep the Merge panel unchanged.

Rename “QUALITY HARNESS” to “QUALITY GUARDRAILS”; keep “example gates” and
“... and more”. Regroup the checklist with teal check marks in three columns: Correctness
(Type check, Type coverage, API schema, Backend tests, Mutation tests, E2E/UI
tests); Security (Security scan, Dependency audit, Workflow lint); Style (File
naming, Backend format, Config format, Markdown format, Backend lint, Markdown
lint, Spell check, Link check). Replace “Frontend QA” with “E2E/UI tests” and
make no other text or artwork changes.
```

Final built-in image edit: replace the final panel heading “Completed Feature”
with “Completed Change”, preserving its two-line layout, type, size, colour,
line spacing, and placement. Preserve every other pixel and all other text.

```text
Change only the text inside the small request card in the far-left Developer
panel. Replace “Feature request” with “Change request” on two lines, centred
in the same card, matching the existing serif typeface, size, black ink, line
spacing, and placement. Preserve the card outline and all surrounding artwork
exactly. Do not change any other pixels or text.
```

```text
Move the two gold circular approval icons to the horizontal workflow arrows
immediately before and after the “Merge (by Coding Agent)” panel, centred on
each connector. Preserve the gold-circle and white-check appearance. Give each
of the seven top workflow panels the same clearly visible fine warm gold
outline as the Automated QA gates panel. Preserve the panel geometry, spacing,
fills, wording, characters, arrows, checklist, and all other illustration
details.
```

## context-rot.webp

The first session-hygiene slide illustrates how stale assumptions, repeated
corrections, and contradictory instructions accumulate as context grows, then
lead an agent to miss a current requirement or revive a rejected approach. A
battery gauge represents usable context draining from 100% as recall degrades.
Its companion `session-hygiene.webp` shows focused related work, isolated
parallel tasks, durable repository knowledge, and subagents with separate context
windows as ways to keep context useful.

## Agentic stack diagrams

`agentic-stack-anthropic.webp`, `agentic-stack-openai.webp`, and
`agentic-stack-copilot.webp` share one composition across the introductory
slide's tabs. The diagrams show responsibilities, not deployment boundaries.
All icons are original generated artwork; no third-party logo assets are used.
The product names identify examples and do not imply endorsement.

Generate the Anthropic diagram with `deterministic-tooling.webp` as a style
reference, using the prompt below. Generate each other variant as an edit of
that Anthropic output, preserving the composition, arrows, palette, and generic
labels. Convert each output with `cwebp -q 90`.

```text
Use case: infographic-diagram. Asset type: new landscape 16:9 teaching illustration for a Quarto slide, about 1800x1000. Reference image is style only, not an edit target.
Create a precise explanatory architecture diagram of Anthropic's coding stack. Refined editorial style matching reference: flat ivory #fdfaf3 canvas, stone #e9e5db square panels, near-black #141414 pen-and-ink linework and text, gold #dac284 thin borders only. Bodoni/Didot serif headings and clear Montserrat-like labels. No bright colours, gradients, rounded cards, shadows, watermark, or overall slide title. Sparse large text readable when projected at 880px. Friendly small robot, thin directional arrows.
COMPOSITION: left 22% is an illustrated desktop monitor with label "Desktop app" and application name "Claude Desktop". A right-pointing arrow labelled "Task" leads to a large central outlined container occupying middle 55%, labelled at top "Harness · Claude Code CLI", with subtitle "Context · permissions · execution".
Inside harness a small robot at upper centre with heading "Agent" and subtitle "Model + harness in a loop". Below are two unboxed groups on the harness's ivory canvas: LEFT has brain icon heading "LLM" and label "Claude"; RIGHT has terminal and file icons heading "Tools" and label "Read · edit · shell". Connect LLM to Tools with top rightward arrow labelled "Tool call"; connect Tools back to LLM with bottom leftward arrow labelled "Result". Keep arrows and labels non-overlapping. Small caption below pair: "Model requests. Harness executes." These two directional arrows depict tool-calling.
Rightmost 18% outside harness is a small server building illustration labelled "Model provider" and "Anthropic", linked by a thin two-way line anchored beside the left edge of the brain icon and beneath the bottom centre of the server icon, with label "Model API". Route the left segment down to the left of the LLM labels, then across below the harness and up inside the provider panel to the server. Keep small, consistent gaps at the icon contours; do not terminate at panel borders or in empty space. Keep the route clear of all text and the tool-call loop. Do NOT imply tools execute inside the model provider. The agent is the working system encompassing model and harness, not a separate model or provider. Desktop is an interface to Claude Code CLI, not the LLM.
Place the exact caption "Task → model → tool → result → repeat" centred below the diagram, unboxed and without horizontal rules. Use large, readable type and generous ivory whitespace.
No vendor logos necessary; use original editorial icons. Never include decorative whiskers, attention rays, sparkles, or radiating accent strokes around the monitor, robot, brain, tools, server stack, or any other object. Keep meaningful object contours, connectors, and arrows. All text verbatim and spelt correctly. Generous whitespace.
```

| Variant        | Vendor-specific labels                                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Anthropic      | Claude Desktop; Harness · Claude Code CLI; LLM · Claude; Model provider · Anthropic; Model API                                                   |
| OpenAI         | ChatGPT desktop; Harness · Codex CLI; LLM · GPT; Model provider · OpenAI; Model API                                                              |
| GitHub Copilot | GitHub Copilot App; Harness · GitHub Copilot CLI; LLM · Claude; Model developer · Anthropic, Access via GitHub Copilot; Model access via Copilot |

The desktop-app panel names the application only. Do not add secondary
interface labels such as a tab, workspace, or interface name. Each diagram
uses the same bottom caption: “Task → model → tool → result → repeat”.

The Copilot example deliberately uses Claude: selecting an Anthropic model
does not switch the Copilot harness to Claude Code CLI. Sources are the official
[Claude Code architecture](https://code.claude.com/docs/en/how-claude-code-works),
[Claude Desktop](https://code.claude.com/docs/en/desktop),
[Codex CLI](https://developers.openai.com/blog/codex-as-a-platform),
[ChatGPT desktop](https://learn.chatgpt.com/docs/app), and
[GitHub Copilot App](https://docs.github.com/en/copilot/concepts/copilot-surfaces/github-copilot-app)
documentation.

The desktop application in the Copilot diagram is labelled “GitHub Copilot App”.
All three diagrams have clean silhouettes without decorative whiskers or
attention rays. The LLM and Tools groups sit directly on the harness canvas
without inner boxes; the outer harness boundary groups them. The model-access
connector ends at the brain and server icons, crossing the panel boundaries
without treating those borders as endpoints. Use each matching vendor asset
as the edit target with this shared built-in image-generation prompt:

```text
Use case: precise-object-edit. Keep the LLM and Tools groups unboxed and remove
all decorative whiskers, attention rays, sparkles, and radiating accent strokes.
Anchor the two-way model-access connector beside the LEFT edge of the brain
icon, with a right-pointing arrowhead, and immediately beneath the bottom
centre of the server stack, with an upward-pointing arrowhead. Leave a small,
consistent gap at each icon contour. From the brain, run a short horizontal
segment left, turn down to the left of the LLM labels, run across below the
harness, and turn up inside the provider panel to the server itself. Never
terminate at a panel border or leave an arrowhead floating below its object.
Keep the line clear of labels, the tool-call loop, and captions. Preserve the
connector label exactly: Model API for Anthropic and OpenAI, or Model access
via Copilot for GitHub Copilot. Preserve every other label verbatim, font size,
icon position, panel outline, tool-call arrow, and caption. Keep the existing
wide composition, bright ivory #fdfaf3 palette, pale stone panels, near-black
editorial pen-and-ink linework, serif headings, and sans-serif labels.
```

## Shared style prompt

For existing rule artwork being restyled, supply the previous version as
image 1 (edit target) and use the other illustrations named below as style
references, excluding the edit target itself. For new art, use
`devex-agentex.webp`, `one-command-setup.webp`, `session-hygiene.webp`, and
`know-thy-tools.webp` as style references only; the social card remains a
palette and typography reference when useful. Apply this shared style prompt
followed by the asset-specific instructions below.

```text
Restyle into the deck's restrained editorial illustration style shown in the four supplied reference images: a flat, bright ivory #fdfaf3 canvas, light warm-stone #e9e5db panels, fine near-black #141414 pen-and-ink linework, restrained gold #dac284 hairlines and accents, and dark brown #7d6020 only for readable emphasis. Keep every canvas and large panel background light so the artwork pops against the slide; never use a dark or brown-dominant background. Use elegant Bodoni/Didot-like serif headings, legible Montserrat-like labels, simple friendly human and robot figures, sparse shading, and generous whitespace. Match the references' line weight, palette, panel geometry, and visual simplicity. Avoid painterly or photoreal scenes, heavy washes, rounded peach panels, decorative green checks, gradients, glossy 3D, heavy shadows, and excessive decoration. Never include decorative whiskers, attention rays, sparkles, or radiating accent strokes around objects; keep only meaningful contours, connectors, and arrows. Keep the original conceptual message and visual metaphor. Do not repeat the slide title or subtitle verbatim. Keep any useful bottom caption unboxed and unflanked by rules. Landscape 16:9 composition. No watermark.
```

## devex-agentex.webp

```text
Redesign image 1 with a central well-designed codebase, a human on the left and a coding agent on the right, both connected to the same repository. Surround it with five orderly panels labelled exactly "Clear structure", "One-command workflows", "Deterministic QA", "Living documentation", "Modular design". Supporting labels respectively "Folders · names · boundaries", "Setup · format · lint · test", "Formatters · linters · types · tests", "README · conventions · examples", "Small units · clear interfaces". Bottom line "Speed · Quality · Trust". Label human and agent "Humans" and "Coding agents". Avoid tiny simulated code or long paragraphs. Preserve the five properties and shared-benefit meaning.
```

## deterministic-tooling.webp

Updated with built-in image generation to match the qualified rule. The
previous version of the same asset is the sole edit target and style
reference; it remains available in Git history. The complete prompt follows.

```text
Use case: precise-object-edit.
Asset type: landscape 16:9 presentation illustration.
Input image 1 is the edit target: Without guardrails / With guardrails robot harness illustration.
Keep the two-panel layout, existing confused and calm robot characters, harness metaphor and seven harness labels Formatter, Linter, Type checker, Pre-commit, CI, Sanitisers, Valgrind. Keep the left confusion examples Inconsistent style, Flaky tests, Broken assumptions, Hallucinated APIs, Failed builds. Keep professional pen-and-ink artwork, flat ivory #fdfaf3 canvas, stone #e9e5db panels, near-black #141414 ink, gold #dac284 hairline borders ONLY, dark brown #7d6020 for emphasis, elegant Bodoni/Didot headings and Montserrat-like sans-serif labels. Square corners, no glossy 3D, gradients, bright colours, decorative whiskers, attention rays, sparkles, or watermark.
Primary request: show that deterministic checks establish configured gates passing, with human review still needed to assess the problem and experience. Change ONLY the three output cards and the bottom strip within the RIGHT panel, with minor reflow to keep them legible; preserve the left panel and harness.
RIGHT top output card: heading exactly "Consistent style". Simple restrained code-format icon and two short symbolic code lines; no invented metrics.
RIGHT middle output card: heading exactly "Configured gates pass". Two readable checklist labels exactly "Tests" and "Types & build", each with plain near-black ticks. Remove invented 102 / 102 passing, Coverage 92%, and No critical issues.
RIGHT lower output card: heading exactly "Human review still needed". Small line drawing of human reviewing a page, plus three readable labels exactly "Requirements", "Behaviour", "User experience". Do not put a tick, shield badge, or guaranteed-success symbol on this card.
BOTTOM of the RIGHT panel: three large readable steps connected left to right with thin black arrows, exactly "Change" → "Checks" → "Human review". Do not add a caption beneath the process. Remove Deterministic inputs → Checks → Consistent outcomes. Make all text exact and large enough at 880 px display width. No claims that passing gates proves correctness, safety, or acceptable outcomes. Keep 16:9.
```

## session-hygiene.webp

The second session-hygiene slide shows four ways to manage context: keep a
focused task coherent with a related follow-up, isolate parallel work in
separate Git worktrees, save durable conventions, decisions, and lessons in
`AGENTS.md`, and spawn subagents for bounded tasks. Subagents keep detailed
exploration in their own context windows and return concise findings to the
main agent. “Less noise, better recall” appears only as the slide subtitle.

```text
Create a four-column presentation illustration. Use session-hygiene.webp as a style reference and agent-autonomy.webp as a palette brightness reference only. Use the deck’s editorial pen-and-ink style, friendly robots, Bodoni/Didot-like serif headings, Montserrat-like labels, bright ivory #fdfaf3 canvas, very pale stone panels, near-black #141414 text and linework. Landscape about 2:1, four equal columns, comfortably legible at 1160px wide. No overall title or subtitle. No bottom braces or repeated captions. "Less noise, better recall" belongs only in the slide subtitle. Show four practices, in order: "Keep a session coherent", "Separate parallel work", "Save durable knowledge", "Spawn subagents". Column 1: human and robot share focused task context, with labels "Focused task" and "Related follow-up" joined by an arrow. Column 2: robot working in separate "Worktree A" and "Worktree B" windows. Column 3: robot saving a document titled "AGENTS.md", labels "Conventions", "Decisions", "Lessons". Column 4: a main robot labelled "Main agent" delegates bounded tasks to two smaller robots labelled collectively "Subagents"; arrows go down from main agent to the two subagents, and a return arrow labelled "Concise findings" goes back to the main agent. Under these drawings one unboxed caption "Keep main context lean". Illustrate separate subagent context with small document stacks beside only the subagents. Large headings aligned at top, coherent equal visual weight across four panels, no coloured panel edges or accent bars, use faint panel fills or neutral hairline separators. No decorative rays, whiskers, sparkles, radiating accent strokes, gradients, watermark, extra text, or dense shading. Do not copy the second image's text or content.
```

## meta-automation-combined.webp

The illustration pairs three reusable mechanisms with aligned examples: a
repeated-instructions prompt for dependency updates, a PR screenshot skill,
and a review-comment slash command.

```text
Use case: infographic-diagram. Create one wide landscape presentation illustration, close to 2:1, in the deck's refined editorial pen-and-ink style. Use a bright ivory #fdfaf3 canvas, very pale warm-stone #e9e5db fills, near-black #141414 text and linework, restrained gold #dac284 borders and arrows, and occasional readable dark-brown #7d6020 emphasis. Use square corners, sparse shading, serif headings, and clear sans-serif labels. Match agent-autonomy.webp for palette brightness.

Create exactly three equal, aligned vertical columns, left to right: Prompt, Skill, Slash command. Each column has a mechanism area above and its practical example below, divided by a thin gold horizontal rule. Do not add further mechanisms, an overall title, or a footer.

Upper mechanism areas: “Prompt” / “Repeated instructions”; “Skill” / “Domain know-how”; “Slash command” / “Stable shortcut”. Use simple line drawings of a document, book, and terminal.

Lower examples, aligned under their matching mechanism:

1. Prompt — title “Dependency update”. Show an instruction document labelled “update-deps.md” with the readable lines “Refresh dependencies”, “Fix compatibility breaks”, and “Run QA; prepare a draft PR”.
2. Skill — title “PR screenshot”. Show a preview browser, a captured image, and its attachment to a pull request. Label the steps “Preview app”, “Capture”, and “Attach to PR”; include “frontend-pr-screenshot”.
3. Slash command — title “Address review comments”. Show the prominent terminal command “/address-review” and the sequence “Read threads → Fix → Reply”.
Keep all wording exact, legible at slide size, and contained within its column. No extra mechanisms, examples, text, invented claims, tiny copy, overlap, rounded cards, gradients, bright colours, logos, or watermark.
```

## model-change-maintenance.webp

The illustration shows LLMs maintaining prompts, skills, and repository
guidance as models, source code, and CLI tools change. LLM robots make the
updates in all three panels. The image uses a bright ivory canvas, pale
warm-stone panels, fine near-black linework, and restrained gold accents.

```text
Edit the supplied wide three-panel presentation illustration in the deck's
editorial style, using agent-autonomy.webp as a palette reference only. Keep
all three panels and their exact headings: "LLM CHANGES", "SOURCE CHANGES",
and "CLI CHANGES". Replace every human with a friendly LLM robot. Show an LLM
updating prompts and skills after a model change; an LLM removing obsolete
read/parse/write guidance from AGENTS.md when helper.process() appears; and an
LLM replacing tool plan/build/deploy instructions in SKILL.md with tool ship.
Preserve the existing examples and causal arrows. Use a bright ivory canvas,
very pale warm-stone panels, fine near-black linework, square gold hairlines,
and restrained gold accents. Preserve subtle pale pink and sage-green
semantic fills. No people, extra wording, title, footer, saturated colours,
gradients, shadows, or watermark.
```

## constituents-of-success.webp

The equation shows four safeguards adding up to low-touch feature delivery:
quality gates, a verification harness, an independent LLM reviewer, and
self-evolving artefacts. An LLM updates prompts, skills, and repository
guidance as tools and code change. A person focuses on higher-level work and
retains oversight.

```text
Edit the supplied presentation illustration to show four safeguards adding
up to low-touch feature delivery. Preserve the quality gates, verification
harness, independent LLM reviewer/implementer loop, final delivery panel, and
bottom quality rail. Add a fourth safeguard panel labelled exactly
"Self-evolving artefacts" followed by "→ Current agent guidance". Show an LLM
robot learning from a failed check or reviewer finding and updating concise
repository guidance, prompts, or skills. Keep five panels in a balanced
left-to-right equation with plus signs between safeguards and an equals sign
before the final result. Use readable exact labels: "Quality gates" → "High
code quality"; "Verification harness" → "Verified behaviour"; "LLM reviewer"
→ "Issues surfaced early"; "Self-evolving artefacts" → "Current agent
guidance"; and "Low-touch feature delivery". Preserve the human's oversight
role in the result panel. Match the bright ivory canvas, very pale warm-stone
panels, square gold frames, near-black linework, and restrained gold accents.
Preserve the subtle pale pink findings and sage-green revised-change fills.
No extra text, dark fills, saturated colours, gradients, or watermark.
```

## agent-autonomy.webp

The tenth rule's three panels make the argument in order: a woman delegates
work to an agent, the agent advances routine work while she focuses on system
design at a drawing board, and broader autonomy brings less direct control and
a greater need for trust. The first panel shows pull-request creation, package
publishing, and container log inspection; the last panel shows the woman
actively setting autonomy, review, and scoped-access controls in one grounded
interface. Muted blue-grey and soft sage accents distinguish interface and
architecture details; the Azure logo uses its signature blue, and the trust
and oversight chips use soft green and red fills. The ivory, warm-stone, ink,
and gold palette remains dominant.

```text
Use case: productivity-visual. Create a 16:9 slide illustration in the deck's
refined ivory, warm-stone, near-black pen-and-ink, restrained-gold style, with
friendly editorial figures and clean typography. Add only a few muted
blue-grey and soft sage fills to small interface and architecture details;
keep the background, panels, and linework in the warm neutral palette. Set
panel headings in sentence case in an elegant Bodoni Moda-like serif,
near-black, matching the deck's illustration references. Use three equal, clearly
separated square-corner panels from left to right, with equal gutters, aligned
heading baselines, consistent internal spacing, and generous outer margins.
Show the same woman developer with dark curly hair and a light blouse in every
panel. Panel 1, headed "Act on your behalf": she hands a concise task brief to
a coding-agent robot. The agent independently creates a GitHub pull request,
publishes an npm package, and reads Azure container logs. Show three outcomes:
a submitted pull request, a published package version, and a short container-
log excerpt. Add readable command labels "gh pr create", "npm publish", and
"az container logs", each once. Use a recognizable taped cardboard parcel
above "agent-kit", and the small Azure ribbon logo in its signature blue by
"Azure". Place this scene high enough to leave a clear margin beneath the
command labels. Panel 2, headed "More capacity": the same
woman architects a system at a large upright drawing board with a few services
connected by arrows, while the same agent moves routine work forward beside
her. Position the robot and workflow near the heading, matching the spacing in
the first panel. Do not add a subtitle or caption. Panel 3, headed
"Less direct control":
show the woman seated at the desk, leaning forward, hand on the mouse and
actively adjusting the autonomy slider in the agent's monitor. The agent sits
beside the workstation with hands off the keyboard, waiting while she sets its
access. Keep all settings together inside the monitor: an "Agent access"
heading, the autonomy slider, a "Review required" row, a "Scoped access:
specific repos & actions" row, and "Match access to the task". Do not add a
subtitle or caption above or around the monitor. Make it clear that the human
sets these controls and the agent acts within them. Position the monitor and
workstation near the heading, matching the spacing in the first panel. Show
bottom chips "Trust ↑" on soft muted sage and "Oversight cost ↑" on soft dusty
red, with near-black text and the existing icons. Make the sequence explicit:
delegated action, visible benefit, then trade-off. Use a bright ivory canvas,
pale warm stone, near-black linework, restrained gold for fine dividers and
control marks, the few specified muted colour accents, light values, sparse
shading, and comfortably inset headings. Use the same fine, airy linework and
warm neutral shading as the deck references. No overall title,
repeated slide subtitle, footer, extra prose, crowded UI, rounded panels,
horizontal caption rules, chart axes, literal seesaw, fear imagery, gradients,
brown-dominant fills, bright colours, decorative rays, sparkles,
coffee mugs, or watermark.
```

## one-command-setup.webp

Use `devex-agentex.webp`, `one-command-setup.webp`, `session-hygiene.webp`,
and `know-thy-tools.webp` as the shared visual references. The social card is
an optional palette and typography reference. Generate a new image with the
following prompt.

```text
Use case: productivity-visual. Asset type: two-panel presentation illustration for "Improve developer experience: in practice". Use `devex-agentex.webp`, `session-hygiene.webp`, and `know-thy-tools.webp` as visual references only; use the social card only as a supplementary palette and typography reference. Create a NEW landscape 16:9 illustration matching their airy ivory and stone backgrounds, near-black fine pen-and-ink linework, restrained gold accents, simple friendly figures, square light panels, Bodoni/Didot-like serif headings, and readable Montserrat-like sans-serif body text. Avoid painterly rendering, rounded peach panels, bright decorative colours, glossy 3D, gradients, and watermark.
Primary message: a detailed manual project-setup procedure is confusing for both a human developer and a coding agent; encapsulating that procedure in make setup gives both the same simple, reliable entry point.
Composition: two equal side-by-side panels. At LEFT, heading exactly "Manual setup". A large project instruction sheet labelled exactly "Project setup" shows this detailed numbered checklist in readable dark text: "1. Install the required runtime", "2. Create a virtual environment", "3. Install project dependencies", "4. Configure environment variables", "5. Install the Git hooks", "6. Start the local services", "7. Apply database migrations", "8. Load development fixtures", "9. Check tool versions", "10. Verify the setup". Below or beside the sheet, a human developer and a friendly small robot coding agent BOTH visibly look confused and overwhelmed: furrowed brows, puzzled expressions, a few subtle question marks. At RIGHT, heading exactly "One command". Show ONE clean document labelled exactly "AGENTS.md". That document has only ONE instruction, exactly "run `make setup`". Render make setup in very legible monospace, with the lowercase word run before it; the backticks may be literal Markdown characters because this is a Markdown instruction file. No other instructions, code, checklist, or labels inside the right document. Below or beside it, the SAME human developer and the SAME robot BOTH visibly happy, relaxed, and confident, smiling with a small celebratory thumbs-up gesture. Make the contrast between both pairs of expressions unmistakable, while retaining professional editorial restraint. Keep all four characters large enough to read from the back of a room. Warm stone panels on flat ivory #fdfaf3; near-black #141414 text; gold #dac284 for fine borders and separators and dark brown #7d6020 for occasional emphasis. Text must be accurate and clear. Do not add Makefile source code, terminal code blocks, additional commands, overall slide title, a footer slogan, decorative whiskers, attention rays, or sparkles. Express confidence through the characters, without radiating accent strokes.
```

## guardrails-autonomy.webp

Two examples show infrastructure enforcing autonomy boundaries: a protected
Git branch blocks a destructive change unless required checks pass, and a VPN
gateway gives an agent access to one isolated environment at a time.

```text
Use case: infographic-diagram. Asset type: 16:9 landscape editorial illustration for a RevealJS presentation slide.
Input image: `agent-autonomy.webp` is a visual style and palette reference only; do not copy its people, composition, or content.
Primary request: illustrate how agent autonomy operates within infrastructure guardrails, using exactly two equally weighted examples.
Scene/backdrop: bright ivory (#fdfaf3) canvas, two spacious square-corner panels in very pale warm stone (#e9e5db), fine near-black pen-and-ink outlines, subtle gold (#dac284) hairlines and arrows, sparse restrained colour accents, high contrast, calm editorial teaching illustration. Match the hand-drawn technical clarity and typography of the reference.
Composition: wide 16:9, two large side-by-side panels with generous whitespace and a slim central gutter. No overall title, subtitle, caption, decorative border around the whole image, or footer. The visual should remain clear at slide size.
Left panel: show an agent represented by the same kind of friendly small desk robot, attempting an accidental destructive action on a repository's main branch. Show a protected main branch as a locked gate or branch lane, with a required workflow/check gate before changes can land, and an admin bypass route visibly closed. Make the protections clear without depicting a successful deletion. Add only these exact short labels, spelled exactly: "Protected main", "Required checks", "No admin bypass". Connect the agent's attempted change to the protected branch gate, where it is stopped.
Right panel: show a VPN/access gateway that can connect to either a production environment or a non-production environment, but only one at a time. Depict two separate isolated server environments, one labelled "PRODUCTION" and one labelled "NON-PRODUCTION"; a simple two-position selector in the middle visibly chooses one side and blocks the other side, never a bridge between them. Show the agent/robot working in non-production while production remains physically separated and inaccessible. Add only these exact short labels: "VPN", "PRODUCTION", "NON-PRODUCTION", "Choose one environment".
No additional text or labels anywhere else in the artwork. Keep typography large and precise. No logos, gradients, shadows, dark panels, dark/brown-dominant fills, painterly or photorealistic rendering, bright green checks, watermark, or slide title.
```

Final built-in image edit: brighten the canvas to ivory and make the panels
very pale warm stone; remove all foliage; replace the left-panel gate with a
Git branch diagram that labels and locks `main` while preserving the blocked
deletion, required checks, and closed administrator-bypass examples. Keep the
VPN and isolated production and non-production example unchanged.


## know-thy-tools.webp

Created with built-in image generation. The Maintain session hygiene illustration
and social card were supplied as style references, not edit targets.
Official docs and release notes were checked on 8 October 2026:
[Claude Code voice dictation](https://code.claude.com/docs/en/voice-dictation),
[Codex CLI image generation](https://learn.chatgpt.com/docs/image-generation), and
[Copilot CLI computer use](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/computer-use).
The [1 October release note](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps/)
confirms Copilot computer use is in public preview. These are illustrative
examples, not an exhaustive or exclusive feature comparison.

```text
Use case: productivity-visual.
Asset type: landscape 16:9 illustration for the "Know thy tools" slide in an engineering presentation.
Input images: `devex-agentex.webp`, `one-command-setup.webp`, and `session-hygiene.webp` are style references only; the social card is an optional typography and palette reference. Create NEW content, do not reproduce their wording or subjects.
Primary request: an elegant, memorable illustration of three example tool affordances users miss: Claude Code CLI voice dictation, Codex CLI built-in image generation, and GitHub Copilot CLI computer use. Exactly one capability per product, plus an ellipsis suggesting more to discover. Illustrate meaningful actions, not a feature table.

Style: refined pen-and-ink editorial illustration. Flat ivory #fdfaf3 canvas, warm stone #e9e5db square panels, near-black #141414 text and linework. Restrained gold #dac284 for thin borders and dividers only, dark brown #7d6020 for readable occasional emphasis text. Bodoni/Didot high-contrast serif headings and Montserrat-like sans-serif body. Spacious layout with square corners. Friendly small robot consistent with the supplied style references. No official product logos, bright colours, gradients, glossy 3D, tiny paragraphs, or watermarks.

Layout: one prominent restrained top heading exactly "Example affordances that users miss". Beneath it, three equal square-corner panels side by side with ample white space. Product names at top, feature headline below, generous expressive illustration, then a short caption and command/example.

LEFT:
Product name exactly "Claude Code CLI".
Feature headline exactly "Voice dictation".
Show a human speaking into a microphone with a simple waveform flowing into a laptop terminal prompt while a friendly robot listens. Convey speech-to-text prompt input, NOT an audio conversation with a talking assistant.
Caption exactly "Speak your prompt".
Large, clear terminal command exactly "/voice".
Small legible scope note exactly "Claude.ai sign-in + local microphone".

CENTRE:
Product name exactly "Codex CLI".
Small scope label exactly "Desktop app".
Feature headline exactly "Built-in image generation".
Show a robot and human reviewing two editorial illustration thumbnails in an app window, with a sketched revision arrow and one thumbnail transformed. The thumbnails should be abstract image assets, not extra products or additional feature examples.
Caption exactly "Generate and edit visual assets".
Readable brief prompt inside a small text strip exactly "Create a matching illustration".
No invented slash command or API key requirement.

RIGHT:
Product name exactly "GitHub Copilot CLI" (may wrap neatly).
Feature headline exactly "Computer use".
Show a robot controlling a desktop application window from a terminal, using a cursor arrow to click a visible control. An abstract slide/page with editable text can appear in the app, with no readable fake UI words.
Caption exactly "Work in GUI-only desktop apps".
Large, clear terminal command exactly "/computer on".
Small legible scope note exactly "Public preview · macOS / Windows".

BOTTOM:
A generous clearly visible ellipsis "…" on the right outside the panels, expressing that these three examples are not exhaustive.
A small release-note document icon and the exact text "Read the changelog. Discover what your tools can do." sit below the panels as an unboxed caption without horizontal rules.
No "Know thy tools" repeated inside the illustration, no slide number, no dates, no claims that these features are exclusive to these tools, no extra capabilities or marketing slogans. All text exact, legible, and well spaced for projection.
```

## Final text corrections

Apply these edits to the first generated output for each named asset.

### know-thy-tools

Final built-in image edit: remove temporary availability notes and the
desktop-only label. This supersedes those labels in the original prompt.

```text
Use case: precise-object-edit.
Edit this presentation illustration with exactly three changes:
1. Remove the small line "Claude.ai sign-in + local microphone" beneath /voice in the left panel; leave clean matching ivory space.
2. Remove the small line "Public preview · macOS / Windows" beneath /computer on in the right panel; leave clean matching ivory space.
3. Remove the small "Desktop app" label and its vertical separator to the right of "Codex CLI" in the centre panel. Centre the words "Codex CLI" above "Built-in image generation".
Keep every other element unchanged: the title "Example affordances that users miss", the three product names ("Claude Code CLI", "Codex CLI", and "GitHub Copilot CLI") and capabilities, all illustration scenes, captions, /voice, /computer on, centre example prompt, ellipsis, unboxed footer caption, panel geometry, canvas dimensions, ivory/stone palette, fine gold borders, typography, and friendly line art. Do not replace the removed labels with new text or caveats.
```

### know-thy-tools alignment

Apply this built-in edit after the caveat-removal edit above.

```text
Use case: precise-object-edit.
Edit this existing presentation illustration only for alignment and column heading sizes.
For EACH of the three bordered columns, align all contents to that column's horizontal centre: product name, feature subtitle, illustration scene as a whole, caption, and command/example box. In the centre column, centre "Create a matching illustration" within its box; remove the small decorative sparkle in that box if it interferes with centred text.
Reduce all three product-name titles and all three feature subtitles to about 85 percent of their present font sizes. Use one consistent product-name size across all columns, and one consistent feature-subtitle size across all columns. Keep their elegant serif styles and upright versus italic distinction. Put all product names on the same baseline and all feature subtitles on the same baseline; "GitHub Copilot CLI" and "Built-in image generation" should fit comfortably on one line at the smaller size. Maintain generous side margins and consistent spacing. Align the three captions to one baseline and the three command/example boxes to one baseline.
Keep the top main title exactly "Example affordances that users miss" at its current size and position. Preserve all wording verbatim: "Claude Code CLI", "Voice dictation", "Speak your prompt", "/voice"; "Codex CLI", "Built-in image generation", "Generate and edit visual assets", "Create a matching illustration"; "GitHub Copilot CLI", "Computer use", "Work in GUI-only desktop apps", "/computer on". Preserve the three illustration narratives, friendly robots and humans, ellipsis outside the panels, unboxed footer caption, canvas dimensions, ivory/stone palette, and fine gold borders. Do not add availability caveats, a Desktop app label, logos, dates, or new text. Change only horizontal alignment, consistent vertical alignment, and the requested column heading sizes.
```

## Integration checks

Define done before delegating combines task intent with observable acceptance criteria and evidence.
`define-done.webp` replaces the retired `bitter-lesson.webp` illustration; its
previous artwork and prompts remain available in Git history.

Convert selected PNG output with `cwebp -q 88` and keep the WebP in this folder.
Inspect the complete image, including all labels and arrow directions, then
render with `just render`. Check the image slides and workflow in presentation
and scroll views. Keep alternative text and speaker notes aligned with the
selected artwork. Re-run `just axe` after changing slide markup.

## Additional rule illustrations

Generated with the built-in image-generation tool. For each image below,
`devex-agentex.webp`, `one-command-setup.webp`, `session-hygiene.webp`, and
`know-thy-tools.webp` are the shared visual references; the social card is an
optional typography and palette reference. All are references only; the
outputs depict new advice. Complete prompts follow.

### prepare-codebase-for-agents.webp

```text
Use case: productivity-visual.
Asset type: NEW landscape 16:9 editorial illustration for a Quarto presentation slide about preparing a codebase before introducing coding agents.
Use `devex-agentex.webp`, `one-command-setup.webp`, `session-hygiene.webp`, and `know-thy-tools.webp` as style references only. The title card is an optional typography and palette reference. Create new artwork; do not copy reference compositions or wording.

Primary request: show that a coding agent amplifies the patterns it finds in a repository, so people should improve and clarify those patterns before scaling agent use. Make the causal point immediately legible: inconsistent conventions, duplication, shortcuts, and weak checks get repeated; clear conventions, coherent modules, and reliable checks give the agent a sound pattern to follow. Show human preparation first, then agent work.

Composition: two spacious square-corner panels side by side on a flat ivory canvas, each with one elegant serif heading. LEFT panel: a messy codebase as a tangled but recognisable map of modules, duplicated code pages, inconsistent naming, and a weak test sheet with gaps. A friendly robot follows and copies those visible patterns, producing a larger tangled map and more repeated pages. Use a few large, readable labels exactly: "Inconsistent patterns", "Duplicated code", "Weak checks". Make the echo/repetition causal and visible; no scary or destructive imagery.
RIGHT panel: a human prepares a codebase before handing it to the same friendly robot: clear module boundaries, one consistent example pattern, concise repository guidance, and reliable checks. The robot follows that example to produce matching, orderly modules. Use a few large, readable labels exactly: "Clear conventions", "Coherent modules", "Reliable checks". Human preparation must visibly happen before the robot extends the pattern.

A simple restrained arrow or bridge between the two panels can show the choice to prepare before adding more agent work. Keep the bottom area as clean ivory space, without a caption or horizontal rule.

Style: match the supplied deck references: refined editorial pen-and-ink infographic, ivory #fdfaf3 canvas, warm stone #e9e5db square-corner panels, near-black #141414 linework and text, restrained gold #dac284 for thin borders and dividers only, dark brown #7d6020 for readable emphasis. Bodoni/Didot-like serif headings and legible Montserrat-like sans-serif labels. Friendly small robot consistent with reference image 1. Spacious professional balance and clear visual hierarchy. Large exact labels readable when shown at 880 pixels wide.

Avoid: repeating the slide title or subtitle in the image, tiny paragraphs, fabricated metrics, code snippets, logos, bright colours, green ticks, gradients, glossy 3D, rounded cards, heavy shadows, extra slogans, watermarks, slide numbers, or claims that agents automatically repair technical debt. Keep the point qualified: agents tend to reproduce the patterns their repository exposes, so prepare those patterns first.
```

Final built-in image edit: remove the bottom caption and balance the ivory margins above and below the panels. Preserve all other artwork.

### define-done.webp

```text
Use case: productivity-visual. Asset type: NEW landscape 16:9 presentation illustration, about 1672 by 941 px. Use `devex-agentex.webp`, `one-command-setup.webp`, `session-hygiene.webp`, and `know-thy-tools.webp` as style references only, never as edit targets. Refined editorial infographic: flat ivory #fdfaf3 canvas, warm stone #e9e5db square panels, near-black #141414 text and fine hand-drawn linework. Restrained gold #dac284 for hairline borders and accents, dark brown #7d6020 for optional readable emphasis. Bodoni/Didot-like serif panel headings, Montserrat-like sans-serif labels. Spacious professional composition, friendly small robot and human consistent with the references. Sparse shading; no painterly or photoreal scenes, bright colours, gradients, glossy 3D, rounded peach panels, heavy shadows, watermark, slide number, or redundant overall slide title. Text must be exact and comfortably legible when shown at 880 px wide.
Primary request: illustrate defining observable success BEFORE delegating and then gathering relevant evidence. Three equal square-corner panels side by side, each with one elegant serif heading and an expressive scene.
LEFT heading exactly "State the outcome". A human hands a brief to a robot. Three large labels on brief exactly "Goal", "Constraints", "What stays unchanged". Caption exactly "Give a target, not a script".
CENTRE heading exactly "Choose the evidence". Three neatly aligned line-drawn objects: a bug with a before-and-after test report, a browser window with a human interacting with it, and a stopwatch beside two benchmark traces. Three short captions exactly "Bug: reproduce, then fix", "UI: inspect the interaction", "Performance: measure". No fabricated numbers.
RIGHT heading exactly "Check the meaning". Human and robot jointly inspect a test page next to a requirements brief; a magnifying glass connects them, not a success badge. Large caption exactly "Tests can share the same mistake".
Do not add an overall caption below the panels. Centre the three-panel composition vertically with equal ivory margins above and below it. Keep robot drawing tasteful and relevant, not occupying all the evidence space.
```

### giga-factory.webp

The illustration makes the project-level software factory visible as a
building and conveyor: a coding agent works on a repository-owned prompt,
quality gates and a verification harness check the change, and an independent
LLM reviewer inspects it before a pull request reaches the maintainer. A
feedback loop returns to an artefact-adjustment station for skills and
`AGENTS.md` when those instructions lead to mistakes. A background daemon
selects one due prompt and activates this project factory; other projects wait
for their turn.

```text
Use case: infographic-diagram. Asset type: landscape 16:9 slide illustration for a RevealJS presentation. Use `agent-autonomy.webp` as the canvas palette and linework reference and `constituents-of-success.webp` as the adjacent-slide typography and illustration reference. Depict a software factory inside one project and show how a higher-level giga-factory daemon activates that proven factory across many repositories. The factory must be unmistakable at first glance: draw one large, elegant, literal factory building with a roof, walls, visible factory floor, and conveyor belt, not merely a row of workflow boxes or a generic pipeline. At left, an unattended background daemon with a clock-and-gear process symbol scans a portfolio and automatically selects a repository-owned prompt that is due; show no person operating this schedule. A gold route carries that prompt into the large central factory. Inside the building, show the repeatable project-level factory as workstations: repository instructions and prompt enter; a clearly labelled “Adjust skills & AGENTS.md” station feeds the coding-agent robot; quality gates and a verification harness check it; an independent reviewer robot inspects it; a pull-request document exits toward a human maintainer. Draw a gold feedback arrow from quality gates or the reviewer back to the artefact-adjustment station, then a short arrow from that station into the coding flow. Keep these stations and arrows visibly inside the bounded factory building. Below or beside it, show two smaller repository icons waiting their turns, illustrating the daemon repeating the run across projects. Show one active run at a time. Emphasize that the strong, well-checked output from the project factory is what makes higher-level scheduled automation useful. Use a restrained editorial pen-and-ink style, bright ivory #fdfaf3 canvas, very pale warm-stone #e9e5db factory surfaces, near-black linework and text, subtle gold hairlines and arrows, elegant serif headings, clean sans labels, and small friendly robots and a human maintainer. Keep all large backgrounds light and legible at 880 pixels wide. Exact sparse labels: “Background daemon”, “Due prompt”, “One project’s software factory”, “Adjust skills & AGENTS.md”, “Coding agent”, “Quality gates”, “Verification harness”, “LLM reviewer”, “Verified pull request”, “Maintainer review”, “Next project”. Do not repeat the slide title or subtitle. Avoid a human operating the daemon, abstract boxes alone, a workflow-only illustration, generic server racks, dark backgrounds, saturated fills, green checkmarks, tiny paragraphs, gradients, glossy 3D, heavy shadows, logos, watermarks, extra captions, or implying that the daemon codes, checks, reviews, or merges changes.

```
