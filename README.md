# Cold Outreach Editor

A folder-based editor that reviews cold outbound copy for founder-led B2B sales: first-touch emails,
LinkedIn connect notes, post-accept DMs, reply-bumps, and breakups. Drop the folder into a Claude
project and Claude becomes the editor.

**It does not rewrite your draft.** It points at the lines that fail, explains why they fail for your
specific reader in their specific seat, and hands the problem back to you.

That constraint is the whole design. An editor that supplies the fixed line has taught you nothing
and has quietly taken over your voice. You paste it, you send it, you get a reply, and you cannot
reproduce the result next week.

---

## What it looks like

A real finding from a review of a first touch to a VP of Revenue Operations whose company had just
been through layoffs:

```
[L1] "about 12% of the team based on what I'm seeing"
     Surveillance tell, and a sourcing admission on top of it.
     You have told her you researched her layoffs and you are showing your
     work. "Based on what I'm seeing" also concedes the number might be
     wrong, to a person who knows the real one. If it is off by three
     points she stops reading at that clause.
     → The trigger can shape every sentence without ever being stated.
       Write the paragraph again with no number, no date, and no reference
       to having noticed anything.
```

Compare that to what most AI review produces:

```
Your opening could be more engaging and personalized to grab attention.
```

Three sentences, zero information, applies unchanged to any draft ever written. The difference
between those two outputs is what this repo is.

---

## Quickstart

1. Drop this folder into a Claude project, or point Claude at the directory.
2. Set up the house voice layer (below). Skippable for a first run.
3. Paste a draft with four facts:

```
Touch: 1
To: Priya Raman, Head of Revenue Operations, Northwind Logistics
Trigger: new CFO appointed six weeks ago
Ask: a fifteen-minute look

Subject: ...
Hi Priya,
...
```

Those four facts are not bureaucracy. Without them the editor cannot tell a decorative trigger from
a load-bearing one, or a seat error from a deliberate choice, and it will produce exactly the generic
feedback this whole thing exists to prevent. Leave them out and it asks once, then reviews with its
assumptions stated at the top so a wrong one is visible rather than buried.

## What you get back

```
VERDICT: SEND / REVISE / START OVER
[What your reader concludes, in one sentence]

WORKING: [What to protect, one line]

[L1] "<your line, quoted>"
     <the failure, named>
     <why it costs you, with this reader>
     → <a question or constraint, handed back>

BIGGEST LEVER: [The single fix that most changes the outcome]
```

Severity is triaged, not listed flat. **L1** means do not send. **L2** means it is sendable and will
be ignored, which is where most real findings live. **L3** is polish, capped at three. The editor
caps itself at six findings total, because a review with twelve gets nothing fixed.

## Pointing it at your company

`reference/house-voice.md` is the **only** company-specific file. Everything else is universal to
cold outreach.

```bash
cp reference/house-voice.TEMPLATE.md reference/house-voice.md
# fill in every [INPUT: ...] marker
```

To move this editor to a different company, swap that one file and change nothing else.

Filled in, it catches positioning errors: the wrong category, the words that accuse in your domain,
a candor register that does not match the trigger. Left blank, the editor judges by craft alone,
which still works, and it will tell you the voice layer is unconfigured rather than inventing a style
guide for you.

The template asks for the *reasoning* behind each rule, not just the rule. That is deliberate. A rule
without its reason produces findings a writer cannot argue with or learn from.

> `reference/house-voice.md` is **gitignored**. Your positioning, kill-lists and proof points are
> competitive information, and this repo is public. The ignore rule means a filled-in copy cannot be
> committed by accident.

---

## Files

| File | Its one job |
|---|---|
| `identity.md` | Who the editor is, what it reviews, what it refuses |
| `rules.md` | How it critiques. The critique-not-rewrite discipline, intake, triage, output contract |
| `examples.md` | Five worked reviews, including a good and a bad version of the same finding |
| `reference/failure-modes.md` | The catalogue: fifteen ways cold outreach fails, weighted |
| `reference/sequence-map.md` | The job of each touch, so a bump gets judged as a bump |
| `reference/ai-tells.md` | The mechanical pass. Deliberately weighted lowest |
| `reference/house-voice.TEMPLATE.md` | The blank company layer |

Each file does one job. That is the point of the structure: you can read any one of them without the
others, and you can change the failure catalogue without touching how critique gets delivered.

## How it decides

Two passes. First it reads the draft once **as the recipient**, at their speed, in their seat, on a
phone, with no interest in you, and writes down what that person just concluded. Then it goes line by
line. Every finding has to trace back to something that damaged the first pass, which is what stops
it from reporting rule violations that did not actually cost anything.

The failure catalogue is weighted on purpose:

- **F1 to F5** decide whether the email *works* (accusation, surveillance tells, seat error,
  decorative trigger, wrong-sized ask)
- **F6 to F10** decide whether it gets a *reply*
- **F11 to F15** decide whether it *feels human*

Machine tells rank last. That ordering is the actual expertise in this repo. A rich vein of easy
word-choice notes is the most common way a review misses that the trigger was decorative, and a
reviewer who leads with em-dashes and "leverage" will feel productive while leaving the email dead.

## Known limits

- **One draft at a time.** Batch-level problems like subject-line variety across forty emails need
  the batch, and the editor will ask for it.
- **It does not check your targeting.** If the prospect should not have been on the list, no rewrite
  fixes that. The editor flags it once and moves on.
- **It has opinions**, formed by reply data in B2B software sales. If your market genuinely rewards a
  thirty-minute ask in a first touch, say so in the house voice file and argue with it when it is
  wrong. An editor you cannot argue with is not an editor.

---

## Origin

Built to the interpretable-context methodology from the ICM course Weekly Comp #9 ("The Editor"):
folders as architecture, each file doing one job, portable between projects. The companies and people
in `examples.md` are invented.

## License

MIT. See `LICENSE`.
