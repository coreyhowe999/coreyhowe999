# Hi, I'm Corey 👋

Bioinformatics & protein-engineering engineer. I build reproducible pipelines for sequencing data and design loops for protein discovery — Nextflow on the wet-lab side, ESM-family models on the design side.

## Featured projects

### 🧬 [nf-rnaseq-quant](https://github.com/coreyhowe999/nf-rnaseq-quant)
Bulk RNA-seq transcript quantification in **Nextflow DSL2** — FastQC + fastp + Salmon + MultiQC. Docker / Singularity / Conda / Slurm profiles, end-to-end CI on a yeast test dataset.

### 🧪 [nf-variant-calling](https://github.com/coreyhowe999/nf-variant-calling)
Germline short-variant calling in **Nextflow DSL2** — BWA-MEM2 → samtools markdup → bcftools mpileup/call → MultiQC. Tunable ploidy (diploid default, haploid for bacterial/viral), per-process resource tiers, end-to-end CI on a SARS-CoV-2 mini-dataset.

### 🔬 [esm-design](https://github.com/coreyhowe999/esm-design)
Protein sequence design loop in **Python** — single-point variant generation, ESMC pseudo-log-likelihood scoring, ESMFold structure prediction + pLDDT ranking. Library + `esm-design` CLI; CI across Python 3.10–3.12.

### 🧫 [seq2func](https://github.com/coreyhowe999/seq2func)
De novo transcriptome assembly & protein annotation platform — Nextflow pipeline backing a Next.js web app for browsing assemblies, ORFs, and functional annotations.

### ⚡ [RSO](https://github.com/coreyhowe999/RSO)
Modal app for protein-binder sequence design using the [RSO method](https://www.science.org/doi/10.1126/science.adq1741) on top of ColabDesign — give it a target PDB, get back designed binder sequences.

## Tech I work with

**Pipelines:** Nextflow (DSL2), Docker, Singularity, Slurm, Modal, conda
**Bioinformatics:** BWA-MEM2, samtools, bcftools, Salmon, fastp, FastQC, MultiQC, BLAST, TransDecoder
**Protein / ML:** ESMC, ESMFold, ColabDesign, BindCraft, PyTorch, transformers
**Apps:** Python (typed, tested), Next.js / TypeScript, REST + GraphQL

## Reach out

[github.com/coreyhowe999](https://github.com/coreyhowe999) · open to bioinformatics / ML-for-bio roles
