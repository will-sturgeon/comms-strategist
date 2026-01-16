# comms-strategist

A Claude Skill for strategic communications planning and evaluation.

## What It Does

This skill helps you plan and evaluate strategic communications using an 8-question framework grounded in persuasion research. It operates in two modes:

- **Planning Mode**: Build a communications strategy from scratch through guided conversation
- **Evaluation Mode**: Get a structured assessment of an existing plan with a letter grade, gap analysis, and concrete suggestions

## The Framework

| # | Question | What You're Answering |
|---|----------|----------------------|
| 1 | Theory of Change | Why will this work? |
| 2 | Outcome | What change are we seeking? |
| 3 | Power & Stakeholders | Who controls that outcome? |
| 4 | Audience | Who do we need to reach? |
| 5 | Message | What do we say? |
| 6 | Messenger | Who says it? |
| 7 | Medium | How and where? |
| 8 | Context | What shapes this moment? |

Plus stress-tests (Risk, Feasibility) and guardrails (Ethical, Coalition, Temporal) at every decision point.

## Installation

1. Download `comms-strategist.skill` from this repo
2. Install in Claude Code or Claude Desktop

## Usage Examples

**Planning Mode:**
> "Help me plan a communications strategy to get my city council to pass a climate action resolution."

**Evaluation Mode:**
> "Evaluate this comms plan: We want to raise awareness about AI safety among tech workers. We'll post on LinkedIn and Twitter, share some articles, and hope people start talking about it."

The skill will output a report card with letter grade, identify gaps, and provide concrete suggestions tailored to your specific situation.

## Research Foundation

The framework applies insights from persuasion research silently—including:

- Fear appeals and efficacy (Tannenbaum et al., 2015)
- Two-sided refutational messaging (Allen, 1991)
- Messenger credibility over demographic matching (Durantini et al., 2006)
- Identity-protective cognition (Kahan et al., 2012)
- Stages of change (Prochaska & DiClemente, 1983)
- Inoculation theory (van der Linden & Roozenbeek, 2020)

## Learn More

- **[Read the full framework](https://docs.google.com/document/d/1_RHCG14iXuD1IqbKnjYw-kyRxRwoG7RvBg_mh1ygRGU/edit?usp=sharing)** — Complete handbook with all 22 citations and detailed guidance
- **[Connect on LinkedIn](https://www.linkedin.com/in/willsturgeon/)** — I'd love to hear how you're using this

## Credits

Framework by [Will Sturgeon](https://www.linkedin.com/in/willsturgeon/), based on four years of federal policy communications work and validated against academic research on persuasion, framing, and behavior change.

## Changelog

**v1.1** (January 2025)
- Added verification step to Planning Mode — the skill now internally stress-tests its own draft plan before presenting it to you, generating critical questions to expose blind spots and revising accordingly

**v1.0** (January 2025)
- Initial release with Planning and Evaluation modes

## License

MIT License — use freely, attribution appreciated.
