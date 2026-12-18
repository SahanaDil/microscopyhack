# Challenge 2.4: Reverse Engineering a 300 keV TEM Column

**Team:** SahanaDil  
**Entered Levels:** `L1`, `L2`, `L3`

## Challenge source (organizers)

Official starter kit: [christophys/MLM3_Challenges](https://github.com/christophys/MLM3_Challenges)

| Level | Scope (organizers) | Starter path |
|-------|--------------------|--------------|
| **L1** | Projection system (diffraction / intermediate / projector lenses, image deflectors; 18 params) | [`titan_column_L1`](https://github.com/christophys/MLM3_Challenges/tree/main/titan_column_L1) |
| **L2** | L1 + objective, C3, mini-condenser, beam deflectors (33 params) | [`titan_column_L2`](https://github.com/christophys/MLM3_Challenges/tree/main/titan_column_L2) |
| **L3** | Whole column + C2-aperture height and lens hysteresis (52 params) | [`titan_column_L3`](https://github.com/christophys/MLM3_Challenges/tree/main/titan_column_L3) |

This repo is our **SahanaDil** submission to [Machine Learning for Microscopy Hackathon 3](https://kaliningroup.github.io/mic_hackathon_3/) (Dec 15–17, 2026): filled-in `solve.py` for each level above, plus practice scores and showcase docs.

## In plain language

A 300 keV transmission electron microscope (TEM) is like a giant upside-down flashlight: instead of light, it shoots electrons through a stack of magnetic lenses and steering coils onto a camera.

You are given the **factory blueprint** (where every lens and deflector *should* be). Inside the sealed simulated column, manufacturing defects have slightly shifted, twisted, or weakened those parts — and you **cannot open the column** to look.

**Your job:** write `solve.py` that turns control knobs, takes up to **3,000** test images, and reports for every hidden part:

1. A best-guess number (position / width / strength), and  
2. How sure you are (`well` / `coarse` / `not` identifiable).

**Levels unlock more of the column (bottom → top):**

| Level | In plain terms | Hidden params |
|-------|----------------|---------------:|
| **L1** | Bottom magnifying lenses + image steering | 18 |
| **L2** | L1 + objective near the sample + upper condensers / beam steering | 33 |
| **L3** | Whole column, including top aperture height and magnetic “memory” (hysteresis) | 52 |

**How scoring works (after the hackathon, on secret seeds):**

- **Accuracy (~60%)** — how close each guess is to the true value.  
- **Interval score (~40%)** — you also submit an uncertainty (±σ). Narrow bars only help if the truth actually lands inside them; overconfident wrong intervals are punished.  
- Labels are checked against what is physically knowable (Cramér–Rao / identifiability).

Your code may set lenses and deflectors, insert a gold cross-grating “ruler,” and call `acquire` for noisy camera images — but it must **never** peek at hidden ground truth during the blind acceptance gate.

## Our method (technical)

Our solver (`titan_column_L1/solve.py`, `titan_column_L2/solve.py`, `titan_column_L3/solve.py`) reconstructs hidden as-built optical-column parameters and calibrated uncertainty intervals inside the **3,000-acquisition** budget with **zero runtime access to hidden ground truth** (`truth()` is never used by the acceptance gate).

1. **Spatial quality gate** — Acquire cross-grating images; extract `log_mag` and rotation via spatial normalized cross-correlation (NCC); drop low-contrast / non-finite reads.
2. **Prior-normalized z-space** — Parameters are fit as \(z = (\theta - \theta_{\mathrm{nom}}) / \sigma_{\mathrm{prior}}\) with fixed absolute finite-difference Jacobian steps (\(h = 10^{-3}\)).
3. **Two-stage damped Gauss–Newton**
   - **Stage 1:** Camera / rotation observables (bypass non-convex caustic ridges).
   - **Stage 2:** Re-introduce magnification (`log_mag` + empirical `c_mag` offset) to lock gains and axial positions.
4. **Level-aware measurement**
   - **L1:** Joint mag+rot lock only.
   - **L2 / L3:** Cam-only centroids when condenser misalignment kills grating contrast; stronger grating shots (0.5 s, binning 4) when contrast survives. L3 design capped to **50** settings.
5. **Honest uncertainty & safety**
   - Posterior from Fisher \((J^\top J + I)^{-1}\), scaled by \(\max(1, \chi^2_\nu)\).
   - Identifiability labels (spec): `well` if \(\sigma/\sigma_{\mathrm{prior}} < 0.10\), `coarse` if \(< 0.50\), else `not`.
   - Reported \(\sigma\) floored at \(0.40\,\sigma_{\mathrm{prior}}\) for interval robustness.
   - Blind fallback to the public nominal design if `cost/set`, `max|z|`, or the **45-minute** wall-clock guard (`FIT_WALL_S = 2700`) triggers.

## Benchmark summary (Seed 3)

| Level | Outcome | Total | Accuracy | Interval | Notes |
|-------|---------|------:|---------:|---------:|-------|
| **L1** | ACCEPT | **0.415** | 0.380 | 0.467 | 35/37 usable · ~3 min |
| **L2** | REJECT → nominal | **0.438** | 0.397 | 0.500 | 53/69 usable · 83/3000 acq · 61 min |
| **L3** | wall-clock → nominal | **0.425** | 0.386 | 0.484 | 50/50 capped · 60/3000 acq · 46 min |

Practice: L1 seeds 1–10 mean total ≈ **0.449**; Seed 9 accepted at **0.554**.

## CLI usage

Graded (organizers start the column-oracle server):

```bash
cd titan_column_L1    # or titan_column_L2 / titan_column_L3
python solve.py --level L1 --seed <secret> --url http://127.0.0.1:8790 --out L1_<secret>.json --team "SahanaDil"
```

Local practice:

```bash
cd titan_column_L1
python solve.py --level L1 --seed 3 --local --out ../L1_3.json --team "SahanaDil"
cd ..
python -m mlm3.column_oracle.score L1_3.json
```

The three `solve.py` copies are kept in sync (same solver + level branching). Optional Streamlit wrapper: `streamlit run app.py` (presentation only — **not** used by grading). Hosted deploys auto-hide **Run calibration** when `mlm3` is missing or `READ_ONLY=1`.

## Local Streamlit dashboard

```bash
streamlit run app.py   # http://localhost:8501
```

Verified against disk (**18/18** exact match on `adaption_logs.csv` ↔ `L1_3.json`). Screenshots from the local run:

**L1 Seed 3 — dashboard overview (ACCEPT 0.415)**

![Streamlit L1 overview](docs/streamlit_l1_overview.jpg)

**L1 Seed 3 — Scores & budget**

![Streamlit Scores & budget](docs/streamlit_scores_budget.png)

**L3 Seed 3 — Digital twin tab (WALLCLOCK_NOMINAL 0.425)**

![Streamlit L3 digital twin](docs/streamlit_l3_digital_twin.png)

**Pipeline figures** (also shown inside the Digital twin tab):

![Digital twin schematic](docs/microscope_digital_twin.png)

![Seed 3 trajectory](docs/fig1_seed3_trajectory.png)

## Adaption Labs (showcase only)

**Not used by grading** — no Adaption calls inside `solve.py`.

### Visualize

Uploaded `adaption_logs.csv` to [Adaption Visualize](https://adaptionlabs.ai/app) for failure-mode exploration.

Key takeaway: runs that hit **max|z| = 6** never ACCEPT; staying below 6 is where ACCEPT appears.

![Final outcomes by highest z](docs/adaption_outcomes_by_max_z.png)

![Stage-two cost vs runtime](docs/adaption_cost_vs_runtime.png)

![Accuracy vs interval by gate](docs/adaption_accuracy_vs_interval.png)

![Runtime vs overall score](docs/adaption_runtime_vs_score.png)

![Usable settings vs score](docs/adaption_usable_vs_score.png)

### AutoScientist (Tiny) — TEM alignment copilot

Fine-tuned a small diagnostic copilot on 1000 Challenge-2.4 SFT pairs (gate rules, max|z|, L1 vs L2/L3, wall-clock).

| Field | Value |
|-------|-------|
| Model | `Qwen/Qwen3.5-2B` |
| Run ID | `2a1d7c2d-07c9-4ff5-9b3e-28a6a40b36d2` |
| Dataset ID | `ba5e6a59-a98e-4934-82eb-9b93610ceb30` |
| Best win rate | **0.535** |
| Status | succeeded |

## Repository layout (graders)

| Path | Role |
|------|------|
| `titan_column_L1/solve.py` | Graded L1 entrypoint |
| `titan_column_L2/solve.py` | Graded L2 entrypoint |
| `titan_column_L3/solve.py` | Graded L3 entrypoint |
| `L{1,2,3}_3.json` | Seed-3 practice submissions (dashboard) |
| `adaption_logs.csv` | Verified run log (18/18 disk match) |
| `app.py` | Optional read-only / local dashboard |
| `docs/streamlit_*` | Local Streamlit screenshots |
| `docs/adaption_*.png` | Adaption Visualize charts |

**Team repo:** https://github.com/SahanaDil/microscopyhack (private until judging).
