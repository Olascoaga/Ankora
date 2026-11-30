# Ankora Preprint `v1.0` Freeze & Clean-Room Zenodo Benchmark Archive Audit (`10.5281/zenodo.24668849`)

- **Record ID:** `148`
- **Date:** `2026-11-30`
- **Evaluated software snapshot:** `main @ 3eb0cb63230d8b993f0be9a06eaa46d02849be54` (evaluator `v2.0.1` at `b011830`, Record `147` at `208e03d`)
- **Published GitHub Release installers (untouched):** `v0.1.0-beta.2` (`36f1c0e9b11adb579920437d23298472ac948bcf`; rigid `v0.1` capabilities only)
- **Local pre-remediation installer measurements (unpublished):** `86d89ed` (Record `145`; public `v0.2.0` release installers await physical bare-metal Linux workstation `Gate D6`)
- **Zenodo benchmark evidence deposit:** Record `24668849` (Version DOI `10.5281/zenodo.24668849`, `conceptrecid: 24668848`; staged as `draft` awaiting explicit final publication by the author immediately before ChemRxiv deposit)
- **Frozen invariants verified untouched:** `backend/src/ankora_backend/adapters/engines/vina.py`, `docs/validation/VALIDATION_STATUS.json`, `docs/validation/reference_cases/*`, historical Records `142–147`, tag `v0.1.0-beta.2`, and historical preprint directories `draft_v1/`–`draft_v4_0/`.

---

## 1. Purpose and External Referee / Tripartite Council Remediation Ledger

Following external peer review of `Ankora_Preprint_Draft_v4_0.pdf` (verdict: *ready for preprint deposit following final presentation and epistemic adjustments; retain exact title; no additional experimental campaign required*) and a structured Tripartite Council audit (`claude-opus-5-5` high + `gpt-6.2-sol` high + primary-source verification), all five referee recommendations (`P1–P5`) and four epistemic precision refinements (`C1–C4`) were applied cleanly to produce **Ankora Preprint `v1.0`**:

| Item | Referee / Council Requirement | Verified `Preprint v1.0` Disposition |
| --- | --- | --- |
| **`P1` De-branding** | Remove all `"Draft v4.0"` labels from cover, running headers, metadata, and LaTeX | Kicker set to `PREPRINT V1.0 · ... · 30 NOVEMBER 2026`, running header `Olascoaga · Ankora — Preprint v1.0`, clean provenance strip naming `3eb0cb6`, `b011830`, `v0.1.0-beta.2`, and `https://doi.org/10.5281/zenodo.24668849`; `\hypersetup` metadata set cleanly; automated audit confirmed `0` `"Draft v4"` hits across Main, SI, LaTeX, and PDF bytes. |
| **`P2` Distribution status** | Clarify public `3eb0cb6` code vs. `v0.1.0-beta.2` downloadable installers (`36f1c0e`) vs. `86d89ed` local installer builds | Stated explicitly in Abstract, Table 1, §4.3, and §6; `86d89ed` package sizes removed from Abstract and attributed in §4.3 & SI Table S19 as unpublished local pre-remediation builds; §6 *Getting started* split into Path A (`v0.1.0-beta.2` rigid `v0.1` tutorial) vs. Path B (`main @ 3eb0cb6` source + Zenodo offline verification). No premature `v0.2.0` Git tag cut. |
| **`P3` Permanent Zenodo DOI** | Deposit the SHA-256-verified two-axis benchmark bundle and cite its Version DOI before preprint release | Clean-room archive uploaded and MD5-verified on Zenodo Draft `24668849` (Version DOI `10.5281/zenodo.24668849`); formal Bibliography entry #51 (`olascoaga2026zenodo`) cited in §6, *Availability of data and materials*, SI S1, SI S12.3, SI Table S19, `CITATION.cff` (`identifiers:`), and `README.md`; `0` private `/deposit/` URLs in manuscript. |
| **`P4` Retire `"preregistered"`** | Avoid `"preregistered"` where amendments and re-evaluations occurred without an external timestamped registry | Automated fail-closed check verified `0` occurrences of `prereg*` across **both** Main Manuscript and Supplementary Information (`S1–S17`), replaced with *"Git-archived pre-specified two-axis protocol (initial commit `6752ce8`, 20 November 2026, with documented amendments)"* and *"pre-execution Git protocol (`scores_seen = false`)"*. |
| **`P5` Cover, Page 6 & figure legibility** | Remove provisional affiliation, tighten Abstract + Scientific Contribution, eliminate blank space under Table 2, and enlarge figure annotations | Affiliation set to `Independent Researcher`; Abstract + Scientific Contribution tightened (`402 -> 336` combined words); Table 2 placed between Axis A and Axis B paragraphs in §4.1, filling Page 6 cleanly; Figures 1–4 rebuilt at `7.4–7.6 in` width (~1:1 A4 scale) with larger fonts and chemical-governance summary moved to Figure 4 caption; full 13-page PDF visually audited page-by-page (`0` clipping, `0` overlaps). |
| **`C1`–`C4` Epistemic precision** | Label `AMDockVS GNINA CNN_VS` *post hoc*; clarify apo `1PRG` cohort reuse; avoid absolute `"unbiased TP53"`; zero macro CIs | `AMDockVS GNINA CNN_VS` explicitly marked *post hoc* in Abstract, §4.1, Table 2, Figure 2 legend, §5, and SI Table S14; apo `1PRG` explicitly disclosed as reusing the `180`-compound `PPARG` Confirmation cohort (`N = 3` distinct targets, never summed to `960` independent observations); `"unbiased TP53"` replaced by `"TP53 (0/6 tested bias flags)"`; `0` pooled macro CIs; `0` `"single-use"`/`"one-shot"` terms. |

