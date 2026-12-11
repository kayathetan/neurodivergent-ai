# Idea Collider

**An idea agent that doesn't give you the same ideas as everyone else's AI.**

Language models produce the most likely next idea, so AI brainstorms converge: in one experiment, stories written with GPT-4 ideas were rated more creative individually but were more similar to each other (Doshi and Hauser, *Science Advances*, 2024).

Meanwhile, across 17.9 million scientific papers, the highest-impact work combined a very conventional base with a small dose of unusual combinations, and was about twice as likely to be highly cited (Uzzi et al., *Science*, 2013).

This skill makes your agent do the second thing: throw away its obvious answers, pull mechanisms from distant fields, then graft one unusual ingredient onto something people already understand, with a reason it would work and a cheap way to test it.

## Install in Claude Code

```bash
mkdir -p ~/.claude/skills/idea-collider
cp SKILL.md ~/.claude/skills/idea-collider/
```

Then ask: "give me unexpected ideas for getting my first 100 users" or "think outside the box on this problem".

Works with any agent that supports `SKILL.md` skills.

## Full Edition

Four workflows (collide, analogy hunt, assumption flip, select and test), a 60-field domain deck with mechanisms and random-draw rules, a graded evidence reference, a worked example and Claude Code slash commands.

Get it on Agensi: AGENSI_LINK

## Licence

MIT
