---
name: eprop_learning_rule_spec
description: 'Verified equation-level specification of e-prop (Bellec et al., Nat Commun 11:3625 2020): eligibility traces, learning signals, weight update, reward-based e-prop, constants'
tags:
- snn
- eprop
- eligibility-traces
- bellec
- bptt
- reinforcement-learning
created_at: '2026-12-02T11:37:46.276551956+01:00'
---

# e-prop spec (verified Dec 2026)

## Sources verified by direct fetch
- **Primary: Bellec, Scherr, Subramoney, Hajek, Salaj, Legenstein, Maass, "A solution to the learning dilemma **for** recurrent networks of spiking neurons", Nature Communications 11:3625 (2020), doi 10.1038/s41467-020-17236-y** (fetched full text; title is "...dilemma **for**...", NOT "of").
- arXiv:2007.10183 is a Mendelian-randomization paper (WRONG). Companion preprints: arXiv:1901.09049 ("alternatives to BPTT", earlier/related) and bioRxiv 738385 v3 (full Math verified).
- Frémaux & Gerstner 2016 (3-factor review) is Front. Neural Circuits 9:85, **DOI 10.3389/fncir.2015.00085** (NOT 2016.00085 = unrelated paper).
- Bellec 2018 LSNN paper arXiv:1803.09574; Gerstner 2018 eligibility review Front Neural Circuits 12:53.

## Core equations (Nat Commun eq. numbers)
- Eq 1: dE/dW_ji = Σ_t dE/dz_j^t · [dz_j^t/dW_ji]_local (exact factorization, proven Eqs 15-21)
- Eq 2: e_ji^t := [dz_j^t/dW_ji]_local
- Eq 3/27/28/29: ΔW^rec = -η Σ_t L_j^t e_ji^t (learning signal L_j^t = Σ_k B_jk (y - y*) [Eq4]; classification: L = Σ_k B_jk(π_k - π*_k) [Eq 29])
- Eq 4: B_jk = W^out_kj for symmetric e-prop; random: N(0,1) fixed (code: rd.randn); adaptive: mirrors W^out plasticity
- Eq 5/36: **reward-based e-prop**: ΔW^rec = -η Σ_t δ^t F_γ(L_j^t ē_ji^t), δ^t = r^t + γV^{t+1} - V^t (F_γ = exp filter Eq 12, ē_ji = F_κ(e_ji))
- Eq 37: RL learning signal: L_j^t = -c_V B_j^V + Σ_k B^π_jk (π_k^t - 1{a^t=k}) (c_V value-gradient weight)
- Eq 6/7: LIF: v(t+1) = αv + W z - z v_th, z=H(v-th), α = exp(-δt/τ_m), τ_m=20ms, δt=1ms; refractory 2-5ms, ψ=0 in refractory
- Eq 8-11: ALIF: A^t = v_th + β a^t; z = H(v-A); a(t+1) = ρ a + z, ρ=exp(-δt/τ_a); output y_k = κ y + Σ W^out z + b
- Eq 12: F_α(x^t) = α F_α(x^{t-1}) + x^t (unit-gain EMA; NOT normalized by (1-α))
- Eq 13/14: ε vector recursion ε_ji^t = ∂h/∂h ε + ∂h/∂W (RTRL form)
- Eq 22/23 (LIF): ε_ji(t+1) = F_α(z_i(t)) = z̄_i^t; **e_ji(t+1) = ψ_j(t+1)·z̄_i^t** (presyn trace × postsyn pseudoderivative; no rate sigmoid f'; ψ replaces f')
- ψ_j^t = γ_pd/v_th · max(0, 1 - |(v - A)/v_th|), γ_pd = 0.3 (code: dampening_factor)
- Eq 24/25 (ALIF): ε_a(t+1) = ψ z̄_i + (ρ - ψβ) ε_a; e = ψ(z̄_i - β ε_a)
- Eq 26: simplified ε_a = F_ρ(ψ z̄_i)
- **NO multi-timescale eligibility taus in 2020 paper.** Single α (τ_m). Multi-timescale = a separate 2023+ variant (unverified).
- Delays d: shift presyn index from t-1 to t-d in Eqs 22-25 (S1.3). B density in Nat paper not stated; code default for random e-prop uses rd.randn (dense) in Fig-3 tutorial.
- Constants (code + text): τ_a=2000ms (Fig3), ρ∈[0.995,0.9995], β≈0.07 (order ~1.7·(1-ρ)/(1-e^{−1/τ_v}) by heuristic), η=0.005 Adam batch 64, τ_out=20ms, thr=0.6, reg target 10Hz, n_ref=5, LSNN fraction 25-40%, max 12Hz framewise TIMIT, BPTT-vs-eprop: TIMIT 800/2400 LSNN; network sizes 100/300 LSNN Fig3-5.
- Loihi compute-cost number NOT in main text; separate follow-up paper needed [UNVERIFIED].