---

## 2. Clean-Room Zenodo Archive Audit (`10.5281/zenodo.24668849`)

Prior to synchronizing Zenodo Draft `24668849`, a dedicated clean-room packaging audit rebuilt the public redistribution staging archive (`build/zenodo-v02-benchmarks-3eb0cb6-upload/`, leaving the immutable local Record `147` evidence tree untouched):

- **Inner archive census & cryptographic integrity:** `340/340` inner files verified (`0` checksum mismatches); all **`8/8` `Export v5` consensus ZIP bundles** remain **byte-for-byte identical** to Record `147` (`V02_POST_AUDIT_3EB0CB6_EVALUATOR_V2_RECONCILIATION.md`).
- **Privacy & redistribution hygiene:** `75` JSON/Markdown/CSV wrapper manifests were scrubbed of local workstation absolute paths, and upstream LIT-PCBA `source_smiles` strings were stripped from all `4` `cohort_manifest.json` files (users obtain upstream ligand SMILES directly from `https://drugdesign.unistra.fr/LIT-PCBA/`). Clean-room scanning across the extracted archive confirmed **`0` hits** across all six hygiene checks (`win_users: 0`, `linux_home: 0`, `username: 0`, `memory_dir: 0`, `smiles_field: 0`, `draft_v4: 0`).
- **100% standalone offline recomputation proof:** Bundling `protocol_manifest.py` alongside `evaluate_comparison.py` (`v2.0.1`) and `verify_export_bundle.py` enables zero-install reproduction outside the Git repository. Executing the exact Step 5 verification command from the Zenodo `README.md` inside an isolated clean-room extraction directory exited `0` and reproduced **exact metric parity** on `TP53` (`Axis A BEDROC_20 = 0.2706`, `PB = 0.2254`; `Axis B BEDROC_20 = 0.2407`, `PB = 0.2412`).

### Uploaded & MD5-Verified Top-Level Zenodo Files (`draft 24668849`, `version: benchmark-3eb0cb6`)

| File | Bytes | SHA-256 | Zenodo API MD5 |
| --- | ---: | --- | --- |
| `Ankora_v02_Benchmarks_3eb0cb6_Archive.zip` | `10,865,065` | `41c9ab001443bed9ef877afffceff3248ea052ce0d3fa6c66c818689ac8ff544` | `381a26163bfdcf03d3a68beebaa1001d` |
| `README.md` | `7,703` | `fe5b5a156e340ef87178bf2499ae0bc42c42c2404564c322d954f63aca736443` | `0e6f5734b874402443c5d32075f2a99d` |
| `verify_export_bundle.py` | `39,180` | `52c6ffd5bd53e338eb16be6f63bb039912931f6b0153114af1ddb652226c4e93` | `b13fc05256d1addeae6a8e1ac7bdde2e` |
| `evaluate_comparison.py` | `40,697` | `c7d257a9bfaa91da1b106e3afb6e95e190286a1786e87121ea78fd32409b265c` | `bb0b6bdfa9b128dbe71e108aaeaf80f7` |
| `protocol_manifest.py` | `12,461` | `de6dba5f05f84aa1c1a4f74dc885d138dfa4b9b655cf6608a96f97959100b650` | `4b2e372238522aef85ba6de3e0fd8da1` |
| `SHA256SUMS.txt` | `455` | `bb396d0d1780ae51f037f0e0952b7f990746a099c5bbb99ca8fd0cb53f16aba4` | `21dcafb6918caa1eef581df6c9f87500` |

