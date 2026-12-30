# red-green-print

A Claude Code plugin for decisions. One agent argues for your idea, a second agent argues against it, the facts are checked in your own code, and you get one short result in the chat with the best outcome.

![A finished result, here as a page: the outcome first, then what changed, what each team was right about, what is still open, and the next steps (made with an earlier version)](docs/example.png)

## Install

In Claude Code:

```
/plugin marketplace add Patizy-tel/red-green-print
/plugin install red-green-print@patizy-tel
```

Restart Claude Code if the skill does not appear straight away.

### Update

In a terminal, then restart Claude Code:

```
claude plugin marketplace update patizy-tel
claude plugin update red-green-print@patizy-tel
```

## Use

Ask in your own words:

> Have a red team and a green team debate this: add Redis and cache our parcels.

or call it by name:

> /red-green-print:red-green-print add Redis and cache our parcels

## What happens

1. Claude reads the code, numbers or documents that matter and saves a short facts page: your goal, what it checked, the key lines of code, what it did not check, and which earlier decisions could be reopened. If it cannot tell what you want to gain, it asks you that one question first.
2. A green team and a red team, two separate agents that can only read files, answer without seeing each other.
3. Claude checks in the source every fact the outcome rests on.
4. Both teams see the other side, say what happens if the plan forgets a case, and may each name one change that makes the result better. If that changes what will be built, one team takes a last look.
5. You get the result in the chat. If people are losing something today, that comes first. It ends with a number and a date to check that it worked. Tell Claude what you decided and it adds that to the facts page. Ask for a page if you want one to print or share: it is saved in `red-green-print/` in your project, and stays on your computer unless you ask to put it online.

The facts page, and the result page if you ask for one, can quote your code and numbers. If you do not want them in your repository, add this line to `.gitignore`:

```
red-green-print/
```

If you say you are in a hurry, it runs one round with shorter answers.

## When to use it

Use it before something costly or hard to undo: a new feature, an architecture change, a price, a migration, a launch. Claude should also run it, unasked, before it asks you to approve a plan that deletes data, changes who can see or do something, or touches code that several features share. For a small question Claude answers directly.

It runs two extra agents over two rounds, and sometimes a short last look, so it uses more tokens than a normal answer.

## Example

Idea: "Every parcel lookup hits the database, so add Redis."

Outcome: do not add Redis. Lookups took 3 ms and were already cached. The slow part was search, at 840 ms, and it had no index. The red team also found that the existing cache could show an old status for up to 30 seconds.

(This is a made-up test project.)

## Licence

MIT. See [LICENSE](LICENSE).
