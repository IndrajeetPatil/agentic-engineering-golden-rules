# Golden Rules for Agentic Engineering

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/agentic-engineering-golden-rules/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/agentic-engineering-golden-rules/actions/workflows/build-presentation-python.yaml)

This presentation distils ten golden rules for agentic engineering: using coding agents to boost productivity without compromising quality.

1. Prepare the codebase for agents
2. Improve developer experience
3. Set deterministic quality gates
4. Define done before delegating
5. Maintain session hygiene
6. Know thy tools
7. Make agentic artefacts self-correcting
8. Automate repeated agent work
9. Identify and remove bottlenecks
10. Give your agents more autonomy

Before the rules, a three-tab diagram maps the LLM, agent, tool-calling loop, harness, desktop interface, and model provider across Anthropic, OpenAI, and GitHub Copilot. The Copilot example uses Claude to distinguish the model developer from the service providing access.

The closing “Reward” section shows how a reliable project-level software factory can support automation across a portfolio. “Constituents of success” covers its quality gates, verification harness, independent LLM review, and self-evolving artefacts; “A software giga factory” shows a background daemon activating these factories across repositories, illustrated by [llm-dependabot](https://github.com/IndrajeetPatil/llm-dependabot).

The slides can be seen here:<br>
<https://www.indrapatil.com/agentic-engineering-golden-rules/>

<a href="https://www.indrapatil.com/agentic-engineering-golden-rules/" target="_blank" rel="noopener noreferrer">
<img src="media/social-media-card.png" alt="Title slide reading Golden Rules for Agentic Engineering" width="600"/>
</a>

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The visual design is inspired by [Rossini Caviar](https://rossinicaviar.com/): an ivory page, warm stone panels, near-black ink, gold reserved for hairlines, high-contrast [Bodoni Moda](https://fonts.google.com/specimen/Bodoni+Moda) headings, and small tracked [Montserrat](https://fonts.google.com/specimen/Montserrat) labels, the same typefaces the site uses. All illustrations in the deck are AI-generated and use the same ivory, stone, ink, and gold palette. See [DESIGN.md](DESIGN.md) for the layout and tokens, and [media/README.md](media/README.md) for illustration prompts.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/agentic-engineering-golden-rules/issues).
