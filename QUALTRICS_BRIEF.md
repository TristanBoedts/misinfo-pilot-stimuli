# Pilot: Qualtrics set-up (for the person building the survey)

Hi,

Here's the set-up for the pilot. Everything you need is in this folder (`05_pilot_final/`).

**Files**
- `pilot_pool_160.csv`: the 160 items. Columns you need: `id` (e.g. T01, F23), `batch` (1–4), `claim_shown` (the text to
  show; it already ends with the month the claim circulated, e.g. "(January 2025)"), `photo_file`. Ignore the other columns.
- `batch_1.csv` … `batch_4.csv`: the same items split by batch (40 each: 20 true, 20 false). Batch 1 = T01–T20 and
  F01–F20, batch 2 = T21–T40 and F21–F40, and so on.
- `Photos/`: one image per item, named by `id` (T01.jpg …), plus P1.png and P2.png.
- `practice_items.csv`: two practice items (P1, P2), same format, shown to everyone before the test.

**Flow**
Prolific ID → consent → instructions → 2 practice items → test block (40 items) → demographics → debrief → Prolific
completion code.

**The test block: 4 batches, one per person**
- Make 4 blocks, one per batch (40 items each: 20 true, 20 false; see the `batch` column).
- Randomizer in the survey flow: present **1 of the 4 blocks**, with **"Evenly Present Elements"** ticked, so each batch
  gets the same number of people.
- Inside each block: randomise the order of all 40 items, per person.
- Save the batch number as embedded data (`batch`).

**Each item = one page**
Photo on top, `claim_shown` underneath, then three questions (all forced response). The exact wording and settings
are in `DV_QUALTRICS.md`, section 2: build one item page with those, then copy it for every item (so the wording
only has to be typed once). Add a **page timer** to every item page. I'll add the instructions page myself.

**So the data can be matched to items**
- Name the questions after the item: `T01_rel`, `T01_tf`, `T01_conf`, etc.
- In the export, tick "export display order" (or "randomized viewing order"), so we know the position of each item. We use
  it to check whether people get better during the task.

**Debrief**
Show the false claims from the person's own batch, with "this is false" (display logic on `batch`).

**Launch**
Soft launch with ~20 people first. We'll set Prolific's estimated time from their median time, then open the rest
(~250 people, or ~300 if we switch to 5 batches of 32: I'll send a new file in that case).

Thanks!
Tristan
