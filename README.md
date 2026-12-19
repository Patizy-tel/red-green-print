# red-green-print

A Claude Code plugin for decisions. One agent argues for your idea, a second agent argues against it, the facts are checked in your own code, and you get one short page with the best outcome.

## Install

In Claude Code:

```
/plugin marketplace add Patizy-tel/red-green-print
/plugin install red-green-print@patizy-tel
```

Restart Claude Code if the skill does not appear straight away.

## Use

Ask in your own words:

> Have a red team and a green team debate this: add Redis and cache our parcels.

or call it by name:

> /red-green-print:red-green-print add Redis and cache our parcels

## What happens

1. Claude reads the code, numbers or documents that matter and writes a short facts page.
2. A green team and a red team, two separate agents, answer without seeing each other.
3. Claude checks in the source every fact the outcome rests on.
4. Both teams see the other side and may each name one change that makes the result better.
5. You get one printable page in `red-green-print/` in your project. It stays on your computer unless you ask to put it online.

If you say you are in a hurry, it runs one round with shorter answers.

## When to use it

Use it before something costly or hard to undo: a new feature, an architecture change, a price, a migration, a launch. For a small question Claude answers directly.

It runs up to four extra agents, so it uses more tokens than a normal answer.

## Example

Idea: "Every parcel lookup hits the database, so add Redis."

Outcome: do not add Redis. Lookups took 3 ms and were already cached. The slow part was search, at 840 ms, and it had no index. The red team also found that the existing cache could show an old status for up to 30 seconds.

(This is a made-up test project.)

## Licence

MIT. See [LICENSE](LICENSE).
