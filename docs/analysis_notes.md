# Analysis notes

## Project

scRNAseq-system-immunology-demo-2026104995

## Student

- Name: 朱志桐
- Student ID: 2026104995
- Email: zhuzhitong20071001@qq.com

## Research field

Medical omics and systems immunology

## Data type

Single-cell RNA-seq

## Main software

- R
- Seurat
- dplyr
- ggplot2
- patchwork

## Input data

The input data should be stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

## QC parameters

```text
min.cells = 3
min.features = 200
nFeature_RNA > 200
nFeature_RNA < 6000
percent.mt < 15
```

The stable `main` branch uses `percent.mt < 15`. The separate `revision_1` experiment applies `percent.mt < 10` as a stricter sensitivity analysis; this change is intentionally not merged into `main`.

## Dimensional reduction and clustering parameters

```text
Variable genes = 3000
PCA dimensions = 1:30
Resolution = 0.5
UMAP dimensions = 1:30
```

## Marker gene analysis

```text
only.pos = TRUE
min.pct = 0.25
logfc.threshold = 0.25
```

## Notes

These parameters should be adjusted according to species, tissue source, sequencing depth and biological question.

For human data, mitochondrial genes usually start with MT-.

For mouse data, mitochondrial genes usually start with mt-.
