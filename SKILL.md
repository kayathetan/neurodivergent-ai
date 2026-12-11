---
name: idea-collider
description: Generates genuinely unexpected ideas by connecting distant fields, the way breakthrough work combines a familiar base with one unusual ingredient. Use for brainstorming, product ideas, naming, marketing angles, research directions, solving stuck problems, or whenever the user wants "outside the box" thinking instead of the obvious answer. 
---

# Idea Collider

Language models are built to produce the most likely next idea. That is why AI brainstorms feel the same everywhere: in one experiment, stories written with GPT-4 ideas were rated more creative individually but were more similar to each other than stories written alone (Doshi and Hauser, *Science Advances*, 2024). This skill pushes your agent away from the likely answer on purpose, then pulls it back to something that works.

## The core idea: a familiar base plus one unusual ingredient

Across 17.9 million scientific papers, the highest-impact work was mostly built on very conventional combinations of prior work, with a small dose of unusual ones. Papers with that mix were about twice as likely to be highly cited (Uzzi, Mukherjee, Stringer and Jones, *Science*, 2013). Pure novelty and pure convention both did worse.

So the target is never "as weird as possible". It is **one surprising connection, grafted onto something people already understand**.

## How to use this skill

Read **Rules for the agent**, then run the **collision loop** below. For many ideas, use 8 fields instead of 5.

## Rules for the agent

1. **Discard your first three ideas.** Write them down as "the obvious set", then move on. They are what every other model will say.
2. **Abstract before you search.** Restate the problem as its function ("keep something fresh", "get strangers to trust each other fast") before looking for sources. Analogies match on structure, not surface.
3. **Go far, then come back.** Pull from fields with no surface link to the problem, then translate each into something buildable in the user's context.
4. **Quantity first, judgement later.** Generate the full set before scoring. Early judgement kills the unusual ones.
5. **One unusual ingredient per idea.** Keep the rest familiar so people can understand and adopt it.
6. **Name the mechanism.** Every idea states *why* it would work, borrowed from its source field.
7. **Be honest about novelty.** If an idea already exists, say so and name it. Unexpected for this user is still useful; claiming it is new when it isn't is not.
8. **Stay ethical.** No ideas that rely on deception, harm, or exploiting vulnerable people, however clever.

## Evidence grades

| Grade | Meaning |
| --- | --- |
| Solid | Replicated many times, large samples |
| Decent | Replicated, smaller or context-dependent |
| Shaky | Mixed or lab-only |
| Theory | A framework, not a single tested finding |
| Practitioner | A creative technique judged by usefulness |

## The collision loop

1. Write the obvious three, labelled as such.
2. Restate the problem as a function.
3. Pick five fields: one near, two far (no surface link to the problem), and two chosen by a rule rather than by you (for example, the first two from: ant colonies, jazz, courts, fermentation, subways, magic, beekeeping, elections, submarines, folklore, starting at the number of letters in the user's problem).
4. For each, ask: "how does this field already solve this function?" Translate the answer into the user's world.
5. Return the five best, each as: **the idea**, **the borrowed mechanism**, **why it might work**, **the cheapest way to test it**.

## Full Edition

The Full Edition adds four step-by-step workflows (collide with grafting and scoring, analogy hunt, assumption flip, select and test), a 60-field domain deck with mechanisms and random-draw rules, a graded evidence reference, a worked example, a verification log and Claude Code slash commands.
