# LUAD Transcriptomics & Drug Repurposing

**An end-to-end bioinformatics pipeline on TCGA lung adenocarcinoma RNA-seq data:** from 56,602 genes to **1,611 differentially expressed genes**, then pathway and microRNA enrichment, a miRNA–gene regulatory network and co-expression **switch genes (SWIM)**. Two independent analyses converge on **Calcitriol** as the most consistent drug repurposing candidate.

📊 **[Full presentation (PDF, 24 slides)](docs/LUAD_Bioinformatics_Slides.pdf)**

<p align="center"><img src="figures/00_overview.png" width="900" alt="Volcano plot, PCA and SWIM heat cartography"></p>

## Key results

| | |
|---|---|
| 🧬 **1,611 DEGs** | 734 up-regulated (45.6%) and 877 down-regulated (54.4%) in tumor vs. normal tissue (\|logFC\| > log2(2.13), adj. p < 0.01) |
| 📈 **Clean separation** | PC1 alone explains **52.8%** of the variance and separates tumor from normal samples; unsupervised clustering finds the same two groups without labels |
| 🔁 **Pathways** | Up: **Cell Cycle** and **p53 signaling** (proliferative program). Down: **Cell Adhesion Molecules** (loss of tissue architecture, invasion) |
| 🎯 **Hub regulators** | hsa-miR-335-5p (257 target genes), hsa-miR-124-3p (157), hsa-miR-193b-3p (92) |
| 💊 **Drug candidate** | **Calcitriol** is the only therapeutic candidate found by both the miRNA hub network and the SWIM switch-gene analysis |

## Pipeline

```mermaid
flowchart LR
    A["TCGA-LUAD RNA-seq<br/>56,602 genes × 594 samples"] --> B["Paired samples only<br/>57 tumor/normal pairs"]
    B --> C["log2 + IQR filter<br/>(50th percentile)"]
    C --> D["Differential expression<br/>1,611 DEGs"]
    D --> E["Validation<br/>PCA, clustering, survival, smoking"]
    D --> F["KEGG pathway<br/>enrichment"]
    F --> G["miRNA-target enrichment<br/>(MIENTURNET)"]
    G --> H["miRNA–gene network<br/>(Cytoscape)"]
    D --> I["Co-expression switch genes<br/>(SWIM)"]
    H --> J["Drug repurposing<br/>(DSigDB)"]
    I --> J
    J --> K["Candidate: Calcitriol"]
```

## 1 · Dataset and clinical context

The original **TCGA-LUAD** matrix contains **56,602 genes × 594 samples** (535 tumor, 59 normal). Only patients with both a tumor and a normal sample were kept, so that every comparison is **paired**. The cohort has a median of **40 pack-years**, which reflects heavy smoking exposure.

| Survival by AJCC stage | Pack-years |
|:---:|:---:|
| <img src="figures/02_survival_by_stage.png" width="430"> | <img src="figures/01_pack_years.png" width="330"> |

Overall survival differs sharply by stage (log-rank **p < 0.0001**). Stage I patients are above 70% survival at 100 months, while stage IV patients reach near-zero survival by 50 months. This motivates the search for early biomarkers and new therapeutic targets.

## 2 · Preprocessing and differential expression

- **log2 transform**, then removal of low-variability genes: those with an IQR below the 50th percentile.
- **DEG thresholds:** |logFC| > log2(2.13) and adjusted p-value < 0.01.
- **Result:** a **1,611 genes × 114 samples** matrix.

| Before filtering | After filtering | Up vs. down |
|:---:|:---:|:---:|
| <img src="figures/04_volcano_before_filtering.png" width="280"> | <img src="figures/04_volcano_after_filtering.png" width="280"> | <img src="figures/04_up_vs_down_degs.png" width="260"> |

## 3 · Validation of the signal

| Hierarchical clustering | PCA |
|:---:|:---:|
| <img src="figures/05_heatmap_clustering.png" width="430"> | <img src="figures/05_pca.png" width="430"> |

Both methods split **tumor and normal samples into two clean groups without using the labels**, which confirms that the DEGs capture a robust biological signal.

