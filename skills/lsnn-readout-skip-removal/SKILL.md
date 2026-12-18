---
name: lsnn_readout_skip_removal
description: 'lsnn readout-skip block removal (2026-12-10): single ReadoutMain LAST block, mend proxy len-1, savefile v4 rejection message, recomputed syn/span/guard numbers'
tags:
- lsnn
- topology
- wgsl
- eprop
- savefile
- gpu-contract
- refactor
created_at: '2026-12-10T09:49:52.994638849+01:00'
---

# lsnn readout-skip removal (2026-12-10)

`BlockKind::ReadoutSkip` ("readout-skip", kind 5) was removed from the lsnn engine. Canonical packed block list now: Input, per-layer Rec/FF/FB, and a **single `ReadoutMain` LAST block** (rows=readout=256, cols=hidden[last], dst=EXT_LAYER). WOUT stays dense over ALL hidden layers (`out_syn_count` unchanged). The 2.1 spike-skip optimization (`if (zc != 0.0)` guards in deliver/readout, T23 dense-reference rig) is unrelated and untouched.

## Mechanics to remember
- `mend` proxy: WGSL `update_eprop` uses `BLOCKTBL[(P.n_blocks - 1u) * 2u + 1u].y` (post-removal ReadoutMain IS the last block); host `gpu.rs::encode_step` eprop_span uses `topo.blocks[len() - 1].w_off`. Both changed from len-2. **Numerically identical pre/post** (old len-2 == ReadoutMain.w_off already), so GPU behavior is bit-identical.
- Savefile: VERSION stays 4 (section layout unchanged). `kind_from_name` maps `"readout-skip"` to a targeted Err: "topology.blocks: kind 'readout-skip' was removed ... retrain or regenerate the model to write version {VERSION}". Pinned by `savefile::tests::load_rejects_legacy_readout_skip_files` (builds real v4 file, swaps `"readout-main"`→`"readout-skip"` in header JSON, asserts message contains 'readout-skip'/'was removed'/'retrain or regenerate').
- tests/gpu_contract.rs `shader_source_drift_guard` gained `CT_EPROP_MEND = "BLOCKTBL[(P.n_blocks - 1u) * 2u + 1u].y"` (exactly once, inside update_eprop) and a negative pin `!SHADER_SRC_CT.contains("n_blocks - 2u")`.

## Recomputed sizes (syn = w_off-verified)
- [1024,2048]: 6 blocks; ReadoutMain 524_288@9_699_328; syn 10_223_616 ("10.2M"); eprop span 9_437_184 (UNCHANGED); osyn 786_432; eps_pairs 5_111_808.
- [512,2048,768]: 9 blocks; syn 10_616_832 ("10.6M") — **also changed the savefile `save_load_roundtrip_asymmetric` "10.7M" pin (plan missed it)**.
- [4,4]: 6 blocks; syn 2112 ("2.1K") (was 3136).
- [48,32]: syn 26_880 (= ReadoutMain 8_192@18_688 + 256·32); osyn 20_480; span 6_400 (unchanged, plan.md "6400 lanes" still right).
- [3,6]: 6 blocks; ReadoutMain.w_off = 849 ⇒ span 81 ODD — T22's odd-trailing-pair premise unchanged, only its "7 blocks" comment and len-2→len-1 changed.
- [2048×7] T26 guard fixture: syn 80_740_352; guard(b)=322_961_408+b·176_160_768; guard(23)=4_374_659_072 breach / guard(22)=4_198_498_304 under; guard(13)=2_613_051_392; EPSA binding 13·161_480_704=2_099_249_152 < 2^31−4.

## Gotchas
- Removing a packed block shifts every later pin: summary_line "blocks N", humanized syn, unit-test tables, T14 comment counts. Grep `ReadoutSkip|readout-skip` after such removals — only sanctioned mentions may remain (savefile error string + rejection test + doc removal-notes).
- Full-suite runs (`cargo test`) can show a one-off SIGSEGV of the gpu_contract test binary on this NVIDIA box (process crash, not an assertion); it did not reproduce on reruns. GPU tests serialize behind a process mutex for crash attribution; keep that convention.
