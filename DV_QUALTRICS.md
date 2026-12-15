# DVs for the pilot: copy-paste text for Qualtrics (final, 15 Dec 2026)

Agreed in the "DV's for pilot" thread (3–14 Dec): true/false + confidence 50–100% is the primary measure (Daniel,
3 Dec; probability form with clear instructions, 8 Dec); Max's norming examples in the instructions (14 Dec, Daniel:
"Yes this is a good idea about the norming"); reliability kept as a secondary measure (Tristan, 9 Dec; no objection).

## 1. Instructions, woven into the two practice items (replaces a separate instructions page)

People skip text pages, so the instructions sit on the practice pages, right above the question they explain,
and one short check makes sure the confidence scale is understood.

**Page A: short lead-in** (one screen, three lines; set the Next button to appear after 5 seconds)

> Next you will see claims that circulated online, each with a photo and the month it circulated. For each claim you
> answer three short questions. We start with two practice claims so you can get used to them.

**Page B: practice claim P1** (photo + claim as on a normal item; each question gets its explanation as the
question text, in grey above it)

- Above question 1: *"First, how reliable does this claim seem to you? 0 = not at all reliable, 100 = very reliable."*
  Then: **How reliable is this claim?** (slider 0–100)
- Above question 2: *"Then, decide whether you think it is true or false. Please don't look anything up; we want
  your own judgement."* Then: **Is this claim true or false?** (True / False)
- Above question 3: *"Finally, how likely is it that your answer is right? 50% = a pure guess, 100% = certain. For
  some claims you'll be almost certain: you can be about 100% sure that "Scientists confirm the Moon is made of cheese"
  is false. For others you can only guess: for "More grey cars than blue cars were sold in Belgium last year" you'd
  probably have no idea, so about 50%."* Then: **How confident are you that you are correct?** (slider 50–100)

**Page C: feedback on P1** (display logic on the P1 true/false answer)

> This claim was **true**. You said ${q://QID_P1_tf/ChoiceGroup/SelectedChoices} with ${q://QID_P1_conf/ChoiceNumericEntryValue}% confidence.
> In the real task you won't get feedback.

**Page D: one check question** (forced response, validation: only the correct answer lets them continue;
error message: "Not quite. 70% confidence means you expect to be right about 7 times out of 10.")

> If you answered ten claims with 70% confidence each, about how many would you expect to get right?
> ○ 3  ○ 5  ○ 7  ○ 10

**Page E: practice claim P2** (the three questions with their short names only, as on every real item)

**Page F: feedback on P2** ("This claim was **false**. …"), then: *"That's it. The real claims start now."*

(QID numbers in the piped text: insert them with Qualtrics' "Piped Text" menu, they differ per survey.)

## 2. The three questions on every item page (photo on top, claim underneath)

| # | Name | Question text | Type | Settings |
|---|---|---|---|---|
| 1 | `<id>_rel` | How reliable is this claim? | Slider | 0–100, labels "Not at all reliable" (0) and "Very reliable" (100); no default value shown; forced response |
| 2 | `<id>_tf` | Is this claim true or false? | Multiple choice, horizontal | "True" / "False"; forced response |
| 3 | `<id>_conf` | How confident are you that you are correct? | Slider | 50–100, labels "50% (a pure guess)" and "100% (certain)", show value; no default value shown; forced response |

Order on the page: reliability → true/false → confidence (confidence always right after the true/false answer).
Keep **Page timer** on every item page. (Practice pages: same three questions; see section 1 for the explanation text above each.)

## 3. Optional, one question at the end (demographics come from Prolific)

> Where would you place yourself on the political spectrum? 1 (very left-wing) to 7 (very right-wing)

Notes:
- The reliability wording is ours. If the Experiment 1 survey used different wording, copy that one instead so the two
  experiments match exactly.
- The "no looking things up" line is standard. Delete it if you would rather not include it.
