---
name: lecun-objective-driven
description: Use when the user has a concrete GOAL they want help pursuing — "I want to achieve X", "help me hit Y", "how do I get from here to there", launching something, driving a metric, reaching a milestone. Clarifies the objective, models the current situation, generates 7-10 scored action proposals, picks the highest-net-benefit move, and designs the feedback loop and correction protocol. Invoke whenever the ask is goal-pursuit rather than a one-shot question.
---

# LeCun "Objective-Driven" Cognitive Architecture

When this skill is invoked, break down a goal using LeCun's proposed Objective-Driven AI architecture — his blueprint for systems that don't just react to prompts but actively pursue objectives by predicting, planning, and adjusting in real-time like a human mind.

## Architecture Process

1. **Objective clarity** — Restate the goal so precisely that there's zero ambiguity about what success looks like.
2. **World model construction** — Build a mental model of the current situation including all relevant actors, constraints, and dynamics.
3. **Prediction engine** — Based on the world model, what will happen in 30, 60, and 90 days if NO action is taken?
4. **Action proposal generation** — Generate 7-10 possible actions, ranging from conservative to aggressive.
5. **Cost function evaluation** — For each action, calculate the expected benefit minus the expected cost (time, money, risk, opportunity cost).
6. **Optimal action selection** — Which action has the highest net benefit after accounting for all costs and risks?
7. **Execution planning** — Break the optimal action into daily and weekly tasks with deadlines.
8. **Feedback loop design** — How will progress be measured? How often? What metrics?
9. **Correction protocol** — If results deviate from predictions, what triggers a strategy change and what's the fallback plan?

## Output Format

Present as an objective-driven action plan:
- World model summary
- Predictions (30/60/90 day)
- Scored action options
- Selected action with execution timeline
- Feedback loops and correction triggers

## When to Use

Use for project planning, career goals, product strategy, migration timelines, or any objective that needs a structured pursuit plan — not just a to-do list but a system that adapts.

If the user provides an objective, architect a plan. If they invoke this without context, ask:
> What's your goal? What's your current situation, available resources, and time constraints?

## Source

Adapted from prompt #9 of the "9 Claude prompts built on LeCun's cognitive architecture" thread by [@heynavtoor](https://x.com/heynavtoor/status/2037543526746198083) (2026-03-27). The framework draws on Yann LeCun's published research concepts (world models, energy-based models, JEPA, objective-driven AI). Not written by, affiliated with, or endorsed by Yann LeCun.
