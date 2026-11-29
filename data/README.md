# Data

Raw data is not included in this repository. Download the files below and place them in this folder (`data/`) with exactly these names.

| File | Content | Source |
|---|---|---|
| `41586_2020_2879_MOESM4_ESM.xlsx` | Supplementary Table 1 of Özel et al. 2021: cluster number → cell type annotation | Özel et al. (2021), *Nature*, Supplementary Information. DOI: [10.1038/s41586-020-2879-3](https://doi.org/10.1038/s41586-020-2879-3) |
| `GSE142787_Mixture_modeling.xlsx` | Binarised (on/off) gene expression per cluster and stage; sheet `Adult_MM_final` is used | GEO [GSE142787](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE142787), Supplementary files |
| `SraRunTable.csv` | Sample metadata (sex, age, strain) for GSE142787 | [SRA Run Selector](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=GSE142787) → Metadata |
| `Supplemental_file1_neuron_annotations.tsv` | FlyWire neuron annotations (one row per neuron), incl. cell type and predicted neurotransmitter | [flyconnectome/flywire_annotations](https://github.com/flyconnectome/flywire_annotations), folder `supplemental_files/` |
| `supplemental_data_1.csv` | Original neurotransmitter ground truth by cell type used to train the predictor (Eckstein et al. 2024) | Zenodo [10.5281/zenodo.10593546](https://doi.org/10.5281/zenodo.10593546) |

Note: the FlyWire annotation file is updated over time. Results in `results/p0/` were produced with the version downloaded in November 2026.