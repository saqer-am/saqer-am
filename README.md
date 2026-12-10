<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Saqer Dathan — Scientific ML, Drug Discovery, Clinical AI" src="./assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/saqerdathan"><img src="https://img.shields.io/badge/LinkedIn-saqerdathan-1e293b?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:saqerdathan@outlook.com"><img src="https://img.shields.io/badge/Email-saqerdathan%40outlook.com-1e293b?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Location-London%2C%20UK-1e293b?style=flat-square" alt="Location">
  <img src="https://img.shields.io/badge/Languages-English%20%C2%B7%20Arabic-1e293b?style=flat-square" alt="Languages">
  <a href="https://github.com/saqer-am/Hilal-rx"><img src="https://img.shields.io/badge/Kanz%20AI%20Hackathon-7th%20Globally%20%2F%204%2C500%2B%20%C2%B7%20170%20Countries-945f10?style=flat-square" alt="Kanz AI Hackathon — 7th Globally of 4,500+ Projects"></a>
</p>

Biochemist and machine learning engineer building deterministic clinical decision-support software, grounded biomedical retrieval engines, and leakage-proof evaluation tools for molecular discovery and clinical genomics.

---

## Flagship Systems

### [`Hilal-rx`](https://github.com/saqer-am/Hilal-rx) · Deterministic Fasting Medication Scheduler (`OR-Tools CP-SAT`)

> **7th Globally of 4,500+ Projects** · *14,000+ participants across 170 countries · Kanz AI Showroom Selection*

<a href="https://github.com/saqer-am/Hilal-rx">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hilal-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hilal-light.png">
    <img alt="HILAL Rx Clinical Scheduling Studio" src="./assets/hilal-dark.png" width="100%">
  </picture>
</a>

- **Exact solver, zero LLM guesswork:** Models Ramadan and fasting medication schedules as integer constraint satisfaction over a `minutes-from-iftar` domain (`[0, W]`), with deletion-based Minimal Unsatisfiable Subset (MUS) arithmetic conflict proofs behind server-side pharmacist safety gates.
- **30-day multi-latitude engine:** Tracks solar window compression across six latitudes (`Riyadh` to `Tromsø`: `Riyadh`, `Makkah`, `Cairo`, `London`, `Glasgow`, `Tromsø`), identifying exact `first_failure_day` and phase transitions (`ALL_FEASIBLE` → `PHASE_TRANSITION` → `INFEASIBLE`).
- **Recognition & verification:** **7th Globally of 4,500+ projects** (*14,000+ participants across 170 countries · Kanz AI Showroom Selection*) · Bilingual `EN` / `العربية` RTL UI · **213 passing `pytest` tests** + strict TypeScript/Vite CI (`Python · FastAPI · OR-Tools · React 19 · TypeScript · Docker`).

---

### [`clingen-omics`](https://github.com/saqer-am/clingen-omics) · Clinical Variant Triage & Single-Cell Genomics Studio

<a href="https://github.com/saqer-am/clingen-omics">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/clingen-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/clingen-light.png">
    <img alt="ClinGen-Omics v2.0 Clinical Genomics Studio" src="./assets/clingen-dark.png" width="100%">
  </picture>
</a>

- **Real ClinVar + Meta `ESM-2 650M` (`1,840` variants · `45` genes · `15` paralog families):** Quantifies `+0.1035` AUROC homology leakage on tabular baselines (`0.7627` → `0.6592`) while `ESM-2 650M` achieves **`0.8891` zero-shot AUROC** and **`0.8819` paralog-disjoint ensemble AUROC**, calibrated to ClinGen SVI `PP3/BP4` likelihood ratios and Mondrian conformal VUS sets (`94.75%` pathogenic sensitivity).
- **Interactive saturation landscapes & live lookup:** Precomputed `20 × L` `ESM-2` mutagenesis matrices (`TP53`, `GJB2`, `PAH`), `.vcf`/HGVS triage, and live UniProt + ClinVar lookup for any human gene.
- **Real human PBMC single-cell atlas (`NCBI GEO: GSE96583`):** `2,800` cells across `8` donors (`16` paired control / IFN-β samples) with strict donor-disjoint `GroupKFold` (`1.000` pseudobulk AUROC) and BH-FDR volcano DE (`ISG15 +5.39 log2FC`) · **50 passing `pytest` tests** (`Python · PyTorch · ESM-2 · scikit-learn · FastAPI · Docker`).

---

### [`scirag`](https://github.com/saqer-am/scirag) · Biomedical Neural RAG & NLI Claim Audit Studio

<a href="https://github.com/saqer-am/scirag">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/scirag-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/scirag-light.png">
    <img alt="SciRAG v2.0 Biomedical Evidence Studio" src="./assets/scirag-dark.png" width="100%">
  </picture>
</a>

- **Live biomedical retrieval + reproducible benchmark:** Multi-batch NCBI `PubMed` (`WebEnv`, up to `1,000` abstracts/query), `Europe PMC` OA enrichment, and `ClinicalTrials.gov` API v2 retrieval alongside a `512`-paper local benchmark (`1,522` section-tagged chunks across 8 domains).
- **3-stage neural ranking + claim verification:** Identifier-preserving Bio-BM25 + `PubMedBERT` RRF (**`0.940` Recall@5**), `ColBERT MaxSim` + `MiniLM` cross-encoder reranking, and `DeBERTa-v3` atomic-claim NLI with inter-study contradiction detection and conformal abstention (**`0.926` Abstention F1**).
- **Verification:** Single-claim NLI verifier, persistent local harvest cache, BibTeX/Markdown export, and **61 passing `pytest` tests** (`Python · PyTorch · Transformers · FastAPI · Docker`).

---

## Scientific Evaluation & Structural Biology Libraries

| Repository | Scope & Verified Engineering Guarantees | Stack & Tests |
| :--- | :--- | :--- |
| **[`sar-eval-guard`](https://github.com/saqer-am/sar-eval-guard)** | Three-gate chemical split firewall (`InChIKey-14`, atomic/generic Bemis-Murcko scaffolds, Morgan `Tanimoto < 0.65`) with signed `SHA-256` receipts; `128`-bit salted `SHA-256` blind evaluation vault; black-box Cheng-Prusoff, permutation, decoy-independence, and IEEE `float64` contract tests; `10,000`x paired cluster bootstrap & Mondrian coverage auditing. | `Python · RDKit · NumPy · SciPy`<br>**41 `pytest` tests** |
| **[`gpcr-cofold-bench`](https://github.com/saqer-am/gpcr-cofold-bench)** | Clean-room `SE(3)`-invariant Class A GPCR conformational state-recovery (`TM6` shift, `DRY` ionic lock, `NPxxY` motif on `ADRB2` `3SN6`/`2RH1` & `A2AR` `5G53`/`4EIY` via `TM1–TM5` SVD Kabsch alignment) and heavy-atom orthosteric pocket `lDDT` benchmark (`0.916` / `0.902` with cognate `Gs` effector). | `Python · gemmi · RDKit · NumPy/SciPy`<br>**27 `pytest` tests** |
