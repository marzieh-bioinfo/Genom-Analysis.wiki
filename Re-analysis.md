# 1. Introduction

In this project, genomic and transcriptomic data from two *Streptomyces rimosus* strains are analysed: the wild-type R7 and the mutant HP126. HP126 produces higher levels of the antibiotic oxytetracycline (OTC) than R7.

The aim is to identify which DNA changes and which gene expression changes can explain why HP126 produces more OTC than R7. To address this, the genome assemblies and annotations of the two strains are compared, and RNA‑Seq data are used to investigate differences in gene expression between HP126 and R7.

---

# 2. Sequencing Data and Quality Control

## 2.1 Illumina short reads

FastQC was used to check the quality of Illumina DNA reads for HP126 and R7. The forward reads had good quality, but the reverse reads showed low base quality at the 3' ends and failed the "Per base sequence quality" test. All files had a GC content of about 71–72%, which fits the high-GC *Streptomyces* genome (Table 1).

To improve read quality, I trimmed adapters and low-quality bases using Trimmomatic (v0.39) with paired-end mode and the TruSeq3-PE adapter file. I used the following main settings: `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:150` for DNA and `MINLEN:36` for RNA. After trimming, the number of very low-quality bases at the read ends decreased, and the trimmed reads were used in all downstream analyses.

**Table 1. FastQC summary for raw Illumina reads**

| Strain | Filename               | Read Type | Total Sequences | %GC | Per base seq. quality |
|--------|------------------------|-----------|-----------------|-----|------------------------|
| HP126  | SRR24413065_1.fastq.gz | Forward   | 1,183,170       | 71% | Pass                   |
| HP126  | SRR24413065_2.fastq.gz | Reverse   | 1,183,170       | 72% | **Fail**               |
| R7     | SRR24413071_1.fastq.gz | Forward   | 1,433,028       | 71% | Pass                   |
| R7     | SRR24413071_2.fastq.gz | Reverse   | 1,433,028       | 72% | **Fail**               |

Figure 1 shows the quality profiles of HP126 reverse reads before and after trimming, and illustrates how the low-quality tail is removed.

## 2.2 Nanopore long reads

FastQC was also used to inspect Nanopore long reads for both strains. As expected for Nanopore data, base quality scores were lower towards the ends of the reads.

No trimming was applied to the Nanopore reads. Instead, the long reads were used directly for genome assembly, and Illumina reads were used later to polish and correct the assemblies, following the approach described by Beganovic et al. (2023).

# 3. Genome Assembly and Polishing

## 3.1 De Novo Genome Assembly

Nanopore long reads were used to assemble the genomes of HP126 and R7 without a reference genome, using the Flye assembler.

### Assembly of *S. rimosus* HP126

For HP126, the Flye assembly produced 4 contigs with a total length of about 8.77 Mb (Table 2.1). The largest contig (contig_1) was about 6.99 Mb and represented the N50. A smaller contig of 550,785 bp with very high coverage (340×) matched the plasmid size reported by Beganovic et al. (2023), so contig_3 was interpreted as the plasmid.

**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_1 | 6,991,808   | 168      | N     | N      | 1     |
| contig_4 | 1,053,786   | 167      | N     | N      | 1     |
| contig_3 |   550,785   | 340      | N     | Y      | 2     |
| contig_2 |   170,366   | 244      | N     | N      | 1     |

### Assembly of *S. rimosus* R7

For R7, Flye produced 2 contigs with a total length of about 9.65 Mb (Table 2.2). The largest contig (contig_3) was 9.36 Mb and was the N50. A contig of 292,402 bp with coverage 377× matched the plasmid described in the reference, so contig_1 was considered the plasmid.

**Table 2.2: Flye Assembly Summary for *S. rimosus* R7**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_3 | 9,355,310   | 227      | N     | N      | 1     |
| contig_1 |   292,402   | 377      | N     | N      | 2     |

The bubble chart (Figure 2) visualises these assemblies and shows that R7 has a larger main chromosome and plasmid, while HP126 has more contigs and a smaller total genome size.

## 3.2 Assembly Polishing (Pilon)

Illumina reads were used with Pilon to correct base-level errors in both assemblies. Pilon improved sequence accuracy but did not change the number of contigs, so the overall genome structures remained the same.

For HP126, Pilon made 5,043 corrections, including 4,972 small insertions, 53 SNPs and 12 small deletions (Table 3.1). For R7, Pilon made 5,978 corrections, including 5,892 small insertions, 66 SNPs and 17 small deletions (Table 3.2). In both strains, small insertions were the most common type of correction.

R7 required slightly more corrections than HP126 (5,978 vs 5,043), suggesting more base-level differences from the reference, but both assemblies became more accurate after polishing.

**Table 3.1. Pilon Polishing – HP126**

| Correction Type    | Count |
|--------------------|-------|
| SNPs               | 53    |
| Small Insertions   | 4,972 |
| Small Deletions    | 12    |
| **Total**          | 5,043 |
| Contigs Post-Pilon | 4     |

**Table 3.2. Pilon Polishing – R7**

| Correction Type    | Count |
|--------------------|-------|
| SNPs               | 66    |
| Small Insertions   | 5,892 |
| Small Deletions    | 17    |
| **Total**          | 5,978 |
| Contigs Post-Pilon | 2     |

