<p align="center">
  <strong>🧠 stop using AI like a faster Google. make it reason like a thinking partner.</strong>
</p>

<p align="center">
  Nine agent skills that force structured reasoning, built on <a href="https://en.wikipedia.org/wiki/Yann_LeCun">Yann LeCun</a>'s research concepts:<br>
  world models, energy-based decisions, adversarial training, hierarchical representation, objective-driven AI.<br>
  Each skill turns a one-shot answer into an explicit reasoning procedure.
</p>

<p align="center">
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/SKILL.md-open_standard-blue?style=flat" alt="Agent Skills"></a>
  <img src="https://img.shields.io/badge/skills-9-blueviolet?style=flat" alt="9 skills">
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat" alt="version 1.0.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat" alt="MIT"></a>
  <a href="https://github.com/AminBlg/LeCunSkills/stargazers"><img src="https://img.shields.io/github/stars/AminBlg/LeCunSkills?style=flat&logo=github&color=yellow" alt="GitHub stars"></a>
</p>

---

> **Attribution.** These prompts are **not written by, affiliated with, or endorsed by Yann LeCun.** They were adapted from a [community thread by @heynavtoor](https://x.com/heynavtoor/status/2037543526746198083) (March 2026) that packaged nine prompts around LeCun's published research ideas — world models, energy-based models, JEPA, and objective-driven AI. This repo turns those prompts into installable, auto-triggering agent skills.

Works in every harness that speaks the [Agent Skills standard](https://agentskills.io): Claude Code, Cursor, VS Code Copilot, OpenAI Codex, Gemini CLI, Goose, OpenCode, and more. One folder per skill, no dependencies, MIT.

## 🧩 The nine skills

| Skill | LeCun concept | Use it when |
|---|---|---|
| [`lecun-world-model`](skills/lecun-world-model/SKILL.md) | World models | "What happens if…" / "why is X happening" — causal reasoning with hidden variables and second-order effects |
| [`lecun-planning`](skills/lecun-planning/SKILL.md) | Multi-step planning | Any long or multi-part answer — decompose goals and map dependencies before the first word |
| [`lecun-energy-decision`](skills/lecun-energy-decision/SKILL.md) | Energy-based models | "X or Y?" — score 5-7 options against goals and constraints, detect local minima, pick by regret minimization |
| [`lecun-self-supervised`](skills/lecun-self-supervised/SKILL.md) | Self-supervised learning | "Teach me X" — prediction exercises, misconception traps, teach-back instead of a wall of text |
| [`lecun-hallucination-destroyer`](skills/lecun-hallucination-destroyer/SKILL.md) | Grounding critique | Factual answers you'll act on — every claim labeled VERIFIED / PROBABLE / INFERRED / SPECULATIVE |
| [`lecun-hierarchical`](skills/lecun-hierarchical/SKILL.md) | Hierarchical representation | Strategy + tactics mixed — reason from civilizational forces down to this-week actions |
| [`lecun-adversarial`](skills/lecun-adversarial/SKILL.md) | Adversarial training | Before committing to a plan — steel-man the opposition, black swans, competitor response |
| [`lecun-first-principles`](skills/lecun-first-principles/SKILL.md) | First-principles tradition | When "best practice" smells like received wisdom — audit the evidence, rebuild from ground truth |
| [`lecun-objective-driven`](skills/lecun-objective-driven/SKILL.md) | Objective-driven AI | Concrete goals — scored action proposals, feedback loops, correction protocol |

## 📦 Install

```bash
npx skills add AminBlg/LeCunSkills
```

The [skills CLI](https://github.com/vercel-labs/skills) detects your agents and installs for the ones you pick. Install a single skill:

```bash
npx skills add AminBlg/LeCunSkills@lecun-adversarial
```

**Claude Code plugin**: this repo is also a plugin marketplace. Run:

```
/plugin marketplace add AminBlg/LeCunSkills
/plugin install lecun-skills@lecun-skills
```

**Claude.ai** (paid plans): download any `skills/<name>/SKILL.md`, then **Settings → Customize → Skills → Upload**.

## 🔥 The idea

Most prompts use AI as retrieval. LeCun's core critique of LLMs is that they generate one token at a time with no plan, no world model, and no calibrated uncertainty. Each skill here compensates behind the scenes with an explicit procedure:

- ❌ "Write me a marketing plan"
- ✅ Build a world model of the market, simulate interventions, predict second-order effects, flag low-confidence steps

- ❌ "Give me advice on this decision"
- ✅ Generate 5-7 options, score compatibility with goals and hard constraints, check for local-minimum traps, minimize regret

The skills trigger automatically when a matching task appears (causal question → world model, decision → energy-based analysis, plan you're excited about → adversarial attack), or invoke one by name.

## 🙏 Credits

- Prompt frameworks: [@heynavtoor](https://x.com/heynavtoor) — [original thread](https://x.com/heynavtoor/status/2037543526746198083)
- Research concepts: Yann LeCun ([A Path Towards Autonomous Machine Intelligence](https://openreview.net/pdf?id=BZ5a1r-kVsf), JEPA, energy-based models)
- Skill packaging: [AminBlg](https://github.com/AminBlg)

MIT. See [LICENSE](LICENSE).
