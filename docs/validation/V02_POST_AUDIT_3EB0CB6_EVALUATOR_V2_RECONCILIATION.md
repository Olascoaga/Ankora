# Ankora `v0.2` Post-Audit External Benchmark Reconciliation on Audited `main @ 3eb0cb6` & `evaluate_comparison.py v2.0.1` (`ADR-031`, Preprint `Draft v4.0` Canonical Source)

- **Date:** 2026-11-28
- **Status:** Completed Post-Audit Full Two-Axis External Comparison Reconciliation (`ADMISSIBLE_TWO_AXIS_COMPARISON` across `3` holo `LIT-PCBA` targets `N = 780` + induced-fit cross-docking `1PRG <- 3B1M/KRC`, `1US0 <- 2FZD/TOL` + full apo `PPARG` `1PRG` `M1 FlexRes` screening `N = 180`); WSL2/WSLg Execution (`Ubuntu 24.04`, `16` CPU cores, `RTX 5050 Laptop GPU CUDA 12.8`) — Does Not Alter Frozen `v0.1` Claims in [`VALIDATION_STATUS.md`](VALIDATION_STATUS.md), Does Not Alter Historical Records `142–146`, and Does Not Substitute for Bare-Metal Linux `Gate D6`
- **Audited Ankora Source Commit:** `3eb0cb63230d8b993f0be9a06eaa46d02849be54` (`main`, post-Waves 1–3 audit remediation PRs #3–#5 including `a1d75fa`, `9af5b64`, `1454ea4`, `4a94c44`, and `9ecd895`)
- **Evaluator Version:** stdlib-only `python -S benchmarks/external_comparison/evaluate_comparison.py` **`v2.0.1`** (`EVALUATOR_VERSION = "2.0.1"`, `2,000` stratified fixed-class paired parent-bootstrap replicates, linear quantile interpolation, `seed = 20261120`, exact `pose_complex_sha256` `PoseBusters 0.6.5` matching across primary and secondary consensus rankings)
- **Pinned External Rivals (strictly isolated outside Ankora; `0` shared packages/binaries):**
  - `DrugBud-Suite/DockM8` tag **`v1.1.1`** (`3b765ea1122d01b6d3484ea25ec789f4456d8f8a`)
  - `AMDockVS/AMDockVS` tag **`v0.14.1`** (`827e80570934701344104273d795ed739df8bf09`, `ms_adtools 0.2.0`, `ms_flow 0.12.0`, `ms_env 0.4.3`, `dimorphite-dl 2.1.0`)
- **Companion Historical Records (preserved immutable):** [`V02_EXTERNAL_BENCHMARK_ESR1_ANT_VS_DOCKM8.md`](V02_EXTERNAL_BENCHMARK_ESR1_ANT_VS_DOCKM8.md) (Record `142`), [`V02_EXTERNAL_BENCHMARK_MULTITARGET_VS_DOCKM8.md`](V02_EXTERNAL_BENCHMARK_MULTITARGET_VS_DOCKM8.md) (Record `143`), [`V02_EXTERNAL_BENCHMARK_INDUCED_FIT_FLEXRES_VS_DOCKM8.md`](V02_EXTERNAL_BENCHMARK_INDUCED_FIT_FLEXRES_VS_DOCKM8.md) (Record `144`), [`V02_OFFLINE_INSTALLER_ATTESTATION_POST_BENCHMARK.md`](V02_OFFLINE_INSTALLER_ATTESTATION_POST_BENCHMARK.md) (Record `145`), [`V02_EXTERNAL_BENCHMARK_VS_AMDOCKVS.md`](V02_EXTERNAL_BENCHMARK_VS_AMDOCKVS.md) (Record `146`)
- **Governance:** [`ADR-030`](../architecture/ADR/ADR-030-rank-space-consensus-prioritization.md), [`ADR-031`](../architecture/ADR/ADR-031-external-benchmark-boundary.md), [`ADR-032`](../architecture/ADR/ADR-032-explicit-flexibility-and-pose-complex-identity.md), [`V02_EXTERNAL_BENCHMARK_PROTOCOL.md`](V02_EXTERNAL_BENCHMARK_PROTOCOL.md)

---

## 1. Purpose, Evaluator `v2.0.1` Fix & Metadata Reconciliation

Records `143`, `144`, and `146` were executed on pre-audit `codex/v0.2-dev @ 9ec95a1` under `evaluate_comparison.py v1` (`6672b98`) before Waves 1–3 audit remediation landed on `main @ 3eb0cb6` (specifically `a1d75fa` decoupling `PC-Q Core` / `PC-ECR` winning medoids from `PC-Q Neural`, `9af5b64` upgrading `evaluate_comparison.py` to `v2.0.0` with stratified fixed-class paired bootstrap and exact `pose_complex_sha256` matching, and `1454ea4` preserving `pcq_core_score` on GNINA-failed parents). To establish a single, end-to-end auditable canonical dataset for Preprint `Draft v4.0` and a permanent Zenodo evidence bundle, the entire two-axis `ADR-031` suite was re-executed from scratch on a clean detached worktree of `main @ 3eb0cb6` against freshly provisioned `DockM8 v1.1.1` and `AMDockVS v0.14.1`.

### 1.1 Real Defect Caught & Fixed During Live Re-Execution (`evaluate_comparison.py v2.0.0 -> v2.0.1`)

Live execution against real `Export v5` consensus bundles uncovered a serialization mismatch in `v2.0.0`:

- **Root cause:** `PoseComplexIdentity` defines `complex_identity_sha256` as a Python `@property`, so Pydantic `model_dump(mode="json")` in `Export v5` `record.json` emits the canonical identity fields (`receptor_pdbqt_sha256`, `receptor_flex_pdbqt_sha256`, `flex_residue_keys`, `pose_sha256`, `pose_flex_sidechains_sha256`, `parent_compound_id`, `chemical_state_id`, `conformer_id`, `source_engine`, `source_pose_rank`) without a literal `"complex_identity_sha256"` key. While primary `consensus_summary.csv` rows carried the precomputed `pose_complex_sha256` column, `_load_secondary_consensus_entries` in `v2.0.0` only checked `complex_payload.get("complex_identity_sha256")`, causing secondary rankings (`pcq_core_score`, `pc_ecr_score_inv_sigma`) to fail closed with `PB (0/0)` on real bundles.
- **Fix (`v2.0.1`):** Added stdlib-only `_derive_pose_complex_sha256` in `benchmarks/external_comparison/evaluate_comparison.py` mirroring `canonical_contract_sha256` on `PoseComplexIdentity`, bumped `EVALUATOR_VERSION = "2.0.1"`, and added a live-structure regression test in `backend/tests/test_audit_d5_d7_exports_and_verifier.py` (`14/14` targeted pytest, `ruff`, `python -S scripts/check_v02_installer_budget.py`, and `8/8` real `Export v5` bundles verified with 100% distinct per-ranking `PoseBusters 0.6.5` match).

### 1.2 Sealed Cohort Manifests & `ESR_antago` Metadata Correction (`ADR-031 §3`)

Re-auditing the exact sealed `cohort_manifest.json` files (identical `split_identity_sha256` across Records `142–147`, `grouping_strategy = "parent_and_murcko_scaffold"`, `seed = 20261120`, `0` shared parents and `0` shared scaffolds across Calibration/Confirmation) corrected a transcription slip in Record `143`'s `ESR_antago` header table:

| Target (`PDB`) | Split SHA-256 (prefix) | Calibration (`40%`) | Locked Confirmation (`60%`) | Flagged Decoy-Bias Properties (`/6`) | Correction vs. Record `143` |
| --- | --- | --- | --- | --- | --- |
| **`ESR_antago`** (`5UFX`) | `33cb058cfaa44733` | `200` (`35A / 165I`, **`58`** scaffolds) | `300` (`53A / 247I`, **`292`** scaffolds) | **`['molecular_weight', 'clogp']`** (`2/6`) | Corrected from Record `143` (`['clogp']`, `167`/`248` scaffolds) |
| **`TP53`** (`3ZME`, `ZN 313`) | `c7c7d5ded4ec30aa` | `200` (`26A / 174I`, `47` scaffolds) | `300` (`38A / 262I`, `296` scaffolds) | **`[]` (`0/6` unbiased)** | Identical |
| **`PPARG`** (`3B1M`) | `6c8579abf37fe74e` | `120` (`10A / 110I`, `41` scaffolds) | `180` (`14A / 166I`, `177` scaffolds) | `['molecular_weight', 'hbd', 'hba', 'rotatable_bonds', 'formal_charge']` (`5/6`, disclosed) | Identical |
| **`PPARG` apo (`1PRG`)** | `6c8579abf37fe74e` | `120` (`10A / 110I`, `41` scaffolds) | `180` (`14A / 166I`, `177` scaffolds) | Same `5/6` disclosed split reused verbatim | Identical |

---

## 2. Headline Scientific Findings & Side-by-Side Delta Tables (`9ec95a1/v1` vs. `3eb0cb6/v2.0.1`)

Four substantive scientific findings emerge from reconciling the full suite on audited `main @ 3eb0cb6` under `evaluate_comparison.py v2.0.1`:

1. **Ankora tight reproducibility vs. unseeded `DockM8` Axis B stochastic instability:** Across two completely independent runs on identical inputs, `Ankora PC-Q Neural` reproduced tightly on both axes (3-target holo Axis A macro `0.3082 -> 0.2942`, `Δ = -0.0140`; Axis B macro `0.2827 -> 0.2778`, `Δ = -0.0049`). Fixed-input `DockM8 v1.1.1` Axis A reproduced **100.00% identically** (`0.3040 / 0.1215 / 0.1926`, macro `0.2060`; `1PRG` `0.1474`), whereas unseeded `DockM8` Axis B (`PDBFixer` + `GypsumDL` + `SMINA`) swung sharply across independent runs (`0.0707 -> 0.1786` macro; `ESR 0.1366 -> 0.2907`, `TP53 0.0702 -> 0.1409`, `PPARG 0.0054 -> 0.1042`, `1PRG 0.0688 -> 0.1206`) while still generating **`42` hypervalent carbons + `11` trivalent oxygens across `3/3` holo full receptors** (`0/3` RDKit-sanitizable; `12` hypervalent carbons inside cropped `PPARG` `prepared_receptor_pocket.pdb`). Even against `DockM8`'s higher Nov 28 realization, `Ankora PC-Q Neural` still led **`3/3` holo targets on BOTH axes** (Axis A **`0.2942`** vs. `0.2060`, `1.43×`; Axis B **`0.2778`** vs. `0.1786`, `1.56×`, macro `ROC-AUC 0.6641` vs. `0.5469`, **`ankora_preferred`** on `PPARG` raw and `PB`-valid).
2. **True independent `PC-Q Core` (`a1d75fa`):** Decoupling `core_ranking` from `PC-Q Neural`'s winning medoid removed subtle neural medoid-selection leakage (`PC-Q Core` holo macro `0.2158 -> 0.2056` Axis A, `0.2033 -> 0.2024` Axis B), while strengthening non-neural `PC-Q Core` on apo `1PRG` (`0.2870 -> 0.3099` Axis A; `0.2129 -> 0.2450` Axis B, statistically **`ankora_preferred`** over `AMDockVS Vina --flex` on **both** axes!).
3. **Full `AMDockVS v0.14.1` reconciliation (`v2.0.1`):** `Ankora PC-Q Neural` beat `AMDockVS`'s default primary engines (`GNINA rank-1 minimizedAffinity`, `Uni-Dock 1.2.0 CUDA`, `Vina 1.2.7`) by **`1.28×–1.51×`** macro `BEDROC_20` across both axes (`ankora_preferred` on `PPARG` Axis A vs. `GNINA rank-1` and `Uni-Dock`, Axis B vs. `Vina 1.2.7` raw & `PB` and `Uni-Dock` `PB`), and remained statistically **`ankora_preferred`** on unbiased **`TP53`** Axis A vs. extracted `AMDockVS GNINA CNN_VS` (`0.2706` vs. `0.1270`, **`+0.1436 [+0.0054, +0.2976]`**, `2.13×`). Conversely, extracted `AMDockVS GNINA CNN_VS` led Axis B holo macro `BEDROC_20` (`0.3256` vs. `0.2778`, `-0.0478`, `0.85×`, `0/3` `external_preferred`; Ankora still led macro `ROC-AUC 0.6641` vs. `0.6460` and unbiased `TP53` `0.2407` vs. `0.1420`) and clearly led Axis B prep (`6.4–7.1 s`) and rigid GPU `Uni-Dock` speed (`28.3–40.5 s`).
4. **Induced-fit `M1 FlexRes` superiority (`1PRG`, `1US0`, Apo `1PRG N = 180`):** Crystallographic cross-docking on `3eb0cb6` reproduced `1PRG <- KRC` unlocking at **`0.6851 Å`** (`Vina --flex`), **`1.0833 Å`** (`GNINA --flex`, `5/5` coupled `PB`-valid), and **`2.7932 Å`** (`AD-GPU --flexres`, `5/5` valid), whereas `AMDockVS v0.14.1` blocked `Uni-Dock` (`>1` torsion, `Uni-Dock#159`), lacked `--flex` in `gnina.py`, and failed OpenCL `adgpu` on WSL2. On full apo `1PRG` (`N = 180`), `Ankora 3eb0cb6 M1 FlexRes` achieved **`330/330` (`100.0%`)** `FlexRes` covalent geometry PASS and **`307/330` (`93.03%`)** coupled `E8 PoseBusters 0.6.5` PASS across all distinct ranking medoids (`163/174 = 93.68%` `PC-Q Neural` vs. `AMDockVS Vina --flex 158/180 = 87.78%`), delivering statistically **`ankora_preferred`** verdicts on Axis B `PC-Q Core` vs. `AMDockVS Vina --flex` (`0.2450` vs. `0.0956`, `+0.1495 [+0.0030, +0.3389]`) and Axis B `PC-Q Neural` vs. `AMDockVS Uni-Dock` rigid (`0.2078` vs. `0.0787`, `+0.1292 [+0.0114, +0.3042]`, `PB +0.1330 [+0.0135, +0.3092]`).

---

### 2.1 Holo 3-Target Delta Table (`N = 780`): `Ankora` & `DockM8 v1.1.1` (`9ec95a1 / v1` vs. `3eb0cb6 / v2.0.1`)

| Comparison / Target | Axis | Record `143` (`9ec95a1 / v1`) `Ank` vs. `DM8` | Reconciled (`3eb0cb6 / v2.0.1`) `Ank` vs. `DM8` | `ROC-AUC` (`3eb0cb6`) | `PB 0.6.5`-Valid `BEDROC_20` (`3eb0cb6 / v2.0.1`) | Paired `Δ BEDROC_20` (`95% CI`) & Verdict (`3eb0cb6 / v2.0.1`) |
| --- | --- | --- | --- | --- | --- | --- |
| **`ESR_antago`** (`300`) `PC-Q Neural` vs. `ECR` | Axis A | `0.3188` vs. `0.3040` | **`0.3113`** vs. `0.3040` | `0.6077` vs. `0.6452` | **`0.3114`** (`272/287`) vs. `0.2995` (`268/297`) | `+0.0073` `[-0.1666, +0.1735]` (Null) |
| **`TP53`** (`300`, `0` bias) `PC-Q Neural` vs. `ECR` | Axis A | `0.2754` vs. `0.1215` | **`0.2706`** vs. `0.1215` | `0.5305` vs. `0.5573` | **`0.2254`** (`258/281`) vs. `0.0700` (`259/293`) | `+0.1491` `[-0.0701, +0.3615]` (Null) |
| **`PPARG`** (`180`, `5` bias) `PC-Q Neural` vs. `ECR` | Axis A | `0.3304` vs. `0.1926` | **`0.3008`** vs. `0.1926` | **`0.7963`** vs. `0.5753` | **`0.3087`** (`151/168`) vs. `0.1933` (`161/177`) | `+0.1082` `[-0.0570, +0.3250]` (Null) |
| **3-Target Macro (`780`) `PC-Q Neural` vs. `ECR`** | **Axis A** | `0.3082` vs. `0.2060` (`1.50×`) | **`0.2942`** vs. `0.2060` (**`1.43×`**) | **`0.6448`** vs. `0.5926` | **`0.2818`** (`92.16%`) vs. `0.1876` (`89.86%`) | **`+0.0882`** (Ankora leads **`3/3`**) |
| **`ESR_antago`** (`300`) `PC-Q Neural` vs. `ECR` | Axis B | `0.3517` vs. `0.1366` | **`0.3452`** vs. `0.2907` | **`0.6701`** vs. `0.5113` | **`0.3479`** (`287/296`) vs. `0.3239` (`272/300`) | `+0.0545` `[-0.1719, +0.2983]` (Null) |
| **`TP53`** (`300`, `0` bias) `PC-Q Neural` vs. `ECR` | Axis B | `0.2449` vs. `0.0702` | **`0.2407`** vs. `0.1409` | **`0.5744`** vs. `0.5445` | **`0.2412`** (`265/287`) vs. `0.1894` (`267/300`) | `+0.0998` `[-0.0844, +0.2861]` (Null) |
| **`PPARG`** (`180`, `5` bias) `PC-Q Neural` vs. `ECR` | Axis B | `0.2515` vs. `0.0054` | **`0.2474`** vs. `0.1042` | **`0.7478`** vs. `0.5848` | **`0.2905`** (`161/174`) vs. `0.1077` (`162/180`) | **`+0.1431` `[+0.0260, +0.3075]` (`ankora_preferred` raw & PB `+0.1828`)** |
| **3-Target Macro (`780`) `PC-Q Neural` vs. `ECR`** | **Axis B** | `0.2827` vs. `0.0707` (`4.00×`) | **`0.2778`** vs. `0.1786` (**`1.56×`**) | **`0.6641`** vs. `0.5469` | **`0.2932`** (`93.94%`) vs. `0.2070` (`89.89%`) | **`+0.0992`** (Ankora leads **`3/3`**, `1/3` sig.) |
| **3-Target Macro `PC-Q Core` (non-neural) vs. `ECR`** | Axis A / B | `0.2158` / `0.2033` | `0.2056` / **`0.2024`** | `0.6297` / **`0.6610`** | `0.2041` (`92.37%`) / **`0.2130`** (`93.42%`) | `1.00×` Axis A / **`1.13×`** Axis B |
| **3-Target Macro `PC-ECR` vs. `ECR`** | Axis A / B | `0.2031` / `0.2159` | `0.2048` / **`0.2130`** | `0.6487` / **`0.6558`** | `0.2055` (`93.71%`) / **`0.2240`** (`94.26%`) | `0.99×` Axis A / **`1.19×`** Axis B |
| **3-Target Macro `PC-Q Neural` vs. `DockM8 RBR`** | Axis A / B | `0.3082` vs. `0.2369` / `0.2827` vs. `0.0579` | **`0.2942`** vs. `0.2369` / **`0.2778`** vs. `0.1874` | `0.6448` vs. `0.6396` / **`0.6641`** vs. `0.5447` | **`0.2818`** vs. `0.2067` / **`0.2932`** vs. `0.2130` | **`1.24×`** Axis A / **`1.48×`** Axis B (`PPARG` PB **`ankora_preferred`**) |

### 2.2 Holo 3-Target Delta Table (`N = 780`): `Ankora 3eb0cb6` vs. `AMDockVS v0.14.1` (`827e8057`, `v2.0.1`)

| Comparison (`Ankora 3eb0cb6` vs. `AMDockVS v0.14.1`) | Axis A Macro `BEDROC_20` (Ratio; vs. Rec. `146`) | Axis A Macro `ROC-AUC` | Axis A `PB`-Valid `BEDROC_20` | Axis B Macro `BEDROC_20` (Ratio; vs. Rec. `146`) | Axis B Macro `ROC-AUC` | Axis B `PB`-Valid `BEDROC_20` | Significant Per-Target Verdicts (`95% CI > 0`, `v2.0.1`) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **`PC-Q Neural` vs. `GNINA CNN_VS`** *(strict PB)* | **`0.2942`** vs. `0.2762` (**`1.07×`**; Rec. `146`: `1.12×`) | `0.6448` vs. `0.6491` | `0.2818` vs. `0.2981` | `0.2778` vs. **`0.3256`** (`0.85×`; Rec. `146`: `0.87×`) | **`0.6641`** vs. `0.6460` | `0.2932` vs. `0.3744` | **Axis A `TP53` `ankora_preferred`** (`+0.1436 [+0.0054, +0.2976]`); **`0/3` `external_preferred`** |
| **`PC-Q Neural` vs. `GNINA CNN_VS`** *(repaired `N+1` PB)* | **`0.2942`** vs. `0.2762` (**`1.07×`**) | `0.6448` vs. `0.6491` | **`0.2818`** vs. `0.2724` | `0.2778` vs. **`0.3256`** (`0.85×`) | **`0.6641`** vs. `0.6460` | `0.2932` vs. `0.3342` | **Axis A `TP53` `ankora_preferred`**; **`0/3` `external_preferred`** |
| **`PC-Q Neural` vs. `GNINA rank-1 aff.`** *(default)* | **`0.2942`** vs. `0.1954` (**`1.51×`**; Rec. `146`: `1.58×`) | **`0.6448`** vs. `0.6231` | **`0.2818`** vs. `0.2462` | **`0.2778`** vs. `0.2174` (**`1.28×`**; Rec. `146`: `1.30×`) | **`0.6641`** vs. `0.6236` | **`0.2932`** vs. `0.2711` | **Axis A `PPARG` `ankora_preferred`** (`+0.1391 [+0.0116, +0.3225]`) |
| **`PC-Q Neural` vs. `Uni-Dock 1.2.0 CUDA`** | **`0.2942`** vs. `0.2124` (**`1.39×`**; Rec. `146`: `1.46×`) | **`0.6448`** vs. `0.6273` | **`0.2818`** vs. `0.2151` | **`0.2778`** vs. `0.2155` (**`1.29×`**; Rec. `146`: `1.40×`) | **`0.6641`** vs. `0.6243` | **`0.2932`** vs. `0.2148` | **Axis A `PPARG` `ankora_preferred`** (raw & PB `+0.1442`); **Axis B `PPARG` PB `ankora_preferred`** (`+0.1154 [+0.0031, +0.2825]`) |
| **`PC-Q Neural` vs. `Vina 1.2.7`** | **`0.2942`** vs. `0.2150` (**`1.37×`**; Rec. `146`: `1.43×`) | **`0.6448`** vs. `0.6247` | **`0.2818`** vs. `0.2180` | **`0.2778`** vs. `0.1993` (**`1.39×`**; Rec. `146`: `1.42×`) | **`0.6641`** vs. `0.6193` | **`0.2932`** vs. `0.2014` | **Axis B `PPARG` `ankora_preferred`** (raw `+0.0838 [+0.0008, +0.2245]` & PB `+0.1253 [+0.0260, +0.2806]`) |
| **`PC-Q Core` (non-neural) vs. `Vina 1.2.7`** | `0.2056` vs. `0.2150` (`0.96×`) | **`0.6297`** vs. `0.6247` | `0.2041` vs. `0.2180` | **`0.2024`** vs. `0.1993` (`1.02×`) | **`0.6610`** vs. `0.6193` | **`0.2130`** vs. `0.2014` | Null across `3/3` targets |
| **`PC-Q Core` (non-neural) vs. `Uni-Dock CUDA`** | `0.2056` vs. `0.2124` (`0.97×`) | **`0.6297`** vs. `0.6273` | `0.2041` vs. `0.2151` | `0.2024` vs. `0.2155` (`0.94×`) | **`0.6610`** vs. `0.6243` | `0.2130` vs. `0.2148` | Null across `3/3` targets |

#### Per-Target Holo Single-Engine vs. `PC-Q Neural` Attribution (`3eb0cb6`, `BEDROC_20` / `ROC-AUC`)

| Target | Axis A (`Vina` / `AD-GPU` / `GNINA CNN_VS` / **`PC-Q Neural`**) | Axis B (`Vina` / `AD-GPU` / `GNINA CNN_VS` / **`PC-Q Neural`**) | `AMDockVS` Axis B (`Vina` / `Uni-Dock` / `GNINA rank-1` / `GNINA CNN_VS`) |
| --- | --- | --- | --- |
| **`ESR_antago`** | `0.3099` / `0.1741` / `0.4251` / **`0.3113`** | `0.3360` / `0.1462` / `0.3885` / **`0.3452`** | `0.2994` / `0.3278` / `0.2809` / **`0.4820`** |
| **`TP53`** (`0` bias) | `0.1598` / `0.1841` / `0.1290` / **`0.2706`** *(beats all 3 engines)* | `0.1580` / `0.2266` / `0.2174` / **`0.2407`** *(beats all 3 engines)* | `0.1349` / `0.1446` / `0.1261` / `0.1420` |
| **`PPARG`** (`5` bias) | `0.2064` / `0.1537` / `0.3182` / **`0.3008`** | `0.2152` / `0.1565` / `0.2921` / **`0.2474`** | `0.1635` / `0.1740` / `0.2452` / **`0.3527`** |

---

### 2.3 Induced-Fit Cross-Docking Unified `(Top-1, Best-of-5, Best-Valid)` Table (`3eb0cb6`)

All ligands (`KRC`, `TOL`) were generated fresh from canonical SMILES (`ETKDGv3 + MMFF94s`, zero crystal-conformer leakage) and evaluated strictly in place (`in_place_rmsd`) against coupled `(receptor_rigid + moved_flex_sidechains)` PDBs under `PoseBusters 0.6.5`:

| System | Platform & Mode | Engine | Top-1 RMSD (Å) | Top-1 Coupled `PB` | Best-of-5 Raw / Valid RMSD (Å) | Valid (`/5`) | Top-1 Gatekeeper RMSD (Å) |
| --- | --- | --- | ---: | --- | ---: | ---: | --- |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** *(9 chi torsions)* | `DockM8 v1.1.1` Rigid | `SMINA` + `bestpose` | `7.8072` | `PASS` | `5.6991` / `5.6991` | `5/5` | Rigid |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | `AMDockVS` Rigid | `Vina` / `Uni-Dock` / `GNINA` | `7.8564` / `5.6817` / `8.8225` | `PASS` (`3/3`) | `5.5758` / `5.6817` / `6.4509` | `5/5`, `5/5`, `5/5` | Rigid |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | `AMDockVS` FlexRes | `Vina 1.2.7 --flex` | `8.7105` | `FAIL` (`pb_min_dist`) | **`0.7818`** / **`0.7818`** | `3/5` | `51.9 s` *(Uni-Dock `>1` torsion error; `gnina.py` lacks `--flex`; OpenCL `adgpu` `-1001`)* |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | `Ankora 3eb0cb6` Rigid | `Vina` / `AD-GPU` / `GNINA` | `7.8570` / `8.3062` / `8.8474` | `PASS` (`3/3`) | `5.5692` / `5.5661` / `4.9107` | `5/5`, `5/5`, `4/5` | Rigid |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | **`Ankora 3eb0cb6 M1 FlexRes`** | **`Vina 1.2.7 --flex`** | `8.7893` | `FAIL` (`pb_min_dist`) | **`0.6851`** / **`0.6851`** | `3/5` | `HIS266 1.517 / ARG288 5.734 / MET364 2.240` |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | **`Ankora 3eb0cb6 M1 FlexRes`** | **`AutoDock-GPU 1.6 --flexres`** | **`4.8550`** | **`PASS`** | **`2.7932`** / **`2.7932`** | **`5/5`** | `HIS266 1.545 / ARG288 6.619 / MET364 4.164` |
| **`PPARG` apo `1PRG <- 3B1M/KRC`** | **`Ankora 3eb0cb6 M1 FlexRes`** | **`GNINA 1.3.3 CUDA --flex`** | **`5.1111`** | **`PASS`** | **`1.0833`** / **`1.0833`** | **`5/5`** | `HIS266 1.527 / ARG288 5.271 / MET364 2.281` |
| **`ALR2` `1US0 <- 2FZD/TOL`** *(no `NADP+`, 6 chi)* | `DockM8 v1.1.1` Rigid | `SMINA` + `bestpose` | `2.9763` | `PASS` | `2.9763` / `2.9763` | `5/5` | Rigid |
| **`ALR2` `1US0 <- 2FZD/TOL`** | `AMDockVS` Rigid / Flex | `Vina`–`GNINA` / `Vina --flex` | `3.016–3.082` / `2.8827` | `PASS` / `FAIL` (`pb_min_dist`) | `3.016–3.082` / `2.8827` (`5.0330` val) | `4–5/5` / `2/5` | *Uni-Dock `>1` torsion error* |
| **`ALR2` `1US0 <- 2FZD/TOL`** | `Ankora 3eb0cb6` Rigid | `Vina` / `AD-GPU` / `GNINA` | `3.0403` / `3.0546` / `2.8812` | `PASS` (`3/3`) | `3.0403` / `3.0546` / `2.8812` | `5/5`, `2/5`, `4/5` | Rigid |
| **`ALR2` `1US0 <- 2FZD/TOL`** | `Ankora 3eb0cb6 M1 FlexRes` | `Vina` / `AD-GPU` / `GNINA` | `2.8785` / `3.0686` / `3.9374` | `FAIL` / `PASS` / `FAIL` (`pb_int_en`) | `2.8785` (`5.0424` val) / `3.0686` / `2.9764` | `3/5`, `3/5`, `4/5` | `PHE122 1.75–2.19 / LEU300 1.78–3.13 / CYS303 1.64–1.69` |

### 2.4 Apo `PPARG` (`1PRG`) Two-Axis `M1 FlexRes` Screening (`N = 180`, `3eb0cb6 / v2.0.1`)

| Comparison (`PPARG` Apo `1PRG`, `N = 180`) | Axis | Record `144/146` (`9ec95a1`) | Reconciled (`3eb0cb6 / v2.0.1`) `Ank` vs. `Ext` | `ROC-AUC` (`3eb0cb6`) | `PB 0.6.5`-Valid `BEDROC_20` (`v2.0.1`) | Paired `Δ BEDROC_20` (`95% CI`) & Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| **`PC-Q Neural` vs. `DockM8 ECR`** | Axis A (rigid) | `0.1879` vs. `0.1474` | **`0.1911`** vs. `0.1474` | **`0.7636`** vs. `0.4849` | **`0.2126`** (`158/168`) vs. `0.1572` (`156/177`) | `+0.0437` `[-0.1985, +0.3029]` (Null) |
| **`PC-Q Core` vs. `DockM8 ECR`** | Axis A (rigid) | `0.2870` vs. `0.1474` | **`0.3099`** vs. `0.1474` | **`0.7494`** vs. `0.4849` | **`0.3125`** (`158/168`) vs. `0.1572` (`156/177`) | **`+0.1624` `[+0.0110, +0.3577]` (`ankora_preferred`)** |
| **`PC-Q Core` vs. `AMDockVS Vina`** | Axis A (rigid) | `0.2870` vs. `0.0788` | **`0.3099`** vs. `0.0788` (**`3.93×`**) | **`0.7494`** vs. `0.6528` | **`0.3125`** vs. `0.0803` (**`ankora_preferred`**) | **`+0.2311` `[+0.0343, +0.4298]` (`ankora_preferred` raw & PB)** |
| **`PC-ECR` vs. `AMDockVS Vina`** | Axis A (rigid) | `0.1855` vs. `0.0788` | **`0.1690`** vs. `0.0788` | **`0.7431`** vs. `0.6528` | **`0.2282`** (`152/168`) vs. `0.0803` (**`ankora_preferred`**) | `+0.0901` `[-0.0014, +0.2313]` (Null raw / **PB `+0.1479` `ankora_preferred`**) |
| **`PC-Q Neural` (`FlexRes`) vs. `DockM8 ECR`** | Axis B (`FlexRes`) | `0.1724` vs. `0.0688` | **`0.2078`** vs. `0.1206` (`1.72×`) | **`0.7386`** vs. `0.4346` | **`0.2121`** (`163/174`) vs. `0.1213` (`166/179`) | `+0.0872` `[-0.2179, +0.3812]` (Null) |
| **`PC-ECR` (`FlexRes`) vs. `DockM8 ECR`** | Axis B (`FlexRes`) | `0.2842` vs. `0.0688` | **`0.2809`** vs. `0.1206` (`2.33×`) | **`0.7552`** vs. `0.4346` | **`0.2890`** (`160/174`) vs. `0.1213` (`166/179`) | `+0.1602` `[-0.1825, +0.4805]` (Null) |
| **`PC-Q Neural` (`FlexRes`) vs. `AMDockVS Vina --flex`** | Axis B (`FlexRes`) | `0.1724` vs. `0.0956` | **`0.2078`** vs. `0.0956` (`2.17×`) | **`0.7386`** vs. `0.6407` | **`0.2121`** (`93.68%`) vs. `0.1087` (`87.78%`) | `+0.1123` `[-0.0088, +0.2827]` (Null) |
| **`PC-Q Core` (`FlexRes`) vs. `AMDockVS Vina --flex`** | Axis B (`FlexRes`) | `0.2129` vs. `0.0956` | **`0.2450`** vs. `0.0956` (**`2.56×`**) | **`0.7328`** vs. `0.6407` | **`0.2510`** (`162/174`) vs. `0.1087` (`158/180`) | **`+0.1495` `[+0.0030, +0.3389]` (`ankora_preferred`)** |
| **`PC-ECR` (`FlexRes`) vs. `AMDockVS Vina --flex`** | Axis B (`FlexRes`) | `0.2842` vs. `0.0956` | **`0.2809`** vs. `0.0956` (**`2.94×`**) | **`0.7552`** vs. `0.6407` | **`0.2890`** (`91.95%`) vs. `0.1087` (`87.78%`) | `+0.1853` `[-0.0040, +0.3932]` (Null) |
| **`PC-ECR` (`FlexRes`) vs. `AMDockVS GNINA CNN_VS`** | Axis B (`Flex` vs. rig) | `0.2842` vs. `0.0796` | **`0.2809`** vs. `0.0796` (**`3.53×`**) | **`0.7552`** vs. `0.5856` | **`0.2890`** vs. `0.1141` (`0.1057` rep.) | `+0.2013` `[-0.0012, +0.4299]` (Null) |
| **`PC-Q Neural` (`FlexRes`) vs. `AMDockVS Uni-Dock`** | Axis B (`Flex` vs. rig) | `0.1724` vs. `0.0544` | **`0.2078`** vs. `0.0787` (**`2.64×`**) | **`0.7386`** vs. `0.5901` | **`0.2121`** vs. `0.0791` (**`ankora_preferred`**) | **`+0.1292` `[+0.0114, +0.3042]` (`ankora_preferred` raw & PB)** |

- **Single-engine `1PRG` Rigid vs. `M1 FlexRes` (`N = 180` Confirmation):** `GNINA 1.3.3 CNN_VS` **`0.0589 -> 0.2599`** (**`4.41×`**, `ROC 0.5861 -> 0.7590`, `EF1% 0.00 -> 6.43`), `GNINA CNNscore` **`0.0397 -> 0.3018`** (**`7.60×`**, `ROC 0.5456 -> 0.7676`), `Vina 1.2.7` `0.0940 -> 0.1557` (`ROC 0.6523 -> 0.6489`), `AutoDock-GPU 1.6` `0.3660 -> 0.2550` (`ROC 0.8315 -> 0.7969`).
- **Coupled `E8` Side-Chain Geometry Census (`1PRG` Axis B `M1 FlexRes`):** **`330/330` (`100.0%`)** `evaluate_flex_sidechain_geometry` PASS (`0` CA drift, `0` bond/angle distortions) and **`307/330` (`93.03%`)** coupled `PoseBusters 0.6.5` PASS across the union of all distinct ranking medoids; mean induced-fit displacement `A:ARG288 = 5.878 Å` (max `7.776 Å`), `A:MET364 = 2.533 Å` (max `4.596 Å`), `A:HIS266 = 1.777 Å` (max `4.851 Å`).

---

## 3. Re-Verified Chemical Governance, `PoseBusters 0.6.5` & Wall-Clock Throughput

| Target | Axis | `Ankora 3eb0cb6` `PC-Q Neural` `PB` | `DockM8 v1.1.1` `PB` (Axis B Rec. Valence Defects) | `AMDockVS Vina` `PB` | `AMDockVS Uni-Dock` `PB` | `AMDockVS GNINA CNN_VS` Strict `PB` (Valence Fails) / Repaired `N+1` `PB` |
| --- | --- | ---: | --- | ---: | ---: | --- |
| **`ESR_antago`** | Axis A | **`272/287` (`94.77%`)** | `268/297` (`90.24%`) | `279/297` (`93.94%`) | `281/297` (`94.61%`) | `202/297` (`68.01%`, **`67`** fails) / `252/297` (`84.85%`) |
| **`ESR_antago`** | Axis B | **`287/296` (`96.96%`)** | `272/300` (`90.67%`; **`23` C5+ / `7` O3+**) | `285/300` (`95.00%`) | `278/300` (`92.67%`) | `194/300` (`64.67%`, **`70`** fails) / `248/300` (`82.67%`) |
| **`TP53`** (`ZN 313`) | Axis A | `258/281` (`91.81%`) | `259/293` (`88.40%`) | **`276/293` (`94.20%`)** | `274/293` (`93.52%`) | `189/293` (`64.51%`, **`74`** fails) / `251/293` (`85.67%`) |
| **`TP53`** (`ZN 313`) | Axis B | `265/287` (`92.33%`) | `267/300` (`89.00%`; **`4` C5+ / `1` O3+**) | `281/300` (`93.67%`) | **`283/300` (`94.33%`)** | `198/300` (`66.00%`, **`83`** fails) / `271/300` (`90.33%`) |
| **`PPARG`** | Axis A | `151/168` (`89.88%`) | `161/177` (`90.96%`) | **`165/177` (`93.22%`)** | `161/177` (`90.96%`) | `107/177` (`60.45%`, **`54`** fails) / `158/177` (`89.27%`) |
| **`PPARG`** | Axis B | `161/174` (`92.53%`) | `162/180` (`90.00%`; **`15` C5+ / `3` O3+**, **`12` in pocket**) | `169/180` (`93.89%`) | **`172/180` (`95.56%`)** | `113/180` (`62.78%`, **`57`** fails) / `165/180` (`91.67%`) |
| **`PPARG` apo `1PRG`** | Axis A / B | **`94.05%`** / **`93.68%`** (`FlexRes`) | `88.14%` / `92.74%` (`0` C5+) | `91.53%` / `87.78%` (`Flex`) | `90.40%` / `95.56%` (rigid) | `61.58%` (`54` fails) / `57.22%` (`57` fails) -> `88.14%` / `84.44%` rep. |

- **Metalloprotein `TP53` (`3ZME` `ZN 313`) audit (re-verified in `manifests/receptor_chemical_governance_audit.json`):** `Ankora` explicitly retained `ZN A:313` and verified `HIS179=HIE` (`HE2` away from `ZN`), `CYS176/238/242=CYM` (`0` clashing thiol/ND1 protons, `0` hypervalent atoms across all `3/3` holo targets). `AMDockVS v0.14.1` (`pdb2pqr 3.7.1`) again placed `HD1` on `HIS179 ND1` (`1.01 Å` from `ZN 313`), `HG` on `CYS238 SG` (`1.31 Å` from `ZN 313`), and `HG` on `CYS242 SG` (`warnings: None`). `DockM8 v1.1.1` (`--protein_protonation pdbfixer`) produced `42` pentavalent carbons and `11` trivalent oxygens across `3/3` holo Axis B receptors (`0/3` RDKit-sanitizable).
- **`AMDockVS v0.14.1` re-verified wall-clock timings:** Axis B chemistry + PDBQT prep `7.0–7.7 s` (`300` SMILES), GPU rigid `Uni-Dock 1.2.0` `28.3–40.5 s`, CPU `Vina 1.2.7` `562.5–929.8 s` (`1PRG FlexRes` `2,796.5 s` / `46.6 min`), GPU rigid `GNINA 1.3.3` `590.6–902.4 s`.

---

## 4. Permanent Zenodo Evidence Archive & Verified `Export v5` Bundles (`3eb0cb6`)

All primary evidence — all `8` SHA-256-verified `Export v5` ZIP bundles (`scripts/verify_export_bundle.py --require-format 5`), all cohort & scaffold-split manifests, all normalized per-parent CSVs, all `v2.0.1` protocol/report JSONs & Markdown verdicts, induced-fit cross-docking JSONs, chemical governance audit, and pinned binary digests — is archived locally for Zenodo upload at `build/zenodo-v02-benchmarks-3eb0cb6/` (`340` files, `16.66 MiB`, `SHA256SUMS.txt` verified on Windows with `0` mismatches):

| Target | Axis | Size (B) | Export Format | Verified `Export v5` Bundle Filename | SHA-256 |
| --- | --- | ---: | ---: | --- | --- |
| `ESR_antago` (`5UFX`) | Axis A | `1,540,287` | `5` | `Ankora_ESR1_ant_AxisA_Controlled_PCQ_consensus-run-488cb631_inputs-3289bf58_20261128-040543_export-f13abee1_bundle.zip` | `4fce4e9c7a2aed1968b723f526b3b57bb30590f31b5b0b8b657aa326e8f0ce80` |
| `ESR_antago` (`5UFX`) | Axis B | `1,707,162` | `5` | `Ankora_ESR1_ant_AxisB_EndToEnd_PCQ_consensus-run-f756a272_inputs-575f7fcd_20261128-051300_export-e62bbb31_bundle.zip` | `1dc6c8eff6aa0951532589fa20938941c014a7bdb72002a7ab55d62164c9b090` |
| `TP53` (`3ZME`) | Axis A | `1,461,554` | `5` | `Ankora_TP53_AxisA_Controlled_PCQ_consensus-run-f74d3c93_inputs-0506dcb7_20261128-072208_export-41024840_bundle.zip` | `5ebf877bed30d8efaf38e3615888cf016b3f1e5456f14c3ebda098c35436f630` |
| `TP53` (`3ZME`) | Axis B | `1,634,108` | `5` | `Ankora_TP53_AxisB_EndToEnd_PCQ_consensus-run-e9d54fc7_inputs-39be5150_20261128-161946_export-5bbdfa99_bundle.zip` | `a763070805df7409337d865ec34bf748baad6aee48d4d54ea1944e2411c881b6` |
| `PPARG` (`3B1M`) | Axis A | `930,529` | `5` | `Ankora_PPARG_AxisA_Controlled_PCQ_consensus-run-84fe44cc_inputs-d9e8e40a_20261128-175336_export-555c8f13_bundle.zip` | `618eacb5eb3601ae81390f2d87cec00a0406dc77a00ea431bfbf33b2828d4bce` |
| `PPARG` (`3B1M`) | Axis B | `1,026,911` | `5` | `Ankora_PPARG_AxisB_EndToEnd_PCQ_consensus-run-3a23736b_inputs-62147e6f_20261128-184157_export-f88bb648_bundle.zip` | `573d5dbfa97507504473c40fe44fe100d0c43c5b11e7ffd1fa5eff0c94b04c24` |
| `PPARG` apo (`1PRG`) | Axis A (rigid) | `907,869` | `5` | `Ankora_PPARG_1PRG_AxisA_Rigid_PCQ_consensus-run-4a6e8110_inputs-1f1afed7_20261128-214427_export-3d1624e7_bundle.zip` | `bbdb6b1b2abb60f96b1692f74914789e542cd70b89ede0f7450e122a2ebfdf1a` |
| `PPARG` apo (`1PRG`) | Axis B (`FlexRes`) | `1,287,904` | `5` | `Ankora_PPARG_1PRG_AxisB_FlexRes_PCQ_consensus-run-d6241d65_inputs-934a3bc8_20261129-000420_export-e817e7e3_bundle.zip` | `8b1978aff2cb43e5c61f17417331e18dd85b440bb7fa695061e21b982fe7e090` |

- **Post-Run Isolation & Cleanup Verification:** Temporary external Conda environments (`dockm8-external`, `amdockvs-external`), external tool directories, and the detached WSL2 benchmark worktree were completely removed after archiving and SHA-256 verification; `scripts/verify_linux_environment_lock.py --runtime` confirmed the locked `ankora-dev` runtime remained completely untouched (`45` Conda artifacts, `76` pip wheels).
