---
name: lsnn_shakespeare_training_scale
description: 'lsnn on Shakespeare: 0.9-acc complaint traced to default 200-window run (0.12% of corpus) + VRAM-starved 4096,16384 topology + miscalibrated expectation; recipe with [512,2048] B=16 and held-out eval via run --learn off'
tags:
- lsnn
- training
- shakespeare
- steps
- batch
- vram
- byte-lm
- expectations
created_at: '2026-12-07T14:21:25.388020985+01:00'
---

# lsnn Shakespeare training — "acc stuck below 0.9" was a scale/expectation error (2026-12-07)

User trained `lsnn train --hidden 4096,16384` on shakespeare.txt (5,436,475 bytes) and judged
results unusable below 0.9 acc. Verified root causes, all against code:

## 1. The default run trains on 0.118% of the corpus
- `--steps` default = **200 windows** (`src/main.rs:399`), one window = window(32) × batch(1) = **32 bytes** ⇒ 6,400 bytes trained.
- One epoch over 5.4 MB = **~169,900 windows** at B=1. Judging acc after 200 windows is noise: loss was 5.4–6.4 (uniform CE = ln 256 ≈ 5.545), acc 0.105 < repeat-baseline 0.236 = net still ≈ uniform.
- Per-window acc flicker (0.06→0.47→0.06) is meaningless at 32 samples/window; read loss + run-mean, or eval held-out.

## 2. [4096,16384] is VRAM-starved on a 16 GB card
- 425.7M synapes ⇒ DELW+EPSA = B × syn × 8 B = **3.4 GB at B=1**; W adds 1.7 GB ⇒ practical **B ≤ 2**.
- Footgun: the 4-GiB batch×syn guard in `Engine::from_model` (`src/gpu.rs:670-678`) is **commented out (dead code)**; CLI still accepts B up to 32 ⇒ B=32 here would request ~109 GB and die on driver OOM. Re-enable or size by VRAM.
- Perf: ~75 ms/window at 10.5M syn (9070 XT) scales to roughly ~3 s/window at 425M syn ⇒ epoch ≈ 6 days at B=1.

## 3. 0.9 acc is the wrong bar for natural-text byte LM
- Prior 0.9+ results were on periodic toy corpora (abcabc ceiling 1.0; T11 threshold 0.5).
- Shakespeare repeat-baseline = **0.236** (majority byte). Realistic: small net acc 0.30–0.45 / loss 2–2.5; strong run ~0.5 / loss 1.5–1.8. SOTA byte-LMs ≈ 40–55% next-byte acc.
- Milestones: beat 0.236 first, watch loss slope 5.5 → 3 → 2.

## Working recipe
1. `lsnn train --source shakespeare.txt --hidden 512,2048 --batch 16 --steps 50000 --eta 0.01 --eta-out 0.004` (7.3M syn ⇒ B=16 ≈ 1.2 GB DELW+EPSA; epoch ≈ 10.6k windows ≈ 512 B/window).
2. Resume: `train --load model.lsnn` — **saved meta eta wins**; CLI eta only applies when both saved etas are 0 (`src/train.rs:293-297`).
3. Honest eval (no eval mode exists — modes are train/run/generate): hold out last 1%:
   `tail -c 54000 shakespeare.txt | lsnn run --load model.lsnn --learn off` (`--learn off` still prints tape + running acc, run.rs:449-450).
4. Only then scale to 4096,16384 with B=1–2, `--autosave-k`, multi-day epochs accepted.

Facts verified by subagent with file:line citations; baseline math and VRAM numbers computed from topology.rs block sizes.
