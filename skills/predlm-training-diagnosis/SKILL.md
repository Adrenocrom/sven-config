---
name: predlm_training_diagnosis
description: 'Why predlm (lm/) training shows accuracy 0.000 and noise readouts — the abcabc e2e fixture has zero adjacent repeats so the repeat prior is wrong by design, and steps_per_window=4 in eval/chat is shorter than the reflex relay''s 4-step latency; plus the e-prop miss tail depresses the only structured pathway.'
tags:
- snn
- predlm
- byte-lm
- training
- diagnosis
- reflex-latency
- eprop
- corpus
created_at: '2026-12-03T13:47:10.186614253+01:00'
---

# predlm training diagnosis — why accuracy is 0.000 / readout is noise (2026-12-03)

Verified against `lm/src/*.rs`, `lm/tests/e2e.rs`, `lm/corpus_demo.README.md`, `snn/shaders/snn.wgsl`, and the persisted `lm/target/*.txt` transcripts.

## Primary cause — the smoke transcripts use a corpus with NO adjacent repeats

The persisted train/eval transcripts (`windows 80`, `repeat-byte host baseline 0.000`) were produced by `lm/tests/e2e.rs::smoke_train_and_eval_transcripts_are_persisted` from the **in-Rust fixture** `fixture_corpus()` (`e2e.rs:33-40`): `"abcabc"`×8 + `"\nthe novel segment introduces bytes!XYZ\n"` + `"abcabc"`×4 = 112 bytes, capped to 80 windows. That fixture has **zero** `stream[p+1]==stream[p]` pairs, so:

- `repeat_byte_baseline` = 0.000 is **correct**, not a bug.
- The innate reflex prior (`identity[b]→reflex[b]→readout[b]`, both 0.9) predicts "next = last byte", which is **wrong on every window** of `"abcabc"` (after `a` comes `b`, never `a`). So a *perfectly working* relay yields accuracy 0.000. The 0.000 is the prior functioning, not a broken relay.

The repeat-friendly corpus is `lm/corpus_demo.txt` (81 bytes, `aaaa... bbbb...`, baseline **0.538**, 78 windows) — it was NOT used for those transcripts. `corpus_demo.README.md` documents the 0.538 baseline and 78 windows.

**Rule:** before judging predlm accuracy, check which corpus produced the transcript and compare against ITS printed baseline. On a no-repeat corpus the repeat prior scores ~0 by construction.

## Secondary cause — `steps_per_window = 4` is below the reflex relay's latency

The engine's minimum signal latency is **1 step + delay** per hop, and `deliver` runs AFTER `integrate` within a step, so each hop costs **2 steps**. The relay is two hops (identity→reflex→readout), so the earliest readout spike from an identity spike at step `s` lands at **step s+4**. A 4-step window (steps 0–3) therefore records **zero** reflex spikes — only the 2-step direct `sensory→readout` (block 7) noise survives.

Where `steps_per_window = 4` is set: `e2e.rs:61` and `e2e.rs:259` (eval), and `chat_e2e.rs` (all chat arms, lines 93/161/188/212/247/278). Train smoke uses the default 20.

Consequence: eval/chat readouts are pure block-7 noise — ~13 readout neurons get 1 spike each, all tie, and `readout_byte` breaks ties to the LOWEST byte (`readout.rs:15-22`), producing the observed confusions `'a'→\x02`, `'c'→\x00`, `'c'→\x05` and the control-byte gibberish chat replies. **Fix: use `steps_per_window ≥ 8` (ideally 20) everywhere so the reflex can reach the readout.**

## Tertiary — the e-prop learning signal is incoherent on a miss-heavy corpus

Under rule 1 (`dw = eta·reward·elig`, eta 0.005, cap 0.05·w_max):
- The **−1 miss tail** depresses whatever fired — the reflex path, the only structured pathway (`reflex-readout 0.9000→0.8984`). On a corpus where every window misses, every tail weakens the prior.
- The **+1 teacher phase** fires `identity[true]` at 500 Hz, potentiating `identity[true]→reflex[true]`. But at prediction time the active identity neuron is `lag1`, and on `"abcabc"` `true ≠ lag1` always — so the teacher-potentiated synapse is **silent at prediction** and cannot help. The only useful route (context→`readout[true]` via block 7) is random (~5% exist) and grows only ~0.05/tail.
- The hidden/noise pathway drifts MOST (`hidden-ei +69%`, `hidden-readout +91.9%`, `sensory-readout +35.1%`) — reward-only e-prop strengthens whatever fires, i.e. the noise.

## Ruled out — homeostasis is NOT the primary cause

`ADAPT += homeo_gain·(TRACE_POST − homeo_target·tau_trace_post)·100`, clamped [0, 0.5]. A 600 Hz identity neuron saturates ADAPT to 0.5 (threshold ~0.45 V), but the relay inputs are 2.0 V (identity) and 0.9 V (reflex/readout) — both far above 0.45 V, so the relay is NOT quenched. Homeostasis actually *helps* by quenching the weak 0.03–0.065 V block-6/7 noise after one spike.

## Concrete fixes (ranked)

1. **Match corpus to expectation** — run against `lm/corpus_demo.txt` (baseline 0.538) or any corpus with real adjacent repeats; on `"abcabc"` the repeat prior is supposed to score 0.
2. **Raise `steps_per_window` to ≥8 (ideally 20)** in eval and chat so the 4-step relay latency fits inside the window.
3. **Evaluate the trained weights** — the eval test builds a FRESH `Init::Reflex` net (`e2e.rs:256-264`, no `load_weights`), so it never evaluates the trained model. Add `--load-weights` from the train run's `--save-weights`.
4. **Protect the reflex path from the −1 miss tail** (exclude blocks 1–2 from the −1 update) and/or boost reflex weights so the prior wins the argmax reliably.
5. **Reduce readout noise** from blocks 6/7 (lower density/weight) and replace the lowest-byte tie-break with an abstain/margin threshold.
6. **Use a supervised readout** (context one-hot → 256, cross-entropy) for a real learning experiment; reward-only e-prop with a misaligned teacher cannot build the mapping in 2 episodes.

## Uncertainty
Corpus mismatch and 4-step latency are high-confidence (directly from transcript `windows 80`/`baseline 0.000` and the engine's documented 2-step-per-hop latency). Exact train-window argmax winner (reflex vs block-6 noise) is an analytic estimate, not GPU-measured. Homeostasis numbers are analytic from `snn.wgsl:155-157`.
