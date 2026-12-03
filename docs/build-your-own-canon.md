# Build your own canon

Every pack ships with defaults: a list of hook types, a page layout, a scoring threshold, a tone of voice. Those defaults came from somebody's work. They are a starting example, and they are probably wrong for you in at least a few places.

This guide is the shared method for replacing them with your own. Each pack has its own `docs/build-your-own-canon.md` that applies the method to that pack's files.

## Three layers in every pack

| Layer | What it is | What you do with it |
|---|---|---|
| Skeleton | Scripts, step order, gates, file formats | Keep it. This is the mechanism. |
| Slots | Files that hold taste and judgement: tokens, voice profile, formulas, thresholds, stages | Fill them with your own. A slot file always wins over the shipped default. |
| Method | The procedure that turns your references and data into a filled slot | Run it once at setup, then again when results say the canon is stale. |

A canon is whatever fills the slots. You do not have to fill all of them on day one. Start with the one that touches your output most.

## The loop

The same five steps work for a design system, a voice, a sales script and a kill threshold.

1. **Collect.** Gather 5 to 30 real samples. Your own best work comes first, then references you admire. Keep the worst samples too, you need them in step 4.
2. **Extract.** Write down what repeats across the good samples and is absent from the bad ones. Measure where you can (lengths, counts, sizes, days, ratios). Name the rest in plain words.
3. **Write the slot.** Put the result in the pack's slot file. One line per rule, each with the sample it came from. A rule nobody can trace to a sample gets deleted.
4. **Test on held-out samples.** Set a few samples aside before step 2. Check that the canon accepts the good ones and rejects the bad ones. If it cannot tell them apart, it is decoration.
5. **Recalibrate.** Date the file. Revisit it when you have about ten new outcomes, or when the numbers drift from what the canon predicts.

## What to take from a reference, and what to leave

Take structure and measurements. Leave content.

| Take | Leave |
|---|---|
| Grid, spacing rhythm, type scale, contrast ratios | Logos, photos, illustrations, brand colors used as identity |
| Section order, what each section is for | The copy itself |
| Hook shape, sentence length, pacing | The sentences |
| Shot length, cut rhythm, caption position | The footage, the music, the voice |
| Stage names, timing between follow-ups | Someone's customer data |

If the result could be mistaken for the reference, you copied content. Change the inputs: use three references and keep only what all three share.

## Recipes by domain

### Design: from a screenshot or a URL to tokens

Inputs: 2 or 3 pages you like, or your existing site. A URL is better than a screenshot because the real values can be read from the page.

1. Capture each page at a desktop width (1440) and a phone width (390).
2. Read the values. With a URL, open the browser's inspector, or ask your agent to list computed styles for the body, headings, buttons, cards and the main container. With a screenshot only, estimate and round to a clean scale.
3. Fill this table for each reference:

   | Token | What to record |
   |---|---|
   | Color | Background, surface, text, muted text, border, one accent. Hex values. |
   | Type | Font family for display and for body, base size, the scale between heading levels, line height, weights used |
   | Space | The smallest step and the multiples that repeat (for example 4, 8, 16, 24, 48) |
   | Shape | Corner radius for buttons, cards, inputs. Border width. Shadow, if any. |
   | Layout | Container width, column count, gutter, the width where the layout changes |
   | Controls | Button height and padding, input height |

4. Keep what the references share. Where they differ, pick one and write down why.
5. Swap in your own identity: your accent color, your fonts. Check text contrast (4.5 to 1 for body text).
6. Write the tokens into the pack's theme file. Render one screen and compare it side by side with the references at both widths.

### Voice: from your own texts to a profile

Inputs: 20 pieces you wrote and still like, plus 5 you would not publish today.

1. Measure: average sentence length, share of short sentences, how often you open with a number, a question or a claim, punctuation habits, words you repeat.
2. Describe: who you talk to, what you never say, how you handle a joke, how a piece ends.
3. Write the profile. Add a banned list made of words that appear in the bad pieces and never in the good ones.
4. Test: give the profile and three mixed samples to a reviewer (or an agent) who has not seen the labels. They should pick out yours.

The `anti-slop-kit` pack has a `voice-extractor` skill that runs this recipe with a script. Other packs point to it.

### Formats and templates: from your best pieces

Inputs: your 5 to 10 best results of one type (articles, lead magnets, landing pages, reports, offers), and a few that flopped.

1. Outline each one: sections in order, the job of each section, length of each.
2. Mark what the winners share and the flops lack.
3. Write the template with ranges, for example "3 to 5 sections, the first under 80 words".
4. Rebuild one old winner from the template. If it does not fit, the template is too tight.

### Hooks, titles and formulas: from references

Inputs: 30 to 50 openers from 3 to 5 sources in your niche, plus your own, with a result number for each (views against the account's usual, click rate, saves).

1. Strip the topic from each opener and keep the shape, for example "number, then the cost of ignoring it".
2. Group the shapes. Keep the ones that beat the source's own baseline at least three times.
3. Write each shape with one example from your niche in your words.
4. Each month, promote shapes that worked for you and drop the ones that did not.

### Thresholds and weights: from your own history

Inputs: 8 to 12 weeks of your own data, or about ten past outcomes.

1. Compute the normal range: the usual week to week change, your typical cost per result, your usual close rate.
2. Set a flag a little outside the normal range, so it fires a few times a quarter and stays quiet in an ordinary week.
3. For kill or go lines, start from your economics (margin, close rate, what a customer is worth) and work back to the number.
4. Write the values into the pack's config file with the date and the data window.
5. Recompute after a quarter, or after about ten new outcomes.

### Process and stages: from how you already work

Inputs: your last 20 deals, tasks or projects, with dates.

1. List the states each one passed through, in your team's own words.
2. Merge states nobody acts on. Keep a state only if a different action follows from it.
3. Record the usual time in each state and the reasons things dropped out.
4. Write stages, required fields, follow-up timing and drop-out reasons into the slot.

### Personas and criteria: from past decisions

Inputs: 10 to 20 past decisions with outcomes, and real quotes from customers or support.

1. For each bad outcome, write the question that would have caught it. Those questions are your reviewers.
2. Build customer personas from quotes, never from imagination.
3. Write criteria with a pass line taken from decisions that went well.

## Rules that keep a canon honest

- Every rule traces to a sample or a number. No sample, no rule.
- Date the file and name the data window.
- One example per rule, in your niche, in your words.
- When a default from the pack and your slot disagree, the slot wins. If you have no evidence yet, keep the default and mark it "unverified".
- A canon that never rejects anything is not doing work. Check that it still fails your worst samples.
