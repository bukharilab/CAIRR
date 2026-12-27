<div align="center">

<img src="banner.svg" alt="CAIRR research identity" width="900">

# CAIRR
### CEDAR-AIRR | Standards-compliant immune repertoire data submission

**Better metadata. Reusable evidence. Reproducible science.**

[Bukhari Lab](https://bukharilab.org/) · [Research portfolio](https://github.com/bukharilab) · [Hugging Face](https://huggingface.co/BukhariLab)

</div>

---
## The problem

Immune repertoire sequencing experiments depend on well-described data. Inconsistent terms and missing experimental context reduce findability, interoperability and reproducibility. CAIRR helps researchers prepare standards-compliant, ontology-linked metadata and submit AIRR sequencing studies to NCBI repositories.

## Pipeline

```mermaid
flowchart LR
 A[Experiment metadata and sequence files] --> B[MiAIRR-aligned templates]
 B --> C[CEDAR ontology-based validation]
 C --> D[Submission pipeline]
 D --> E[NCBI BioProject]
 D --> F[NCBI BioSample]
 D --> G[Sequence Read Archive]
 classDef teal fill:#d9f1ee,stroke:#087d80,color:#12313c;
 class B,C,D teal;
```

For example, a researcher can select an ontology identifier rather than relying on different spellings of the same cell type. The original paper explains validation for organism, disease, cell type and tissue.

## Publications and software

- Bukhari et al. (2018). [The CAIRR Pipeline for Submitting Standards-Compliant B and T Cell Receptor Repertoire Sequencing Studies to the National Center for Biotechnology Information Repositories](https://doi.org/10.3389/fimmu.2018.01877). *Frontiers in Immunology*, 9, 1877.
- [MiAIRR-to-NCBI implementation guide](https://docs.airr-community.org/en/stable/miairr/miairr_ncbi_overview.html) — AIRR Community standards documentation.
- [CEDAR OnDemand](https://github.com/bukharilab/CEDAROnDemand) · [Paper](https://doi.org/10.1186/s12859-018-2247-6).
- [CEDAR submission server](https://github.com/bukharilab/cedar-submission-server) · [AIRR standards](https://github.com/airr-community/airr-standards) · [AIRR Lab fork](https://github.com/bukharilab/airr-standards).

This project hub indexes the original research and component repositories. It does not provide a newly packaged executable pipeline or claim that historical services are still running. Community standards and collaborators retain their original attribution.

## Responsible research and collaboration

This is a public research program hub, not a clinical product or a claim of clinical validation. Cite the original publications and consult the individual artifact repositories for access, versioning and licensing. Restricted data and credentials are not redistributed.

**Principal investigator:** Syed Ahmad Chan Bukhari, Ph.D. · St. John's University, New York.

[Lab](https://bukharilab.org/) · [Publications](https://scholar.google.com/citations?hl=en&user=JhWJ5PEAAAAJ) · [GitHub](https://github.com/bukharilab)

## Research project page

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Project_page-efc04b?style=for-the-badge&logo=huggingface)](https://huggingface.co/spaces/BukhariLab/CAIRR) [Bukhari Lab Research Atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas) · [Lab portfolio](https://github.com/bukharilab)

**Trustworthy AI by Design — from data to deployment and beyond.**

## Explore this research

<a href="https://huggingface.co/spaces/BukhariLab/CAIRR"><img src="https://github.com/bukharilab/bukharilab/raw/refs/heads/main/research-logo-CAIRR.svg" width="250" alt="CAIRR project identity"></a>

[![Hugging Face project](https://img.shields.io/badge/Hugging_Face-Project-DBA238?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/CAIRR) [![Research Atlas](https://img.shields.io/badge/Research-Atlas-1D6670?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/ResearchAtlas)

- [Open-access paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC6105692/) · [Publisher DOI](https://doi.org/10.3389/fimmu.2018.01877)
