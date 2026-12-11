---
title: About me
nav_order: 1
permalink: /more-about-me/
---


<style>
.profile-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  margin: 1rem 0 1.5rem;
}

.profile-intro {
  flex: 1;
  min-width: 0;
}

.profile-intro h1 {
  font-size: clamp(1.8rem, 3vw, 2.6rem);
  line-height: 1.2;
  margin: 0 0 0.8rem;
}

.profile-role {
  font-size: 1.15rem;
  font-weight: 600;
  margin-bottom: 0.3rem;
}

.profile-specialty {
  font-size: 1rem;
  color: #666;
  line-height: 1.5;
  margin-bottom: 0.8rem;
}

.profile-founder {
  font-size: 0.95rem;
  margin: 0;
}

.profile-photo {
  width: 180px;
  height: 180px;
  flex-shrink: 0;
  border-radius: 50%;
  object-fit: cover;
  object-position: center;
  border: 3px solid #e5e5e5;
}

.profile-links {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin: 1.2rem 0 2rem;
}

.profile-links a {
  display: inline-flex;
  align-items: center;
}

.profile-links img {
  max-width: 100%;
  height: auto;
}

@media (max-width: 600px) {
  .profile-header {
    flex-direction: column-reverse;
    align-items: flex-start;
    gap: 1rem;
  }

  .profile-photo {
    width: 140px;
    height: 140px;
  }

  .profile-intro h1 {
    font-size: 1.8rem;
  }
}
</style>

<div class="profile-header">

  <div class="profile-intro">

    <h2>Cynthia Soto-Cardinault, PhD</h2>
    
    <p class="profile-founder">
      Founder &amp; Lead Scientist,
      <a href="https://el-arkhe.github.io" target="_blank" rel="noopener noreferrer">
        Arkhe MultiOmics
      </a>
    </p>

    <div class="profile-role">
      Computational Biology Consultant &amp; Multi-Omics Specialist
    </div>

    <div class="profile-specialty">
      Single-cell, single-nucleus &amp; spatial omics ·
      Reproducible bioinformatics workflows
    </div>

  </div>



<img
  class="profile-photo"
  src="{{ '/assets/images/cynthia.png' | relative_url }}"
  alt="Cynthia Soto-Cardinault"
  width="180"
  height="180"
>


</div>

<div class="profile-links">

  <a href="mailto:elarkhe@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-red?style=flat&amp;logo=gmail" alt="Email">
  </a>

  <a href="https://el-arkhe.github.io" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Arkhe-Multiomics-purple?style=flat" alt="El Arkhe">
  </a>

  <a href="https://orcid.org/0000-0002-6877-514X" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/ORCID-Researcher-green?style=flat&amp;logo=orcid" alt="ORCID">
  </a>

</div>

---

## Profile

I am a **computational biologist and multi-omics specialist** with a background in computer science, molecular biology and computational genomics.

I lead bioinformatics projects from the scientific question to a result a team can act on: defining scope, choosing the right analytical approach, and delivering findings that are **reproducible, documented and traceable to their source data**.

My research experience spans **human neurogenomics and plant molecular biology**, with hands-on expertise in single-nucleus transcriptomics, chromatin accessibility and spatial data.

As founder of <a href="https://el-arkhe.github.io" target="_blank" rel="noopener noreferrer"><strong>Arkhe MultiOmics</strong></a>, I lead consulting and training projects for academic research groups and biotech companies.

---

## How I Work

Every project follows the same principles, whatever the dataset:

- **Scope before analysis.** We agree on the biological question, the data and the decision criteria before any heavy computation starts.
- **Staged delivery with explicit decisions.** Work is delivered in stages, each with a short report, so the client confirms direction at each step rather than at the end.
- **Transparent budgets.** Estimates are given per stage, with a not-to-exceed limit and any additional hours agreed in advance.
- **Reproducibility by default.** Analyses run in pinned, documented environments that the client's team can rerun and extend.
- **Every number has a source.** Each figure and value in a report points to the table and script that produced it.

---

## Selected Engagements

<!-- Confirm with each client before publishing; keep descriptions anonymized. -->

**Single-cell RNA-seq training** · Arkhe MultiOmics, 2026  
Hands-on workshop built on real datasets, with openly available materials <a href="https://github.com/el-arkhe/scrnaseq-workshop" target="_blank" rel="noopener noreferrer">on Arkhe-GitHub, 2026</a>.

**Single-nucleus transcriptomics for target discovery** · US biotech · 2026  
Hypothalamic 10x snRNA-seq analysis (~36,000 nuclei, three preparations) to assess where a transcriptional regulator and its partner factors are expressed.   
Delivered code, staged reports, a quantitative definition of "cell-type restricted" expression, and a reproducible environment the client's team can rerun.

**Multi-omic spatial mapping of the human habenula** · Lieber Institute for Brain Development · 2023-2026  
Contributed to collaborative neurogenomics research integrating 10x multiomic snRNA-seq + snATAC-seq (chromatin accessibility) and spatial transcriptomics (SRT) data.  
 Led the computational work, methods and data curation to formal analysis, visualization and the first draft of the paper.   
 Available on <a href="https://www.biorxiv.org/content/10.64898/2026.09.30.755667v2" target="_blank" rel="noopener noreferrer">BioRxiv preprint Server, 2026</a>.

