# Neurodivergent AI

**Your AI gives the same ideas as everyone else's. This skill makes it stop.**

Language models are trained to say the most likely thing. So when you ask for "creative ideas", you get the ideas every other founder, marketer and student got that morning. In a 2024 *Science Advances* study, stories written with GPT-4's ideas were rated more creative one by one, and more alike as a group.

I built this skill to push my agent off that path on purpose, then drag it back to something that works.

## What it does differently

**It throws away its first answers.** The obvious ideas get written down, labelled "obvious", and kept only as a baseline.

**It tries every combination.** The agent lists things your audience already trusts (familiar) and mechanisms stolen from distant fields, picked partly at random so it can't choose the predictable ones (unusual). Then it tries every familiar × unusual pair and every unusual × unusual pair. Nothing is skipped for looking strange.

**It judges on fundamentals, not norms.** Each surviving idea is reduced to what must be true for it to work. "Nobody in this industry does that" doesn't count against it. "People only have so much attention" does. The agent attacks every idea, then picks one and explains why.

**Every idea comes with a reason and a test.** A borrowed mechanism, the norm it ignores, and the cheapest way to find out if it works.

## Why a familiar base wins

Brian Uzzi and colleagues looked at 17.9 million scientific papers. The most-cited work was mostly conventional, with a small dose of unusual combinations, and that mix was about twice as likely to be a hit. Pure novelty did worse. So the agent tries the wild unusual × unusual pairs too, but judges them by the same standard.

## Try it

```bash
mkdir -p ~/.claude/skills/neurodivergent-ai
cp SKILL.md ~/.claude/skills/neurodivergent-ai/
```

Then ask your agent:

- "Give me ideas for getting my first 100 users that nobody else would try"
- "My course has a week-two drop-off. Think outside the box"
- "Find me a marketing angle my competitors haven't used"

Works with Claude Code and any agent that supports `SKILL.md` skills.

## Full Edition

The free skill runs a quick 18-combination loop. The Full Edition runs the full 68-combination collide with a written first-principles judge, plus an analogy hunt (borrow a solution from a field that already solved your problem's structure), an assumption flip for crowded markets, a select-and-test workflow, a 60-field deck with random-draw rules, the graded research behind each step, and Claude Code slash commands.

Get it on Agensi: AGENSI_LINK

## About the name

It's named for thinking that refuses the default path. The method comes from creativity research (cited in the skill with evidence grades), not from a model of any neurotype.

Made by [Kaya Tan](https://kayatan.dev). MIT licence.
