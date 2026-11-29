# NOTES

**Project question:** does the neurotransmitter (NT) predicted from electron microscopy in the FlyWire connectome (Eckstein et al. 2024) agree with the NT inferred from gene expression in the adult optic lobe scRNA-seq atlas (Özel et al. 2021)?

## Phase 0 · Data feasibility

**Phase 0 goal:** check that enough optic lobe cell types are present in the atlas, in FlyWire and (separately) in/outside the predictor's ground truth before building the pipeline. Go / no-go threshold: \~30 matched types.

| Task | Status | Output |
| :---- | :---- | :---- |
| T1 · Characterise the atlas | Done | this file |
| T2 · Atlas cell types (adult) | Done | `results/p0/atlas_types.csv` |
| T3 · FlyWire \+ ground truth types | Done | `results/p0/flywire_types.csv`, `results/p0/gt_types.csv` |
| T4 · Intersection and decision | Done | `results/p0/matched_types.csv` |
| T5 · Repo skeleton \+ environment | Done |  |
---


### T1 · Atlas (Özel et al., 2021\)

Dataset: `GSE142787` (scRNA-seq), part of SuperSeries GSE142789. 

- 38 samples, 15 adult (GSM4240165–GSM4240179).  

- Adult samples: Canton S, 1-3 days old, adult optic lobe, no treatment, 10x Chromium 3'v2.
  - Sex: mostly female; samples with `N` in name are `pooled male/female
  - Batch:  Two  by name (`Adult_1d/3d_...` on NextSeq 550; `Adult1–8` on NovaSeq 6000). 
  - SRA runs ≠ samples: several runs (SRR) per GSM. Count GSM, not rows. 

- GEO data:
  - Seurat objs. (.rds) per stage:
    - `Adult.rds.gz` (3.5 GB)
    - `Adult_male.rds.gz` (58 MB), 
    - P15–P70.  
  - Excel:
    - `Cluster_markers.xlsx`
    - `Log_normalized_average_expression.xlsx`
    - `Mixture_modeling.xlsx`  (binarised on/off expression per gene and cluster)
   

   - Cluster → cell type mapping is **not** on GEO: it is in Supplementary Table 1 of the paper (`41586_2020_2879_MOESM4_ESM.xlsx`, sheet `Annotation`).  

    - .rds is R-only. One small R script exports raw counts (.mtx) + metadata (.csv); everything else in Python. Check RAM before loading `Adult.rds.gz`.


### T2 · Atlas cell types (adult)

- **198 adult clusters**  = numeric columns of `Adult_MM_final` (other columns are gene statistics).  

- Supplementary Table 1: 263 rows → 261 after dropping 2 empty rows; filtered to the 198 adult clusters.  

- Classification by name:

Status | Rule | Count |
| :---- | :---- | :---- |
| confident | name, no `*` | 76 |
| tentative | name ends in `*` | 6 |
| unannotated | name starts with digit | 116

82 named clusters = upper bound for matching with FlyWire.

- To review by hand in T4: grouped names (`T4/T5`, `Tm5ab`, `T4-5a/b`), sub-clusters of numbered clusters (`88a`, `169b`), photoreceptors (`PR`).


### T3 · FlyWire

- Source: `Supplemental_file1_neuron_annotations.tsv` (flyconnectome/flywire_annotations), one row per neuron, 139,248 neurons.  

- Included:  
  - `super_class == 'optic'` (77,541 neurons): optic lobe intrinsic.  
  - `super_class == 'visual_projection'` (8,038): LC, LPLC, LPC… (soma in the optic lobe, project to the central brain).  
  - `super_class == 'sensory'` and `cell_class == 'visual'` (11,391): photoreceptors.  
  - Excluded: `visual_centrifugal` (soma in the central brain).

- Neurons without `cell_type` dropped: 918

- **586 unique cell types.**  

- Per type: `fw_n_neurons`, most frequent `top_nt` + fraction, second most frequent + fraction. NT is predicted per neuron, so the fraction measures how consistent the prediction is within the type.  

- `known_nt` in this file is literature NT copied to every neuron of a type (63 % of neurons have it because optic lobe types have hundreds of copies). Not used here; part of it may come from transcriptomics, so treat with care.


### T3 · Ground truth (Eckstein et al., 2024\)

Source: `supplemental_data_1.csv` (Zenodo 10.5281/zenodo.10593546). This is the **original GT used to train the predictor**, not the extended `gt_data.csv` on GitHub (funkelab/drosophila\_neurotransmitters).  
- 272 rows → 270 after removing 2 with `known_nt == 'unknown'`. Fixed typo `immmuno` → `immuno`. Unique types: 263

- Evidence (whole GT): immuno 208, transcriptomics 33, line\_match 6, GAL4-based 3, ephys 1, Mix 1; 18 rows without evidence.  

- **Optic lobe types in the GT: 17 rows / 16 distinct types, all transcriptomics (Davis et al. 2019). None from immunostaining.**  
  - Mi4, Mi9, Mi15, Dm1, Dm3, Dm4, Dm8?/DM8? (same type), Dm9, Dm10?, Dm11, Dm12, Pm3, Pm4, Tm29, TmY5a, LPi-34. 
 
- The other transcriptomic rows (l-LNv, s-LNv; Frenkel et al. 2017\) are central-brain clock neurons listed per neuron; they drop out in T4.  

- Pending decisions: `Dm10?`, `Dm8?`/`DM8?`; `Mi15` \= acetylcholine/dopamine (co-transmission category).


### Key finding: circularity

The predictor's only optic lobe training labels come from transcriptomics (gene exp.). So:

- **Training group (~16 types):** agreement with the atlas is expected; it is a positive control, not evidence that the predictor works.  

- **Held-out group (all other matched optic lobe types):** the predictor never saw their NT. Agreement here is the real test.


### Conventions

- Column prefixes by source: `at_` (atlas), `fw_` (FlyWire), `gt_` (ground truth). Cross tables with `pd.merge(..., left_on=..., right_on=...)`.  

- Paths: `data/` (raw, not in Git), `results/p0/` (phase 0 outputs), `notebooks/`, `scripts/`.


### T4 · Data Intersection

- Named atlas types (not unannotated): 82.

- Direct name matches with FlyWire: 47 atlas types.
  - Dm8 removed from direct matches: FlyWire `Dm8` is a single neuron; the real types are pDm8 and yDm8.

- Manual matches: 15 atlas types, checked on Virtual Fly Brain.
  - Renamed: Pm1 → Pm02 (partial), Pm2 → Pm03 + Pm08, Pm3 → Pm09, Pm4 → Pm05, Tm29 → Tm5d, Dm3a → Dm3p, Dm3b → Dm3q.
  - One atlas type → several FlyWire types: LC14, Tm5ab, PR, T4-5a/b, T4-5c/d, Dm8.
  - Several atlas types → one FlyWire type: Tm9v, Tm9d → Tm9.

- Not matched: TmY8 and the G / LQ clusters.


**Result**

- Matched atlas types: 62 (75 atlas–FlyWire pairs).
- In the ground truth: 16 (all transcriptomic → positive control).
- Held-out: 46 (45 without PR; histamine is not a class of the predictor).

**Decision:** 45 held-out types, above the ~30 heuristic → proceed to phase 1.




