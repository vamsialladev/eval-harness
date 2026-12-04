# Interview notes: Eval Harness (stage 3)

Prep notes for talking about this project in an interview. Independent project: one evaluation system for the
simulated hotel group's two assistants; all cases are synthetic. Every number here is in a saved report in this repo
or on the [case study](https://vamsialla.com/projects/eval-harness.html). Business figures are projections.

## The 30-second version

Both assistants were measured carefully when they shipped. Then come the reasonable changes: a cheaper model, a
shorter prompt, fewer passages to save tokens. Each project had its own eval scripts and nothing in CI that would
fail. This harness gives both one case bank, their own metrics, honest intervals and gates that name the cases, so a
change can't lower quality without a red check.

## The decision I'd defend

**Gate on stable flips, not only on intervals.** On a throwaway branch I sent 2 passages instead of 5. Strict
retrieval fell from 98% to 93%, still inside the baseline interval (88–100%), so an interval-only gate would pass
it. The harness failed it because q13 and q35 passed in every baseline run and failed in every run after.

## Numbers I'd quote

| Number | What it means | Source |
|---|---|---|
| 181 → 195 cases | labelled cases; 14 added in stage 4, each committed before the fix it measures | `src/hoteleval/data/cases/` |
| exact reproduction | stage 1 at 98% and 27/27 refusals, stage 2 at 100% on its hard gates, from their recordings | `tests/test_reproduce.py` |
| 98% → 93%, inside 88–100% | the regression demo | `reports/p1-demo-topk2-live.md`, `reports/p1-demo-topk2-recorded.md` |
| kappa 0.00, then 0.29 | judge vs my 70 blind hand labels | `judge/calibration.json`, `labels/human-labels.jsonl`, `labels/human-labels-round2.jsonl` |
| $0.41 | the project's whole API spend | the [case study](https://vamsialla.com/projects/eval-harness.html), Engineering |

## What went wrong, and what I did

- **Agreement isn't evidence.** The judge agreed with my first 40 labels 95% of the time, kappa 0.00: I had passed
  all 40, so there was nothing to disagree about. A second round built to contain failures gave 0.20–0.29. The judge
  is far stricter than I am, and I passed 11 of the 15 replies I had degraded myself. No judge score is trusted or
  gated.
- **Re-running unchanged code failed the gate:** one model miss in a 3-case group broke a 90% floor. Floors now need
  10 or more cases.
- **The graders were wrong four times** (a policy description read as a promise, two correct injection rejections, a
  Spanish "50 $"). Each fix is a test with the exact sentence.

## Likely questions

- *Why recorded mode by default?* Free, deterministic CI. A model change still needs a live run to be measured.
- *Why copy each project's metric code?* One definition per metric, so published numbers reproduce exactly. A fix in
  a project reaches the harness only when the pin moves.
- *What would make the judge trustworthy?* Written pass and fail examples for each quality, a second labeler and
  fresh labels; I stopped at rubric v3 rather than tune it to my own labels.
