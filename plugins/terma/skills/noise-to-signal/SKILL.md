---
name: noise-to-signal
description: Use when turning loose spoken or scattered material into something a person can act on — a voice memo, a transcript of a call, a brain dump, a pile of notes or ideas after a meeting. Concerns weighting by what matters rather than by how many words it got, in the vocabulary of the project at hand, for both the person who said it and someone who was not inside their head. Trigger on "digest this memo", "distill these notes", "what did we actually decide", or a pasted or attached transcript to summarise. Do NOT use for cleaning up a transcript verbatim, for summarising a document that is already structured, or for minutes where every item must be recorded in order.
---

# Noise to Signal

Speech is not weighted by importance. People spend the most words on whatever
they are still working out, on whatever they feel strongly about, and on
asides, while the thing everything hangs on gets one sentence. A digest that
follows word count reproduces the ramble with the "um"s taken out. The job is
to find the structure the speaker would draw if they had time, and to rebuild
the material around it.

## Find the spine before you sort

Ask what the other topics hang off. Usually one subject is the reason the
conversation happened, and the rest are pieces of it, preconditions for it, or
things it brought up. The speaker often says so directly, and that steer
outranks anything you would infer: "the salient thing was X, and the CI stuff
is attached to it" decides the order of the whole digest. When there is no
steer, infer the spine and say you inferred it.

Lead the digest with the spine, stated in a paragraph, then present each area
as part of it. Group by area of concern, not by order of speaking: speech
circles back, and one idea is spread across three moments.

## Signal is relative to the project

The same sentence is signal in one repository and noise in another. Read the
material against the work it is about. Use the project's own words for things
(its name for a component, a person's real name, the glossary's term), and
check the spelling against the repo rather than guessing. Machine transcription
mishears exactly the words that matter most: proper nouns, jargon, product
names. Correct those to the project's words in the digest, and keep the
transcript verbatim with a short list of the corrections at its top. A name
you cannot verify stays as heard, marked.

A link between something said and something already in flight (an open plan,
a known issue, a teammate's work) is worth one clause. Do not turn the digest
into research.

## Two readers

The speaker must recognise it: their ideas, at the strength they held them,
in phrasing close enough that they can see where each line came from. The
other person, or whoever receives it, was not inside the speaker's head. They
need the private shorthand expanded, half-finished thoughts either completed
from the material or left out, and context they lack supplied in a clause.
Write for the second reader and check the result against the first.

Drop what would only confuse that second reader. That means restarts,
self-corrections, apologies for the framing, tooling complaints, and
speculation the speaker abandoned in the next sentence. The speaker's own
loose ends ("I need to check my notes, there's more") belong to the speaker.
Tell them in your reply, and leave them out of a document someone else will
read.

## Never upgrade a claim

A memo mixes "we discussed", "I propose", "my understanding is" and "it'd be
nice". These are different things and the labels depend on them. "Commitment"
means it was agreed or plainly decided. "Action item" means somebody is to do
it, and you name the owner or write "owner not named". A proposal by one person
is not a joint decision, and a report of someone else's plan ("as I understand
it, Gideon will…") stays hedged and becomes a thing to confirm.

Open questions come in two kinds, and you keep them apart: those the speaker
raised, and those the material leaves unanswered that you noticed. The second
kind is useful, but it is yours, not theirs. The same goes for actions you
derive: mark them *implied, not agreed*.

## Keep the source, and point into it

The digest drops noise and the transcript keeps all of it. Split the source
into numbered sections with short titles, leave the text verbatim, and check
mechanically that no words were lost in the split. Every claim in the digest
cites the section it came from (§4), so either reader can check the
distillation against what was actually said. That citation is what lets the
speaker trust a digest that reorganised them. Material the speaker adds
later, such as an analysis or a doc, goes into the bundle as its own file and
is cited the same way rather than retyped. Give it a header that says who
wrote it, for whom and when.

## The first digest is a draft to ask back on

A ramble is thin in places that the speaker can't see. An image the speaker
used in passing ("TikTok hides its structure") becomes a principle once it is
in a heading, and it may say more than they meant. A view the speaker gives
for someone else ("Dan thinks…") may be only half of that person's view.
Who said what blurs into "we". So when you hand over the first digest, name
the places where the material was thin, ambiguous or unattributed, and ask
about them. Don't ask about things you could look up. Add each answer to the
transcript as a new numbered section, verbatim, and marked as written later.
Then revise the digest from it, so that the source still holds everything
the digest claims.

## The shape

```markdown
# <the spine, as a title>

<one line: what this is, where the full transcript is>

## The thread running through it
<a paragraph: the main subject, and how the other areas attach to it>

## 1. <area of concern>
**What was said.** <prose, with § citations>
**Commitments** — only what was agreed
**Action items** — with owners, or "owner not named"; derived ones marked
**Open questions** — raised in the conversation, then ones the material leaves open

## Not covered
<what the speaker said is missing, and the action that recovers it>
```

Leave out a label that has nothing under it. An area with no commitments
should not get an empty "Commitments: none".

## Failure modes

- **Weighting by word count.** The longest tangent becomes the first section.
- **Chronological order.** The digest follows the memo instead of the subject.
- **Promoted claims.** A musing becomes a commitment, one person's proposal
  becomes "we agreed", a hedged report becomes a fact.
- **Invented owners and dates.** Specifics that fit but were never said.
- **Transcription errors carried through.** A misheard name or term, now
  wearing the authority of a summary.
- **Private shorthand left in.** The speaker reads it fine; the recipient
  cannot.
- **Your questions passed off as theirs.** Open questions that the reader
  takes as raised in the call.
- **No way back to the source.** Without section references, the speaker
  cannot check the digest, so cannot trust it.
