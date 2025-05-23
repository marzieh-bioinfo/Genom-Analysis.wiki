**Introduction**
This project re-analyzes genomic and transcriptomic data from *Streptomyces rimosus* wild-type (R7) and its oxytetracycline-hyperproducing mutant (HP126), as originally studied by Beganovic et al. (2023). The primary goal is to identify and characterize key genomic alterations and differential gene expression patterns that contribute to the enhanced antibiotic production in the HP126 strain. We hypothesize that HP126 shows major changes in its genome structure and increased expression of the genes involved in oxytetracycline production and precursor pathways, consistent with the findings of Beganovic et al.

**I. GENOME ANALYSIS**

**A. Quality Control and Preprocessing of Sequencing Reads**

Raw Illumina paired-end reads for the HP126 strain (SRR24413065) and R7 strain (SRR24413071) were evaluated using FastQC (v0.11.9) to assess their initial quality.


The FastQC analysis (summarized in Table 1) indicated that while forward reads were generally of high quality, the reverse reads for both strains showed a common Illumina issue: a decline in per-base quality scores towards the 3' end. This resulted in a 'Fail' status for the 'Per base sequence quality' module for these reverse reads (see example in Figure 1A for HP126 reverse read). The GC content was approximately 71-72% for all samples.

**[Table 1: Summary of Raw Illumina Read FastQC Metrics]**

| Strain | Filename                 | Read Type | Total Sequences | %GC | FastQC: Per base seq. quality |
| :----- | :----------------------- | :-------- | :-------------- | :-- | :---------------------------- |
| HP126  | SRR24413065_1.fastq.gz   | Forward   | 1,183,170       | 71% | Pass                          |
| HP126  | SRR24413065_2.fastq.gz   | Reverse   | 1,183,170       | 72% | **Fail**                      |
| R7     | SRR24413071_1.fastq.gz   | Forward   | 1,433,028       | 71% | Pass                          |
| R7     | SRR24413071_2.fastq.gz   | Reverse   | 1,433,028       | 72% | **Fail**                      |

**[Figure 1: Example FastQC Per Base Sequence Quality Plots for Raw Reverse Reads]**
    *   **Panel A:** HP126 Reverse (SRR24413065_2) - Illustrating 3'-end quality drop.

<div style="display: flex; gap: 10px; border: 2px solid #ccc; padding: 10px; justify-content: center;">

  <img src="https://github.com/user-attachments/assets/9414aa22-75d5-48c2-a87d-2551487fd247"
       alt="Screenshot 1"
       width="500"
       style="border: 1px solid #999; padding: 5px;" />

  <img src="https://github.com/user-attachments/assets/d11dca4f-0bc5-4e22-afba-716974a0c9b4"
       alt="Screenshot 2"
       width="500"
       style="border: 1px solid #999; padding: 5px;" />

</div>

*Interpretation: The initial quality check confirmed good forward reads but highlighted the need for trimming the reverse reads due to poor 3'-end quality, ensuring higher fidelity data for subsequent genome polishing.*

![Per Base Quality Score at 3' End (Reverse Reads)](https://github.com/user-attachments/assets/78234438-4ad5-44c5-ad8c-0ada8e03cd66)