**Co-expression network analysis of plant defense** · Centro de Investigación Científica de Yucatán (CICY) · 2018-2023   
Contributed to study plant-pathogen gene interactions that response to ascomycete fungi in *Arabidopsis Thaliana*. This work integrated Illumina bulk RNA-seq data compared co-expression networks of healthy and infected plants, identifing one infection-specific gene module linked to two pathogens and enriched for defense functions.   
Led the biology and computational work, methods and data curation to formal analysis, visualization and full draft of the paper.   
Available on  <a href="https://www.mdpi.com/2073-4425/14/12/2223" target="_blank" rel="noopener noreferrer">Network Analysis of Publicly Available RNA-seq Provides Insights into the Molecular Mechanisms of Plant Defense against Multiple Fungal Pathogens in Arabidopsis thaliana, 2023</a>.

---

## Consulting & Training

Through **Arkhe MultiOmics** I offer:

- **Omics data analysis:** single-cell and single-nucleus RNA-seq, snATAC-seq and multiome, spatial transcriptomics, and bulk RNA-seq with co-expression networks.
- **Specialized training:** hands-on workshops that build in-house analytical capacity in research teams and institutions.

<a href="https://el-arkhe.github.io" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Arkhe%20MultiOmics-Services%20%26%20Workshops-purple?style=for-the-badge" alt="Arkhe MultiOmics"></a>

---

## Research Interests

- **Neuroscience & disease:** single-nucleus, chromatin accessibility and spatial data to study cellular heterogeneity and molecular organization in the brain.
- **Plant–pathogen interactions:** transcriptomics and gene co-expression networks to study plant defense, with growing interest in single-cell and spatial methods.

I am particularly interested in integrative approaches that combine transcriptomic, epigenomic and spatial information.

---

## Publications

### Computational biology

Montgomery KD, Werner JM, Eagles NJ, Liu C, **Cardinault CS**, Bach SV, Chandra A, Zhang R, Maguire SE, Divecha HR, et al.  
[Multi-omic spatial mapping of the human habenula defines the molecular and anatomical organization of medial and lateral subregions.](https://www.biorxiv.org/content/10.64898/2026.09.30.755667v2)  
***bioRxiv.*** 2026. **Preprint.** DOI: 10.64898/2026.09.30.755667

**Soto-Cardinault C,** Childs KL, Góngora-Castillo E.  
[Network Analysis of Publicly Available RNA-seq Provides Insights into the Molecular Mechanisms of Plant Defense against Multiple Fungal Pathogens in *Arabidopsis thaliana*.](https://pubmed.ncbi.nlm.nih.gov/38137044/)  
***Genes (Basel).*** 2023 Dec 16;14(12):2223

**Soto-Cardinault CG,** Duarte-Aké F, De-la-Peña C, Góngora-Castillo E.  
[DNA Methylation and Transcriptomic Next-Generation Technologies in Cereal Genomics.](https://pubmed.ncbi.nlm.nih.gov/31541439/)  
***Methods Mol Biol.*** 2020;2072:65–84

### Education & training research

Soto C, Ucán JP, Aguilar RA.  
[Diseñando entornos virtuales de aprendizaje para el análisis de la colaboración con UWE.](https://biblat.unam.mx/en/revista/abstraction-application/articulo/disenando-entornos-virtuales-de-aprendizaje-para-el-analisis-de-la-colaboracion-con-uwe)  
***Abstraction & Application.*** 2018;20

Soto C, Menéndez V, Aguilar R.  
[Interoperabilidad entre el LMS Moodle y aplicaciones educativas utilizando IMS-LTI.](https://www.scielo.org.mx/scielo.php?script=sci_arttext&pid=S1665-61802015000200024)  
***Revista Apertura.*** 2015

Soto C, Menéndez V, Aguilar R.  
[Methodological framework for collaborative virtual learning environments integrated with LMS.](https://library.iated.org/view/SOTO2014AME)  
***EDULEARN14 Proceedings.*** 2014

---

## Technical Expertise

- **Programming & environments:** R, Python, Bash/Shell, Linux, HPC (SLURM/SGE), Git/GitHub.
- **Single-cell & spatial analysis:** Seurat, Signac, SpatialExperiment, spatialLIBD, scran, scater, bluster.
- **Transcriptomics & network analysis:** WGCNA, DESeq2, ggplot2, tidyverse, ComplexHeatmap.
- **10x Genomics pipelines:** Cell Ranger, Cell Ranger ARC, Space Ranger.
- **RNA-seq preprocessing & quantification:** FastQC, Trimmomatic, STAR, HISAT2, Salmon, Kallisto, HTSeq.

---

## Background & Education

My path combines **computer science, molecular biology and computational genomics**. During my PhD at the **Centro de Investigación Científica de Yucatán (CICY)** I studied plant defense mechanisms with bulk RNA-seq and co-expression networks. At the **Lieber Institute for Brain Development (LIBD)** I contributed to neurogenomics research integrating single-nucleus, chromatin accessibility and spatial data.

**PhD in Biological Sciences**, Biotechnology specialization  
Centro de Investigación Científica de Yucatán (CICY), Mexico · 2019–2023

**MSc in Computer Science**  
Universidad Autónoma de Yucatán, Mexico · 2013–2016

**BSc in Computer Science**  
Universidad Autónoma de Tamaulipas, Mexico

More details: [Education](https://www.linkedin.com/in/cynthiacardinault/details/education/) · [Honors & Awards](https://www.linkedin.com/in/cynthiacardinault/details/honors/)

---

## Let's Work Together

I work with **research laboratories, principal investigators, biotech and pharma companies, and institutions worldwide**, whether you need a scoped analysis project, a second opinion on existing results, or training for your team.

[![Contact](https://img.shields.io/badge/Contact-elarkhe%40gmail.com-purple?style=for-the-badge&logo=gmail)](mailto:elarkhe@gmail.com)

---

*Updated: December 2026*

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=el-arkhe.scrnaseq-workshop)

© Arkhe Multiomics
