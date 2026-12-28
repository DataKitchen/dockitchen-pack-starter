# starter-pack

Three reviewers, a meta-reviewer, a plain voice and an answer-page template for DocKitchen: general writing
guidance that fits most teams' first documents.

A DocKitchen content pack: Markdown and YAML only. Nothing in it runs.

## What it holds

- Reviewer `starter-pack:reviewers/business-reader`: reads as someone who decides whether the piece gets their
  team's time. Asks why it matters, what it costs and what to do next.
- Reviewer `starter-pack:reviewers/technical-reader`: reads as someone following the text step by step. Checks that
  every claim is accurate, specific and complete enough to act on.
- Reviewer `starter-pack:reviewers/line-editor`: reads sentence by sentence for clarity, structure and rhythm.
- Judge `starter-pack:judges/meta-reviewer`: reads every reviewer's points and picks at most three to act on, facts
  before style.
- Voice `starter-pack:writers/plain`: short sentences, everyday words, the point first, and no invented facts.
- Template `starter-pack:answer-page`: one question answered in 40 to 60 words, then the detail, then an FAQ. It
  uses the plain voice, all three reviewers and the meta-reviewer.

Every reviewer answers the same way: at most seven numbered points, each tagged [high], [medium] or [low], quoting
the words it means.

## Use it

In a DocKitchen workspace (0.7 or later), add it by this repo's address:

```
dockitchen pack add https://github.com/DataKitchen/dockitchen-pack-starter
```

Its items then appear in the pickers as `starter-pack:...`. Start a page with:

```
dockitchen new my-answer --template starter-pack:answer-page
```

## Make it yours

Copy a reviewer or the voice into your workspace's `personas/` and change it there, or fork this repo and share your
own pack. See [Share a pack](https://datakitchen.github.io/dockitchen/how-to/share-a-pack/).

## Licence

CC-BY-4.0; see LICENSE. The text is adapted from the examples that ship with DocKitchen
(https://github.com/DataKitchen/dockitchen), written by the same copyright holder.
