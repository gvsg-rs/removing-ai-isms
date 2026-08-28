---
name: removing-ai-isms
description: >-
  Detect and remove the structural, lexical, and tonal tells that make prose read
  as machine-written or off-putting ("AI-isms"). Use this skill whenever writing or
  editing prose a human will publish or send — blog posts, founder essays,
  announcements, marketing copy, newsletters, emails, LinkedIn posts, documentation,
  reports, or any first-person writing meant to sound like a person. Trigger it
  proactively before finalizing any such draft, and always when the user asks to
  make writing "sound less like AI / ChatGPT / a robot," "sound more human,"
  "remove AI-isms," "less generic," "less negative," "less dramatic," "more
  direct," or flags specific tells (em dashes, "it's not just X it's Y,"
  rule-of-three, "delve," dramatic one-liners, doom framing, indirect/negation
  phrasing, manufactured stakes). Do NOT use it for code, data, math, or when the
  user explicitly wants formal/templated output.
---

# Removing AI-isms

## Why this matters

By 2026 the surface vocabulary tells (delve, tapestry, leverage) are widely
known and easy to scrub, so everyone scrubs them. What still gives AI writing
away is **structure**: negation-contrast frames, compulsive triplets, mic-drop
fragments, performed honesty, flat rhythm. A draft can contain zero banned words
and still read unmistakably as a machine because of these patterns. So the job
is not find-and-replace on a word list — it is catching the shapes, and the
deepest fix is **variance**, not avoidance.

This is a self-editing pass. Run it on your own draft before presenting it, and
run it when a user hands you writing and asks to humanize it.

## How to run the pass

1. Read the draft once for structure, not words. Count how many times each
   structural tell below appears. Frequency is the signal — one negation-contrast
   is fine, fifteen is a signature.
2. Fix structure first (Part 1), vocabulary second (Part 2), tone last (Part 3).
   Structure is what gives writing away; tone is how it makes the reader feel.
3. **Budget the devices, don't ban them.** A single mic-drop line or one sharp
   aphorism can be excellent. The tell is density. For a typical article: at most
   two dramatic fragments, three negation-contrasts, two tricolons, one aphorism —
   spent where the argument is strongest.
4. Read the result aloud in your head. If you would not say it that way to a
   colleague, it is still off.
5. When editing someone else's work, propose changes and preserve their meaning
   and any deliberate voice — do not flatten a real stylistic choice just because
   it resembles a pattern.

## Part 1 — Structural tells (fix these first)

These survive find-and-replace and are the real giveaway.

**1. The negation-contrast frame.** "It's not X, it's Y." "Not just X, but Y."
"This isn't about X — it's about Y." The single most-cited tell.
- Tell: *"A cache isn't about speed. It's about trust."*
- Fix: state the claim directly. *"A cache is a bet that the answer hasn't changed."*

**2. The rule of three.** Listing exactly three items — adjectives, clauses,
examples — when the content doesn't have three. The model pads to three by reflex.
- Tell: *"fast, reliable, and scalable"* / *"it routes, it caches, and it protects"*
- Fix: use the number the content actually has. Break to two or four, or make it
  one specific thing. Asymmetry reads as human.

**3. The mic-drop fragment.** A short punchy sentence dropped after a longer one
for manufactured gravity. *"And that changes everything." "The result speaks for
itself."*
- Fix: fold most of them into the preceding sentence. Keep one or two, at the
  moments that carry real weight.

**4. Announced honesty / meta-commentary.** Performing candor instead of being
candid. *"Let me be clear." "To be honest." "I want to be straight with you."
"It's worth noting."*
- Fix: delete the announcement and just say the thing. The honesty lands harder
  unannounced.

**5. The grandiose closing summary.** Ending on a sweeping restatement at a higher
altitude than the piece earned. The "flower tone" conclusion.
- Fix: end on a concrete specific, or on the strongest plain line. Never open the
  last paragraph with "In conclusion" or "Ultimately."

**6. Excessive signposting.** *"Firstly… Moreover… In conclusion."* Formulaic
transitions opening each paragraph; "It's important to understand that…"
- Fix: cut most transitions. Good prose flows without traffic signs.

**7. Aphoristic reversals / chiasmus.** Cute symmetrical wisdom. *"A system that
tunes itself can tune itself into a hole."*
- Fix: one per piece at most. Cuteness reads as manufactured.

**8. Flat rhythm.** Every sentence the same medium length. Uniformity is itself a
tell, independent of any word choice.
- Fix: vary sentence length hard. Put a three-word sentence next to a
  forty-word one. Let one paragraph be a single line.

**9. No contractions / over-formality.** Uniform "it is," "do not," "cannot"
reads as composed rather than spoken. Also: no dashes, no ellipses, no minor mess —
grammatically flawless throughout is a signal, because human text has texture.
- Fix: let contractions in. Match the register to how the author actually talks.

**10. The "readers are invited to…" move.** Vague appeals to audience response.
*"This challenges us to confront…" "It invites reflection on…"*
- Fix: say what happens, not how the reader is meant to feel about it.

**11. Pronoun-echo setup.** *"Something has to choose what gets cached. That
something is you."*
- Fix: collapse it. *"In most caching, you choose what gets cached."*

**12. Hedged superlatives.** Inflating while hedging so nothing can be pinned.
*"one of the most important…" "arguably the best…" "quite possibly the…"*
- Fix: commit to the claim or cut it.

