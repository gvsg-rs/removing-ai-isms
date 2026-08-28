# removing-ai-isms

A skill for Claude that detects and removes the tells that make prose read as
machine-written: negation-contrast frames, compulsive triplets, mic-drop
fragments, inflated vocabulary, doom framing, and the rest.

The premise: by 2026 everyone scrubs the famous words (delve, tapestry,
leverage), so vocabulary alone no longer gives writing away. Structure and tone
do. The skill fixes structure first, vocabulary second, tone last, and its
deepest rule is variance over avoidance: one sharp fragment is fine, five are a
signature.

## What's in it

- `SKILL.md` - the full editing pass: 13 structural tells, a vocabulary scan,
  and a three-part tone check (negativity, indirectness, manufactured drama),
  each with examples and fixes.
- `references/wordlist.md` - the vocabulary reference: flagged verbs,
  adjectives, nouns, transitions, stock phrases, and formatting habits.

## Install

**Claude Code:** copy this repo into your skills directory:

```sh
git clone https://github.com/gvsg-rs/removing-ai-isms ~/.claude/skills/removing-ai-isms
```

It loads automatically when you ask Claude to make writing "sound less like
AI," "more human," or "less generic," and before finalizing prose meant to
sound like a person. You can also invoke it directly with `/removing-ai-isms`.

**Claude desktop or claude.ai:** zip the repo contents and upload it as a
skill in Settings.

## License

MIT. Use it, fork it, fold it into your own editing skills.
