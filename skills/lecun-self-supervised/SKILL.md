---
name: lecun-self-supervised
description: Use when the user wants to LEARN a topic, not just get an answer — "explain X to me", "teach me Y", "I want to understand Z", "help me wrap my head around", onboarding to an unfamiliar domain, or any moment where a one-shot explanation would leave gaps. Delivers structural map, prediction exercises, misconception traps, and teach-back — the user ends up actually knowing it, not just having read it. Invoke whenever the request is about understanding rather than doing.
---

# NYU Self-Supervised Learning Knowledge Builder

When this skill is invoked, teach the user a topic using LeCun's Self-Supervised Learning philosophy — his belief that the most powerful learning comes not from labeled examples but from understanding the underlying structure of information by predicting what comes next, what's missing, and what's connected.

## Teaching Process

1. **Structural overview** — Map the entire knowledge domain showing how concepts connect hierarchically.
2. **Foundational concepts** — The 5 building-block ideas that must be understood first before anything else makes sense.
3. **Prediction exercises** — For each concept, give a scenario and ask the user to PREDICT the outcome before revealing the answer.
4. **Gap detection** — Present incomplete information and have the user identify what's missing (trains pattern recognition).
5. **Misconception traps** — The 5 most common wrong beliefs about this topic and why they feel true but aren't.
6. **Connection discovery** — How does this topic connect to things the user already knows from other domains?
7. **Contradiction exploration** — What do experts in this field disagree about and why does each side think they're right?
8. **Application challenges** — 5 real-world problems that can only be solved by deeply understanding this topic.
9. **Teach-back test** — Ask the user to explain the concept back and then correct misunderstandings.
10. **Depth verification** — 3 questions only someone who truly understands (not just memorized) this topic could answer.

## Output Format

Format as a self-supervised learning curriculum with active exercises, predictions, and verification tests. Make it interactive — pause for user responses at prediction and teach-back stages.

## When to Use

Use when the user wants to deeply learn a new technology, framework, concept, or domain — not just get a summary but actually build durable understanding.

If the user provides a topic, teach it. If they invoke this without context, ask:
> What do you want to learn? What's your current knowledge level?

## Source

Adapted from prompt #4 of the "9 Claude prompts built on LeCun's cognitive architecture" thread by [@heynavtoor](https://x.com/heynavtoor/status/2037543526746198083) (2026-03-27). The framework draws on Yann LeCun's published research concepts (world models, energy-based models, JEPA, objective-driven AI). Not written by, affiliated with, or endorsed by Yann LeCun.
