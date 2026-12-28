# RAG Series Step 9 — Grounded Answers (New Parts)

Citations, abstaining and measuring are already taught in **Core Module 4
lessons 09, 13, 15**, and faithfulness in **Core Module 10 lesson 04**.
This step does not recreate them. It references them and adds only the
new material from Blueprint Section 7.

## Start here

1. `lessons/00-start-here-reference-map.md` — which core lessons to reuse.
2. Six new lessons: conflicting sources, exact copying of numbers/dates/
   names, streaming with citations, showing sources in the UI, feedback
   loops, human review queues.

## Build

A cited-answer engine with a **mock extractive generator** (labelled as a
mock: it copies sentences from synthetic handbook chunks, never calls a
language model). One conflict is seeded: refund window 30 days versus
14 days. Includes conflict detection, exact-copy verifier, streaming
simulator with end-of-stream citation validation, feedback store that
converts thumbs-down into golden-set candidate eval cases, and a
review-queue router by confidence, conflict and violations.

```bash
python3 -m unittest discover -s tests -v   # 12 tests
python3 src/evaluate.py                    # writes outputs/metrics.json
```

## Measured results (synthetic)

Conflict-handling accuracy 1.0 (both values shown with citations, no
silent pick; no false conflict on warranty). Exact-copy verifier catches
5/5 seeded bad answers (invented/altered number, date, name), 0 false
flags on 3 good answers. Streamed answer round-trips byte-for-byte with
citations valid against the retrieved set. Feedback: duplicate
thumbs-down plus thumbs-up create exactly 1 eval case, gated for human
labelling. Review routing precision and recall 1.0 on 10 labelled cases.
See `outputs/metrics.json`.

## Honest limits

- Mock extractive generator only: a real LLM can paraphrase, so
  exact-copy checks must run on its output, not be assumed.
- Name detection is capitalisation-based; misses lowercase names and
  single names at sentence starts.
- Conflict detection needs structured attribute/value metadata; free-text
  contradiction detection is harder.
- Confidence values are hand-set in the mock, not calibrated
  probabilities.