**13. Pseudo-profound simile.** *"[A] is like [B]"* reaching for depth it hasn't
earned.
- Fix: cut, or replace with a concrete mechanism.

## Part 2 — Vocabulary tells (scan and swap)

Nearly obsolete as a sole detector — but still worth a final scan. Full lists in
`references/wordlist.md`. The headline offenders:

- **Verbs:** delve, leverage, harness, utilize, streamline, underscore, foster,
  unlock, empower, elevate, navigate, embark, spearhead, ensure, facilitate.
- **Adjectives:** pivotal, robust, seamless, comprehensive, invaluable,
  groundbreaking, crucial, cutting-edge, meticulous, vibrant, notable.
- **Nouns:** landscape, realm, tapestry, synergy, testament, beacon, cornerstone,
  journey, ecosystem, treasure trove.
- **Transitions:** furthermore, moreover, consequently, notably, importantly,
  additionally, thus, hence.
- **Phrases:** "in today's fast-paced world," "it's important to note," "when it
  comes to," "at its core," "plays a crucial role," "stands as a testament,"
  "a game-changer," "navigate the complexities," "unlock the potential."
- **The interrogative-with-snap-answer:** *"The result? Fewer replicas."*
- **The manufactured-conflict opener:** *"But here's the truth…" "Here's what
  nobody's telling you…"* — usually replaceable with a plain "But."

Swapping a banned word for a fancier synonym misses the point. Replace with plain,
everyday English, or cut the sentence.

## Part 3 — Tone tells (negativity, indirectness, manufactured drama)

Separate from "does this sound like a machine" is "does this sound sour, evasive,
or overwrought." These are tone problems, and they survive even after the
structural and lexical passes are clean. Run this part last, once the prose is
already human — it is about how the writing makes the reader *feel*.

### 3a. Negativity — framing by loss, blame, fear, or pain

The tell: a sentence describes something in terms of what goes wrong, what the
reader suffers, or whose fault it is, when the same point could be made in terms
of what works or what the reader gains. Sourness is not honesty; it is a framing
choice, and the default choice should be the constructive one.

Watch for:
- **Pain/suffering words** aimed at the reader or their work: "the cache that
  hurts," "where the pain lands," "you're stuck with," "the nightmare of."
- **Blame framing:** "you got it wrong," "developers fail to," "nobody bothered
  to." Describe the situation, not the culprit.
- **Doom cadence:** a run of consecutive sentences each naming a bad outcome,
  escalating. One is context; four in a row is a threat list.
- **Deficit framing of the reader:** "you have better things to do than," "you'd
  never manage to," anything that positions the reader as put-upon or incapable.

Fix: state the same fact in terms of the mechanism or the gain. "You have better
things to do than tune eight hundred queries" → "keeping that straight across
hundreds of queries is what the system handles for you." Same point; the second
is about capability, not the reader's burden. Keep negativity only where you are
deliberately contrasting with a worse alternative (the old way, the competitor's
approach) — that is legitimate; sourness aimed at the reader is not.

### 3b. Indirectness — saying it by negation or making the reader assemble it

The tell: the point is delivered as the absence of a bad thing, or buried so the
reader has to reconstruct it. Prefer the positive, direct statement.

Watch for:
- **Promises stated as negations:** "never to surprise you," "you won't have to
  worry," "no more broken caches." Flip to the positive claim: "stays
  predictable," "handles it for you." A negation makes the reader picture the bad
  thing you are promising to avoid.
- **Defined-by-absence:** "it does more than proxy," "this isn't your usual X."
  Say what it *is*.
- **Buried lede / delayed point:** the sentence circles before it lands. Move the
  claim to the front.
- **Hedged asks and hedged claims:** "it might be worth considering," "you may
  want to." If it is worth doing, say so.

Fix: write the affirmative version and see if anything is lost. Usually nothing is,
and the line gets shorter.

### 3c. Manufactured drama — stakes the content did not earn

Covered partly in Part 1 (mic-drop fragments, aphorisms), but as a tone check it
is broader: anywhere the writing reaches for gravity, urgency, or profundity the
material does not support.

Watch for:
- **The knowing aside:** "usually while you're busy," "and it only gets worse,"
  "here's the kicker." Cut it; let the fact carry itself.
- **Editorializing adjectives:** "a beautiful hit rate," "a catastrophic miss,"
  "a staggering amount." Give the number or the plain word.
- **Announced significance:** "and this is the important part," "what matters most
  is," "the interesting bit is." If it is important, the reader will see it; the
  announcement is throat-clearing.
- **Portentous setups:** "puts us in the same place," "it all comes down to this."
  State the fact plainly.
- **Verdicts pronounced as fact:** "badly undervalued," "the only sane choice."
  Soften to an observation ("worth more than most teams give it credit for") or
  cut.

Fix: delete the reach and start on the substance. The gravity that survives is the
gravity the content actually has, which is the only kind a reader trusts.

### The tone principle

Default to the constructive, direct, plain version. Spend negativity only on the
alternative you are arguing against, never on the reader or their work. Spend drama
only where the stakes are real and rare. When in doubt, say the true thing plainly
and move on — plainness reads as confidence, and confidence is more persuasive than
emphasis.

## The one principle to remember

The deepest tell is uniformity — of sentence length, of structure, of tone. The
strongest fix is not a cleaner word list; it is **variance and specificity**.
"A flood of one-off queries" is good. "Analytics scans and admin dashboards firing
once a day" is better, and no model would have reached for it. Where a sentence is
balanced but vague, break the balance and add the fact.
