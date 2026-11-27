# Comparative Analysis of Antimicrobial Resistance Markers in *Escherichia coli* Genomes

## 1. Project Overview

This project focuses on the comparative analysis of antimicrobial resistance (AMR)-associated markers across ten *Escherichia coli* genome assemblies.

The genome data were obtained from the NCBI RefSeq database and analysed using bioinformatics tools available through Galaxy Europe. The study includes identification of AMR-associated elements, comparison of their distribution across genomes, antibiotic class analysis and genome assembly quality assessment.

## 2. Aim

To identify and compare antimicrobial resistance-associated markers in ten *Escherichia coli* genomes using bioinformatics tools.

## 3. Objectives

- To collect ten *E. coli* genome assemblies from NCBI RefSeq.
- To assess genome assembly quality using QUAST.
- To identify AMR-associated elements using AMRFinderPlus.
- To compare the presence and absence of identified AMR-associated elements across the genomes.
- To analyse the distribution of AMR-associated elements across antibiotic classes.
- To compare selected stress-associated markers separately.
- To present the findings using tables, charts and comparative analysis.

## 4. Dataset

The study includes ten *Escherichia coli* genome assemblies obtained from the NCBI RefSeq database.

Each genome was assigned a sample identifier from EC01 to EC10 for easier organisation and comparison.

The genome accession numbers and corresponding NCBI records are included in the research report.

## 5. Tools and Resources Used

- **NCBI RefSeq:** Used to obtain genome assembly data.
- **Galaxy Europe:** Used as the bioinformatics analysis platform.
- **AMRFinderPlus:** Used to identify antimicrobial resistance-associated elements.
- **QUAST:** Used to assess genome assembly quality.
- **Microsoft Excel:** Used for data organisation, comparative analysis and visualisation.

## 6. Methodology

The project was carried out through the following steps:

1. Collection of ten *E. coli* genome assemblies from NCBI RefSeq.
2. Organisation of genome sequences in FASTA format.
3. Assessment of genome assembly quality using QUAST.
4. Identification of AMR-associated elements using AMRFinderPlus.
5. Preparation of AMR summary and gene presence–absence comparisons.
6. Analysis of antibiotic class distribution.
7. Separate comparison of selected stress-associated markers.
8. Preparation of comparative tables and charts.

## 7. Major Analyses

The project includes:

- AMR-associated element identification.
- AMR summary across ten genome samples.
- AMR gene presence–absence analysis.
- Antibiotic class distribution analysis.
- Stress-associated marker comparison.
- Genome assembly quality assessment.
- Graphical representation of comparative findings.

The detailed results, tables and figures are presented in the research report.

**Note:** No hits reported by AMRFinderPlus should not be interpreted as proof that a genome has no antimicrobial resistance.

## 8. Repository Structure

The repository contains the following organised folders:

- `01_fasta_sequences` – Genome sequences in FASTA format.
- `02_original_ncbi_genomes` – Original downloaded genome files.
- `03_genome_metadata` – Genome metadata and accession information.
- `04_raw_tools` – Raw outputs generated from bioinformatics tools.
- `05_assembly_quality` – Genome assembly quality results.
- `06_amr_analysis` – AMR-associated element data and comparative analysis.
- `07_figures` – Charts and visualisations.
- `08_report` – Detailed research report.

## 9. Limitations

This study is based on ten selected *E. coli* genome assemblies. The AMRFinderPlus results represent computationally identified resistance-associated elements and do not independently confirm phenotypic antibiotic resistance. Experimental validation would be required to establish actual antimicrobial susceptibility.

## 10. References

- Afgan, E., et al. (2018). The Galaxy platform for accessible, reproducible and collaborative biomedical analyses. *Nucleic Acids Research*.
- Feldgarden, M., et al. (2021). AMRFinderPlus and the Reference Gene Catalog facilitate examination of the genomic links among antimicrobial resistance, stress response, and virulence. *Scientific Reports*.
- Gurevich, A., et al. (2013). QUAST: Quality assessment tool for genome assemblies. *Bioinformatics*.
- O'Leary, N. A., et al. (2016). Reference sequence (RefSeq) database at NCBI: Current status, taxonomic expansion, and functional annotation. *Nucleic Acids Research*.

---

**Project Category:** Bioinformatics | Comparative Genomics | Antimicrobial Resistance

**Organism:** *Escherichia coli*

**Number of Genomes Analysed:** 10