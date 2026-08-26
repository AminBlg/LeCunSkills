# LeCun Skills

Nine agent skills that force structured reasoning. Each skill turns a vague request into an explicit procedure: build a world model, score the options, attack the plan, label each claim.

The prompts come from a [thread by @heynavtoor](https://x.com/heynavtoor/status/2037543526746198083) (March 2026). The thread built nine prompts around Yann LeCun's published research ideas: world models, energy-based models, JEPA, and objective-driven AI. Yann LeCun did not write these prompts and does not endorse this repo.

The skills use the [Agent Skills standard](https://agentskills.io). They work in Claude Code, Cursor, VS Code Copilot, Codex, Gemini CLI, and other harnesses that read SKILL.md. MIT license, no dependencies.

## Install

```bash
npx skills add AminBlg/LeCunSkills
```

To install one skill:

```bash
npx skills add AminBlg/LeCunSkills@lecun-adversarial
```

Claude Code can also install the repo as a plugin:

```
/plugin marketplace add AminBlg/LeCunSkills
/plugin install lecun-skills@lecun-skills
```

For claude.ai (paid plans): download a `skills/<name>/SKILL.md` file, then upload it in Settings > Customize > Skills.

## The skills

| Skill | Use it for |
|---|---|
| [`lecun-world-model`](skills/lecun-world-model/SKILL.md) | Causal questions. Separates facts from assumptions, finds hidden variables, predicts second-order effects. |
| [`lecun-planning`](skills/lecun-planning/SKILL.md) | Long answers. Decomposes goals and maps dependencies before the first word. |
| [`lecun-energy-decision`](skills/lecun-energy-decision/SKILL.md) | Decisions. Scores 5-7 options against goals and constraints, then picks by regret minimization. |
| [`lecun-self-supervised`](skills/lecun-self-supervised/SKILL.md) | Learning a topic. Prediction exercises, misconception traps, and a teach-back test. |
| [`lecun-hallucination-destroyer`](skills/lecun-hallucination-destroyer/SKILL.md) | Factual answers. Labels each claim VERIFIED, PROBABLE, INFERRED, or SPECULATIVE. |
| [`lecun-hierarchical`](skills/lecun-hierarchical/SKILL.md) | Strategy questions. Reasons at five levels, from industry forces down to this week's actions. |
| [`lecun-adversarial`](skills/lecun-adversarial/SKILL.md) | Plans before commitment. Steel-mans the opposition, runs black-swan and competitor scenarios. |
| [`lecun-first-principles`](skills/lecun-first-principles/SKILL.md) | Received wisdom. Audits the evidence behind each belief, then rebuilds from ground truth. |
| [`lecun-objective-driven`](skills/lecun-objective-driven/SKILL.md) | Concrete goals. Generates scored action proposals with a feedback loop and correction protocol. |

Each skill triggers when a matching task appears. You can also invoke one by name.

## Credits

- Prompt frameworks: [@heynavtoor](https://x.com/heynavtoor), [original thread](https://x.com/heynavtoor/status/2037543526746198083)
- Research concepts: Yann LeCun, [A Path Towards Autonomous Machine Intelligence](https://openreview.net/pdf?id=BZ5a1r-kVsf)
- Packaging: [AminBlg](https://github.com/AminBlg)

[MIT](LICENSE).
