### Project Plan for Paper II: Systems Biology of Industrial Oxytetracycline Production in *Streptomyces rimosus*

#### Overview
- **Title**: Re-analysis of genomic and transcriptomic mechanisms driving oxytetracycline hyperproduction in *Streptomyces rimosus*.
- **Goal**: Reproduce and extend the analyses from Beganovic et al. (2023) to uncover how mutations and gene expression changes in a hyperproducer strain (HP126) differ from the wild-type (R7), focusing on genome assembly, differential expression, and synteny.
- **Data Types**:
  - **Nanopore long reads**: De novo assembly of HP126 and R7 genomes.
  - **Illumina short reads**: Polishing assemblies and SNP detection.
  - **RNA-Seq reads**: Differential expression between HP126 and R7 under specific conditions (mannitol vs. starch media).
- **Source**: Sequence Read Archive (SRA) via BioProjects PRJNA756560 (R7) and PRJNA853543 (HP126). The raw data is stored on UPPMAX at /proj/uppmax2025-3-3/Genome_Analysis/Paper_II/DNAorRNA_folder/. These files are large, so soft links will be created to individual files (e.g., SRR123456.fastq.gz) rather than copying them to /home/, which has a 32GB limit.
- **Duration**: 50 days (March 28th – May 28th, 2025).


#### Project Structure
- **GitHub Repository**: `Genom-Analysis` 
***

  - `code/` – Scripts 
  - Wiki – Project plan, methods, results.

#### Tools and Algorithms (Based on Appendix I)
- **Assembly**: Flye (Nanopore), Pilon (polishing with Illumina).
- **Quality Control**: FastQC, Trimmomatic.
- **Annotation**: Prokka.
- **Mapping**: BWA or HISAT2.
- **Expression**: featureCounts, DESeq2.
- **Synteny**: MUMmer.
- **Extras**: eggNOG-mapper (functional annotation), BCFtools (SNPs).

#### Time Frame and Checkpoints
- **Start**: March 28th, 2025.
- **End**: May 28th, 2025 (presentations).
- Key deadlines from Appendix III:
  - April 1st: GitHub setup.
  - April 3rd: Project plan submission.
  - April 10th: Genome assembly.
  - April 25th: Annotation.
  - May 9th: RNA mapping.
  - May 23rd: Wiki finalized, GitHub link shared.
  - May 27th: Slides uploaded to Studium.
  - May 28th: 10-min presentation.

---

### Detailed 50-Day Plan

#### **Days 1–4: Setup and Planning**
- **Tasks**:
  - **Paper Review**: Study Beganovic et al. (2023) for methods and hypotheses.
  - **Define Aims**: Identify mutations and expression changes linked to oxytetracycline hyperproduction.
  - **Data Prep**:
  - **GitHub**:
    - Create repo: 
`https://github.com/marziehhhh/Genom-Analysis`.
    - Clone to UPPMAX:
      ```bash
      git clone 
https://github.com/marziehhhh/Genom-Analysis.git
      cd Genom-Analysis
      ```
    - Initialize with README.md and folder structure.
  - **Plan**: Draft workflow (Nanopore assembly → polishing → annotation → RNA-Seq → synteny).
- **Outcome**:
  - Repo ready by April 1st (compulsory).
  - Project plan draft for April 3rd.


#### **Days 5–9 (April 1st – April 5th): Genome Assembly**
- **Tasks**:
  - **Link Data**
  - **Quality Check**: Use FastQC (Appendix I)
  - **Assembly with Flye** (Appendix I)
  - **Submit as Batch Job** (April 3rd reservation)
- **Outcome**:
  - Draft assemblies by April 7th (checkpoint).
  - Stats (contigs, N50) in Wiki.

#### **Days 10–14: Polishing**
- **Tasks**:
  - **Preprocess Illumina Reads**:
    - Trimmomatic:
    - Post-QC with FastQC.
  - **Polish with Pilon**:
  - **Repeat for R7**.
- **Outcome**:
  - Polished genomes by April 10th (checkpoint).
  - Mapping stats in Wiki.


#### **Days 15–18: Assembly Evaluation**
- **Tasks**:
  - **QUAST**:
  - **BUSCO**:
- **Outcome**:
  - Quality metrics (e.g., N50, completeness) in Wiki.


#### **Days 19–22: Annotation**
- **Tasks**:
  - **Prokka**:
  - **Repeat for R7**.
- **Outcome**:
  - Annotated genomes by April 25th.
  - Gene counts in Wiki.


#### **Days 23–27: RNA-Seq Preprocessing**
- **Tasks**:
  - **FastQC**:
  - **Trimmomatic**:
- **Outcome**:
  - Trimmed RNA-Seq data by May 2nd (checkpoint).


#### **Days 28–32: RNA-Seq Mapping**
- **Tasks**:
  - **HISAT2**:
- **Outcome**:
  - BAM files by May 9th.


#### **Days 33–37: Differential Expression**
- **Tasks**:
  - **featureCounts**:
  - **DESeq2**:
- **Outcome**:
  - DE results by May 20th (checkpoint).


#### **Days 38–41: Synteny**
- **Tasks**:
  - **MUMmer**:
- **Outcome**:
  - Synteny plot in Wiki.


#### **Days 42–45: Extra Analyses**
- **Tasks**:
  - **eggNOG-mapper**:
  - **BCFtools** (SNPs):
- **Outcome**:
  - Functional insights and SNPs for grade 5.


#### **Days 46–48: Documentation**
- **Tasks**:
  - Finalize Wiki with methods, results, and interpretations.
  - Push all code and outputs to GitHub.
- **Outcome**:
  - Repo ready by May 23rd.

#### **Day 49: Presentation Prep**
- **Tasks**:
  - Create slides: Intro, Methods, Results, Conclusions.
  - Upload to Studium by May 27th.
- **Outcome**:
  - Slides ready.

#### **Day 50 (May 28th): Presentation**

***
``