---

## 3. Frozen Preprint `v1.0` Artifact Register (`build/user-guide-preprint-20261112/preprint_v1_0/`)

All generated artifacts passed fail-closed automated audits (`main_internal_ids: 0`, `main_bare_ratios: 0`, `main_forbidden_holdout_terms: 0`, `main_prereg_terms: 0`, `supp_prereg_terms: 0`, `main_draft_v4_terms: 0`, `supp_draft_v4_terms: 0`, `private_deposit_urls: 0`, `provisional_affiliation: 0`, `supp_raw_dollar: 0`, `unused_registry_keys: []`, `51/51` references cited, `hard_page_cap_15_passed: true`), and every page of the `13`-page Main PDF and all four Main Figures were visually verified:

| Artifact | Pages / Size | SHA-256 Digest |
| --- | --- | --- |
| `Ankora_Preprint_v1_0.pdf` | `13` pages (`2,237,154 B`) | `68f5b7f270c73470773dc1d71cf3309d6f53d79cec6beffcd03c1f73baf011d5` |
| `Ankora_Preprint_v1_0.docx` | `1,767,805 B` | `fec0d4d57179b1986c7a98222d9356c8a264956d49e1c805dec1cded8056830a` |
| `Ankora_Preprint_v1_0.md` | `68,163 B` (`4,327` body + `336` abstract/contrib words) | `527a4bc208eda8e8555ba87a2463b45abe2d7a2cc12adeea85fd0e4f4ca34a5f` |
| `Ankora_Supplementary_Information_v1_0.pdf` | `41` pages (`7,163,716 B`) | `52b08be958d86c84b7a456e67f7d3ba9c28ffac92509bdecb30a3757832efa4d` |
| `Ankora_Supplementary_Information_v1_0.docx` | `4,500,145 B` | `1d6f82de4affa5315f74edf915ba9844e3451efa262a5cf1e4c8f6422de925e0` |
| `Ankora_Supplementary_Information_v1_0.md` | `190,770 B` | `352018c424cf21ebb52cc4eb88e93dc8f60ba282206f52b3d83dd7002a16de3b` |
| `Ankora_Preprint_v1_0_Overleaf.zip` | `8,951,485 B` (`main.tex`, `supplement.tex`, `references.bib`, figures script, `12` vector PDF + `12` 350-DPI PNG figures) | `42b3b189cd7709abf113e2aa4901fbe65cd6ab4c01e242dc44714e75294c5141` |
| `figures/fig1_method_v1_0.{png,pdf}` | `551,449 B` / `141,294 B` | PNG `93e8cf47...` / PDF `d0004f33...` |
| `figures/fig2_holo_paired_v1_0.{png,pdf}` | `293,181 B` / `130,177 B` | PNG `d5b2abad...` / PDF `b311e12d...` |
| `figures/fig3_flexres_v1_0.{png,pdf}` | `612,472 B` / `106,640 B` | PNG `c5211741...` / PDF `02af9fcf...` |
| `figures/fig4_quality_speed_v1_0.{png,pdf}` | `385,814 B` / `59,547 B` | PNG `02cdc4b9...` / PDF `43d9eff5...` |

---

## 4. Open Hardware & Publication Gates

1. **Zenodo Final Publication (author action):** Record `24668849` (`10.5281/zenodo.24668849`) remains intentionally in `draft` state until the author clicks **Publish** (irreversible DOI minting) immediately before depositing `Ankora_Preprint_v1_0.pdf` on ChemRxiv.
2. **Physical Bare-Metal Linux Workstation `Gate D6` (`ADR-026` / `ADR-029`):** Remains open prior to cutting a public `v0.2.0` GitHub Release tag and publishing rebuilt `v0.2.0` offline installers. Published GitHub Release installers remain pinned at `v0.1.0-beta.2` (`36f1c0e`).
