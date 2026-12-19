---
name: red-green-print
description: Use when someone asks for a red team and green team, pros and cons, a debate, devil's advocate or a second opinion on an idea, or is about to commit to something costly or hard to undo (a new feature, an architecture change, a price, a migration, a public launch).
---

# red-green-print

A green team argues for an idea, a red team argues against it, and the person gets one page with the best outcome. The aim is the best outcome, not a tie: one side may win outright, and "do not build it" is a valid result.

**The two teams are two separate agents.** One mind writing both sides concedes to itself and finds only what it already believed.

## Steps

1. **Facts page.** Read what matters (code, numbers, documents). Write under 250 words: the idea in the person's words, how things are today, limits, the options so far including "change nothing". Leave out which option you prefer. Mark each claim in the idea that you have not checked.
2. **Round 1.** Dispatch green and red in ONE message, so neither sees the other. Both get the facts page, the source files, read-only orders, and 350 words.
   - Green: the version it stands behind, its three strongest points, the two best points against it, what would make it drop the idea.
   - Red: the real problem behind the idea, its three strongest points with a concrete moment where someone is worse off, the cheapest alternative, what it must concede.
3. **Check.** Open the source yourself for every fact the outcome rests on. Note who was right.
4. **Candidate.** Write the one version you now think is best, shaped by both.
5. **Round 2.** Send both teams the other side's points, your checks and the candidate: "Accept, or name the ONE change that makes the result better. Do not agree to be polite." 180 words. Then stop: two rounds settle it or show what is truly open.
6. **Print.** Fill in the page below.

## The page

Copy `page.html` from this skill's folder to `red-green-print/<date>-<idea>.html` in the project, fill every slot, and show the same text in the chat. It fits one printed page. The file stays on this computer; put it online only when the person asks for that.

| Slot | Holds |
|---|---|
| Idea | One sentence |
| Outcome | One or two sentences: build it, build it changed, or do not |
| What changed | What the debate altered, and which team caused it |
| Green was right about / Red was right about | Up to three each |
| Still open | Disagreements, guesses, anything not checked |
| Next steps | Up to four, the first one first |
| Teams | Two separate agents, rounds run |

## When time is short

Run the same steps with smaller limits: 150 words a side, one round. Two agents running side by side take about as long as one.

If no tool for separate agents exists here, say so in the Teams slot: "One agent argued both sides. Treat this as a weaker check."

## Size of the question

Debate what is costly or hard to undo. For a small fix, a wording choice or a question with one checkable answer, answer it directly and offer the debate.
