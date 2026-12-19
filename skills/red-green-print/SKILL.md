---
name: red-green-print
description: Use when someone asks by name for a red team and a green team, or wants an idea debated or challenged, a devil's advocate, or a second opinion, before a decision that is costly or hard to undo (a new feature, an architecture change, a rewrite, a price, a migration, a public launch). Not for small or easily reversed choices, or general pros-and-cons questions.
---

# red-green-print

A green team argues for an idea, a red team argues against it, and the person gets one page with the best outcome. The aim is the best outcome, not a tie: one side may win outright, and "do not build it" is a valid result.

**The two teams are two separate agents.** One mind writing both sides concedes to itself and finds only what it already believed.

## Steps

1. **Facts page.** Read what matters (code, numbers, documents). Write under 250 words: the idea in the person's words, how things are today, limits, the options so far including "change nothing". Leave out which option you prefer. Mark each claim in the idea that you have not checked. Save it as `red-green-print/<date>-<slug>-facts.md`, so the person can see what both teams were told.
2. **Round 1.** Dispatch green and red in ONE message, so neither sees the other. Use the agent type `red-green-print:team`, which can only read; if it is missing, use another read-only type. Give both the full path of the facts page and of each source file, and 350 words.
   - Green: the version it stands behind, its three strongest points, the two best points against it, what would make it drop the idea.
   - Red: the real problem behind the idea, its three strongest points with a concrete moment where someone is worse off, the cheapest alternative, what it must concede.
3. **Check.** Open the source yourself for every fact that will go on the page, including each claim that something does not exist or does not happen today. Note who was right. List every fault you or a team found on the way, even one outside the idea.
4. **Candidate.** Write the one version you now think is best, shaped by both.
5. **Round 2.** Each message to a team has four parts, in this order:
   1. "You wrote in round 1:" and that team's OWN full answer. Leave this part out only when you continue the same agent with SendMessage.
   2. "The other team wrote:" and the other side's points.
   3. Your checks, and the candidate.
   4. "Accept, or name the ONE change that makes the result better. Do not agree to be polite. 180 words."

   Continue the same two agents with SendMessage and each agent's ID. If SendMessage is not in your tool list, look for it with ToolSearch (`select:SendMessage`). A new Agent call remembers nothing from round 1, whatever you name it.

   Then stop: two rounds settle it or show what is truly open.
6. **Print.** Fill in the page below.

## The page

Copy `page.html` from this skill's folder to `red-green-print/<date>-<slug>.html` in the project, fill every slot, and show the same text in the chat. Write one `<li>` per item. In the text you fill in, the title too, write `&lt;` for < and `&amp;` for &.

`<date>` is YYYY-MM-DD. `<slug>` is the idea in two to five lowercase words joined by hyphens, only a-z and 0-9, at most 40 characters: "Add Redis & cache our parcels?" becomes `redis-for-parcels`. If that name is taken, add `-2`.

It fits one printed page: at most 400 words in all, each item one sentence of at most 25 words. The file stays on this computer; put it online only when the person asks for that.

| Slot | Holds |
|---|---|
| Idea | One sentence |
| Outcome | One or two sentences: build it, build it changed, or do not |
| What changed | What the debate altered, and which team caused it |
| Green was right about / Red was right about | Up to three each |
| Still open | Disagreements, guesses, anything not checked |
| Next steps | Up to four, the first one first. A fault found on the way gets its own step |
| Teams | Two separate agents, rounds run |

## When time is short

Run the same steps with smaller limits: 150 words a side, one round. Two agents running side by side take about as long as one.

If no tool for separate agents exists here, say so in the Teams slot: "One agent argued both sides. Treat this as a weaker check."

## Size of the question

Debate what is costly or hard to undo. For a small fix, a wording choice or a question with one checkable answer, answer it directly and offer the debate.