The mean DEG expression **tends to increase with smoking intensity** (light → moderate → heavy smokers). The difference is **not statistically significant** in this cohort (Kruskal-Wallis p = 0.424), consistent with the small number of patients per group ([figure](figures/06_degs_vs_smoking.png)).

## 4 · Pathways, microRNAs and key genes

| Up-regulated (KEGG) | Down-regulated (KEGG) |
|:---:|:---:|
| <img src="figures/07_kegg_up.png" width="400"> | <img src="figures/07_kegg_down.png" width="400"> |

For each key pathway, a **microRNA-target enrichment** identifies its strongest candidate regulator, and one representative gene is checked tumor vs. normal:

| Pathway | Top miRNA regulator | Key gene | Gene in tumor |
|---|---|---|---|
| Cell Cycle | hsa-miR-193b-3p | **CDC20** (APC/C activator, mitotic checkpoint) | ⬆ logFC 2.75, adj. p = 1.7e-19 |
| p53 signaling | hsa-miR-24-3p | **CCNB1** (Cyclin B1, forms a complex with CDK1) | ⬆ logFC 2.36, adj. p = 4.6e-19 |
| Cell Adhesion Molecules | hsa-miR-6770-5p | **JAM2** (tumor suppressor) | ⬇ logFC −1.86, adj. p = 5e-27 |

| CDC20 | CCNB1 | JAM2 |
|:---:|:---:|:---:|
| <img src="figures/09_cdc20.png" width="270"> | <img src="figures/09_ccnb1.png" width="270"> | <img src="figures/09_jam2.png" width="270"> |

The direction of all three genes matches the literature: CDC20 and CCNB1 overexpression is linked to poor prognosis, and JAM2 loss to invasion and metastasis (see the references in the slides).

## 5 · miRNA–gene network and switch genes

**Cytoscape network:** three hub miRNAs dominate the regulation of the DEGs. hsa-miR-335-5p controls 257 genes, hsa-miR-124-3p 157 and hsa-miR-193b-3p 92.

<p align="center"><img src="figures/10_network_mir193b.png" width="520" alt="hsa-miR-193b-3p target network"></p>

**SWIM** compares the co-expression network of normal samples with that of tumor samples. It finds the **switch genes**, whose connectivity changes between the two conditions. In the heat cartography, the colour shows each gene's average correlation with its neighbours (APCC).

<p align="center"><img src="figures/12_swim_heat_cartography.png" width="520" alt="SWIM heat cartography"></p>

## 6 · Drug repurposing (DSigDB)

Drug-signature enrichment was run on the targets of each hub miRNA and on the SWIM switch genes:

| Candidate | miRNA hubs (all 3) | SWIM switch genes | Verdict |
|---|:---:|:---:|---|
| **Calcitriol** | ✅ | ✅ | **Most consistent candidate.** Antiproliferative activity in lung cancer, and restores EGFR-TKI sensitivity in EGFR-mutant LUAD |
| Estradiol | ✅ | ✅ | Not a direct therapy, but it points to **estrogen signaling** as a key regulatory axis |
| Tetradioxin (TCDD) | ✅ | — | Excluded: a known carcinogen |

| miRNA hub drugs | SWIM switch-gene drugs |
|:---:|:---:|
| <img src="figures/11_dsigdb_mir335.png" width="400"> | <img src="figures/13_dsigdb_swim.png" width="400"> |

## Tools

**R** (differential expression, filtering, PCA, clustering, survival analysis, plots) · **Enrichr + DSigDB** (drug-signature enrichment) · **MIENTURNET** (miRNA-target enrichment) · **Cytoscape** (regulatory network) · **SWIM** (switch genes in co-expression networks)

Full citations of the tools and of the 16 papers used to validate the findings are on slides 22–23 of the [presentation](docs/LUAD_Bioinformatics_Slides.pdf).

## Skills demonstrated

`Bioinformatics` · `Transcriptomics / RNA-seq` · `TCGA` · `Differential expression analysis` · `Survival analysis (Kaplan-Meier)` · `PCA & clustering` · `Functional enrichment (KEGG)` · `miRNA regulatory networks` · `Network biology` · `Drug repurposing` · `R` · `Data visualization` · `Scientific communication`

## Author

**Andrei Rares Grigore**
