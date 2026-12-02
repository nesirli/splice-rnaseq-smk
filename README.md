# Clinical RNA-Seq: Gene Fusions & Aberrant Splicing

*Lockfile-reproducible clinical RNA-seq workflow with two modes: oncogenic fusion detection (`Arriba`, `STAR-Fusion`) for tumours, and aberrant splicing / expression outlier detection (`FRASER`, `OUTRIDER`) to help solve rare-disease cases left unsolved by DNA sequencing.*

---

## Overview

DNA sequencing misses two clinically important classes of events: gene fusions that drive cancers and guide targeted therapy, and variants whose effect only shows up as abnormal splicing or loss of expression. RNA-seq detects both. This repository builds a **Snakemake + Pixi** pipeline:

1. **Alignment:** `STAR` 2-pass with chimeric read output (shared by both modes).
2. **Fusion Mode (oncology):**
   * `Arriba` and `STAR-Fusion` in parallel, with Arriba's blacklist and known-fusion lists.
   * Consensus call set, reading-frame and protein-domain annotation, fusion visualisation.
3. **Rare-Disease Mode (cohort):**
   * Junction extraction with `regtools`; annotation of novel junctions near candidate variants.
   * `FRASER` 2.0 aberrant splicing outliers (Intron Jaccard Index).
   * `OUTRIDER` expression outliers with autoencoder-based confounder control.
   * Integration with VCFs from `germline-variants-smk` to link outliers to rare variants.
4. **Validation:** recovery of known fusions in public cancer cell lines; recall of simulated splicing/expression outliers injected into a reference cohort.

---

## Pipeline Architecture

```text
FASTQ (tumour RNA or patient cohort)
  │
  ▼
[fastp ─► STAR 2-pass (chimeric output)]
  │
  ├──► Fusion mode
  │      [Arriba] + [STAR-Fusion] ─► consensus ─► frame / domain annotation ─► plots
  │
  └──► Rare-disease mode (≥ 30–50 samples)
         [regtools junctions] ─► [FRASER 2.0 splicing outliers]
         [gene counts]       ─► [OUTRIDER expression outliers]
                 │
                 ▼
         [link outliers to rare variants (VCF from germline-variants-smk)]
  │
  ▼
[Quarto Clinical RNA Report]
```

---

## Analytical Validation

*Will be populated upon completion of Phase 3.*

| Mode | Dataset | Truth | Metric | Result |
| :--- | :--- | :--- | :--- | :---: |
| **Fusion** | Public cancer cell lines (e.g. K562 *BCR::ABL1*) | Literature-confirmed fusions | Sensitivity / false positives per sample | *TBD* |
| **Fusion** | Arriba demo / SEQC2 RNA | Known fusions | Arriba vs. STAR-Fusion overlap | *TBD* |
| **Splicing** | GEUVADIS LCLs + injected outliers | Simulated splicing outliers | Precision / recall | *TBD* |
| **Expression** | GEUVADIS LCLs + injected outliers | Simulated expression outliers | Precision / recall | *TBD* |

---

## Project Roadmap & TODOs

### Phase 0: Environment
- [ ] `pixi.toml` + `pixi.lock`: `default` (Snakemake, STAR, fastp), `fusion` (Arriba, STAR-Fusion + CTAT library), `r` (FRASER, OUTRIDER, Quarto).

### Phase 1: Data & References
- [ ] GRCh38 + GENCODE; CTAT genome library for STAR-Fusion; Arriba blacklist / known fusions.
- [ ] Download cell-line RNA-seq with known fusions and a GEUVADIS LCL subset (~50 samples).
- [ ] *Test profile:* small fusion-positive subset and a reduced gene set.

### Phase 2: Core Pipeline
- [ ] **`align.smk`:** STAR 2-pass with chimeric settings recommended by Arriba.
- [ ] **`fusion.smk`:** Arriba, STAR-Fusion, consensus and annotation.
- [ ] **`outliers.smk`:** regtools, FRASER, OUTRIDER; variant linking.

### Phase 3: Validation & Reporting
- [ ] Fusion truth table and concordance script.
- [ ] Outlier injection benchmark (following the FRASER/OUTRIDER papers' approach).
- [ ] Quarto report: fusion circos/plots, sashimi plots of splicing outliers, candidate gene table.

---

## Repository Structure

```text
splice-rnaseq-smk/
├── pixi.toml / pixi.lock
├── config/          (config.yaml, config_test.yaml, samples.tsv)
├── workflow/
│   ├── Snakefile
│   ├── rules/       (align, fusion, outliers, report)
│   └── scripts/     (fusion_consensus.py, fraser.R, outrider.R, report.qmd)
└── README.md
```

---

## Quick Start (Target Interface)

```bash
git clone https://github.com/nesirli/splice-rnaseq-smk.git
cd splice-rnaseq-smk
pixi install --all
pixi run dry-run
pixi run test
```

---

## Disclaimer
Built for bioinformatics learning, portfolio demonstration and research benchmarking with public reference data. Not for clinical diagnostic use.
