# 1. Introduction

In this project, I analyse genomic and transcriptomic data from two *Streptomyces rimosus* strains: the wild-type R7 and the mutant HP126. HP126 produces higher levels of the antibiotic oxytetracycline (OTC) than R7.

My main question is which DNA and gene expression changes can explain why HP126 makes more OTC than R7. To answer this, I analyse the genomes and RNA‑Seq data of both strains to evaluate their DNA differences and see how gene activity differs between HP126 and R7.

----

## 2. Sequencing Data and Quality Control

### 2.1 Illumina short reads

I used FastQC to check the quality of the Illumina DNA reads for HP126 and R7. The forward reads had good quality, but the reverse reads were low quality at the 3′ ends and failed the per‑base sequence quality test. All samples had a GC content of about 71–72% (Table 1).

To improve the data, I trimmed adapters and low‑quality bases with Trimmomatic (v0.39) in paired‑end mode using the TruSeq3‑PE adapter file. I used the following main settings: `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:150` for DNA and `MINLEN:36` for RNA. After trimming, the low‑quality bases at the read ends were reduced, and I used the trimmed reads in all downstream analyses.

<table style="border-collapse: collapse; border: 1px solid #000;">
  <caption><strong>Table 1. FastQC summary for raw Illumina reads</strong></caption>
  <tr style="background-color:#e0e0e0;">
    <th style="border:1px solid #000; padding:4px;">Strain</th>
    <th style="border:1px solid #000; padding:4px;">Filename</th>
    <th style="border:1px solid #000; padding:4px;">Read type</th>
    <th style="border:1px solid #000; padding:4px;">Total sequences</th>
    <th style="border:1px solid #000; padding:4px;">%GC</th>
    <th style="border:1px solid #000; padding:4px;">Per base seq. quality</th>
  </tr>
  <tr>
    <td style="border:1px solid #000; padding:4px;">HP126</td>
    <td style="border:1px solid #000; padding:4px;">SRR24413065_1.fastq.gz</td>
    <td style="border:1px solid #000; padding:4px;">Forward</td>
    <td style="border:1px solid #000; padding:4px;">1,183,170</td>
    <td style="border:1px solid #000; padding:4px;">71%</td>
    <td style="border:1px solid #000; padding:4px;">Pass</td>
  </tr>
  <tr style="background-color:#f9f9f9;">
    <td style="border:1px solid #000; padding:4px;">HP126</td>
    <td style="border:1px solid #000; padding:4px;">SRR24413065_2.fastq.gz</td>
    <td style="border:1px solid #000; padding:4px;">Reverse</td>
    <td style="border:1px solid #000; padding:4px;">1,183,170</td>
    <td style="border:1px solid #000; padding:4px;">72%</td>
    <td style="border:1px solid #000; padding:4px; color:#b00000; font-weight:bold;">Fail</td>
  </tr>
  <tr>
    <td style="border:1px solid #000; padding:4px;">R7</td>
    <td style="border:1px solid #000; padding:4px;">SRR24413071_1.fastq.gz</td>
    <td style="border:1px solid #000; padding:4px;">Forward</td>
    <td style="border:1px solid #000; padding:4px;">1,433,028</td>
    <td style="border:1px solid #000; padding:4px;">71%</td>
    <td style="border:1px solid #000; padding:4px;">Pass</td>
  </tr>
  <tr style="background-color:#f9f9f9;">
    <td style="border:1px solid #000; padding:4px;">R7</td>
    <td style="border:1px solid #000; padding:4px;">SRR24413071_2.fastq.gz</td>
    <td style="border:1px solid #000; padding:4px;">Reverse</td>
    <td style="border:1px solid #000; padding:4px;">1,433,028</td>
    <td style="border:1px solid #000; padding:4px;">72%</td>
    <td style="border:1px solid #000; padding:4px; color:#b00000; font-weight:bold;">Fail</td>
  </tr>
</table>


Figure 1 shows the quality profiles of HP126 reverse reads before and after trimming and how the low‑quality tail was removed.

**Figure 1: FastQC quality plot for HP126 reverse reads (before and after trimming)**



**Figure 1: FastQC Quality Plot HP126 Reverse Reads (before and after Trimming)**

This image illustrates the low-quality ends that were removed to improve data reliability.

<table>
  <tr>
    <td>
     <img src="https://github.com/user-attachments/assets/9414aa22-75d5-48c2-a87d-2551487fd247" width="480" alt="Screenshot 1" style="border: 1px solid #ccc;"/>
    </td>
 <td> </td>
    <td>
     <img src="https://github.com/user-attachments/assets/d11dca4f-0bc5-4e22-afba-716974a0c9b4" width="480" alt="Screenshot 2" style="border: 1px solid #ccc;"/>
    </td>
  </tr>
</table>


## 2.2 Nanopore long reads

FastQC was also used to inspect Nanopore long reads for both strains. As expected for Nanopore data, base quality scores were lower towards the ends of the reads.

No trimming was applied to the Nanopore reads. Instead, the long reads were used directly for genome assembly, and Illumina reads were used later to polish and correct the assemblies, following the approach described by Beganovic et al. (2023).

---

# 3. Genome Assembly and Polishing

## 3.1 De Novo Genome Assembly

Nanopore long reads were assembled with Flye (v2.9) because it is designed for noisy long reads and produces highly contiguous bacterial genomes. Long reads from HP126 and R7 were assembled separately, each using an estimated genome size of 9.7 Mb and 4 threads.

### Assembly of *S. rimosus* HP126

For HP126, the Flye assembly produced 4 contigs with a total length of about 8.77 Mb (Table 2.1). The largest contig (contig_1) was about 6.99 Mb and was the N50. A smaller contig of 550,785 bp with very high coverage (340×) matched the plasmid size reported by Beganovic et al. (2023), so contig_3 was interpreted as the plasmid.

**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_1 | 6,991,808   | 168      | N     | N      | 1     |
| contig_4 | 1,053,786   | 167      | N     | N      | 1     |
| contig_3 |   550,785   | 340      | N     | Y      | 2     |
| contig_2 |   170,366   | 244      | N     | N      | 1     |

### Assembly of *S. rimosus* R7

For R7, Flye produced 2 contigs with a total length of about 9.65 Mb (Table 2.2). The largest contig (contig_3) was 9.36 Mb and was the N50. A contig of 292,402 bp with coverage 377× matched the reported plasmid size, so contig_1 was considered the plasmid.

**Table 2.2: Flye Assembly Summary for *S. rimosus* R7**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_3 | 9,355,310   | 227      | N     | N      | 1     |
| contig_1 |   292,402   | 377      | N     | N      | 2     |

**Figure 2: Bubble chart of assembly contigs**

The bubble chart shows contig size and coverage for HP126 and R7 and highlights that R7 has a larger main chromosome and plasmid, while HP126 has more contigs and a smaller total genome size.

<img src="https://github.com/user-attachments/assets/04c01921-6152-4c02-a710-4594d2fabd49" 
     alt="Bubble chart of HP126 and R7 contigs" 
     width="400">

## 3.2 Assembly Polishing (Pilon)

Assemblies were polished with Pilon (v1.24) using trimmed Illumina paired-end reads because short reads provide accurate base calls and can correct small errors in the long-read assemblies. For each strain, trimmed Illumina reads were mapped back to the Flye assembly with BWA (v0.7.18), alignments were processed with Samtools (v1.20), and the resulting BAM file was used as input to Pilon.

Pilon improved the base-level accuracy but did not change the number of contigs, so the genome structures stayed the same. For HP126, Pilon made 5,043 corrections, including 4,972 small insertions, 53 SNPs and 12 small deletions (Table 3.1). For R7, Pilon made 5,978 corrections, including 5,892 small insertions, 66 SNPs and 17 small deletions (Table 3.2). In both strains, small insertions were the most common correction type.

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

---

# 4. Genome Evaluation and Comparison

## 4.1 Assembly Quality Assessment (QUAST and BUSCO)

After polishing, the assemblies were evaluated with QUAST and BUSCO to check their quality and completeness.

### QUAST

QUAST (v5.x) was used to compare the HP126 and R7 assemblies against the same reference genome (Table 4.1). QUAST reports basic statistics such as genome size, number of contigs, N50, reference coverage, and error rates (mismatches and indels per 100 kb).

R7 had a genome size of 9.65 Mb in 2 contigs, while HP126 had 8.77 Mb in 4 contigs. R7 covered 99.99% of the reference genome, but HP126 covered only 90.93%. R7 also had lower mismatch and indel rates per 100 kb than HP126.

These results indicate that the R7 assembly is larger, more contiguous and more similar to the reference, while HP126 has lower reference coverage and slightly higher error rates, consistent with real deletions and structural changes in the mutant genome.

**Table 4.1. QUAST Metrics**

| Metric                 | HP126 | R7    |
|------------------------|-------|-------|
| Genome size (Mb)       | 8.77  | 9.65  |
| Contigs                | 4     | 2     |
| Largest contig (Mb)    | 6.99  | 9.36  |
| Reference coverage (%) | 90.93 | 99.99 |
| Mismatches / 100 kb    | 1.31  | 0.22  |
| Indels / 100 kb        | 2.07  | 0.64  |

### BUSCO

BUSCO (v5.x) was used to assess completeness based on single-copy orthologs from the bacteria lineage dataset. BUSCO counts complete, duplicated, fragmented and missing conserved genes.

HP126 showed 98.7% complete BUSCOs, and R7 showed 99.6% complete BUSCOs, with most genes present as single copies in both genomes and very few fragmented or missing genes. This means that, despite its smaller size, the HP126 assembly still contains almost all expected essential genes.

Together, the QUAST and BUSCO results show that both assemblies are high quality, but HP126 is smaller and less similar to the reference genome than R7.

## 4.2 Whole-Genome Structural Comparison (MUMmer and ACT)

Whole-genome alignments against the reference were performed with MUMmer and visualised with ACT to investigate structural differences between the strains. BLASTN was also used to compare HP126 and R7 directly at the nucleotide level.

MUMmer (nucmer from the MUMmer package) was used to align the polished assemblies to the reference genome and generate dot plots. ACT (Artemis Comparison Tool) and BLASTN (NCBI BLAST, nucleotide mode) were used to visualise and confirm structural changes such as inversions, rearrangements and deletions between HP126 and R7.

### MUMmer

For R7, the MUMmer plot showed a single, continuous diagonal line, indicating that its genome structure is largely conserved relative to the reference (Figure 3, right panel). For HP126, the alignment was broken into several blocks with multiple inversions and rearrangements (Figure 3, left panel).

**Figure 3. MUMmer alignments of HP126 (left) and R7 (right) vs reference.**

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/6c6eaf55-e940-4425-bd13-51d7622599bd"
           alt="MUMmer HP126 vs reference"
           width="480">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/ed80b5b5-b679-41ed-ab5e-706529e320d0"
           alt="MUMmer R7 vs reference"
           width="480">
    </td>
  </tr>
</table>



### BLASTN and ACT

BLASTN was run with HP126 as query and the polished R7 genome as database to identify high-scoring matches between the two strains. The BLASTN output was then used in ACT to visualise synteny and structural differences along the chromosomes.

The ACT plot (Figure 4) shows that HP126 contains inverted regions (blue lines), crossing lines (rearrangements) and gaps (deletions) when compared to R7. R7 shows a more continuous pattern of forward matches.

These observations confirm that HP126 has lost some DNA and has undergone several large-scale structural changes, while R7 retains a more complete and conserved genome structure.

**Figure 4. ACT comparison of R7 (top) and HP126 (bottom).**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
     alt="ACT comparison R7 vs HP126"
     width="480">

## 4.3 Genome Annotation: Identifying the Genetic Parts

Genome annotation was used to identify genes and predict their functions in HP126 and R7. Prokka was used for structural annotation, eggNOG-mapper for functional annotation, and BWA was later used to match gene IDs between annotation and RNA-Seq mapping.

### Structural and Functional Annotation (Prokka)

Prokka (v1.45) was used to annotate the polished assemblies with gene coordinates and basic functional information, using reference protein sets and *Streptomyces rimosus* as genus/species. Prokka is well suited for bacterial genomes and provides consistent gene naming and GFF output for downstream analysis.

Prokka showed that R7 has a larger genome and more genes than HP126 (Table 5.1). HP126 has 8.77 Mb and 7,753 genes, while R7 has 9.65 Mb and 8,524 genes. This difference suggests that HP126 has lost around 800 genes and about 880 kb of DNA compared with R7. Despite this reduction, both genomes contain similar numbers of rRNA and tRNA genes, indicating that essential basic functions are preserved in HP126.

**Table 5.1: Prokka Structural Annotation**

| Feature              | HP126     | R7        |
|----------------------|-----------|-----------|
| Genome Size (bp)     | 8,771,882 | 9,653,795 |
| Contigs              | 4         | 2         |
| Total Genes          | 7,753     | 8,524     |
| Protein-Coding (CDS) | 7,641     | 8,408     |
| rRNA                 | 21        | 21        |
| tRNA                 | 90        | 94        |
| tmRNA                | 1         | 1         |

### Functional Annotation and COG Categories (eggNOG-mapper)

eggNOG-mapper (v2.1.9) was used to assign functional annotations, GO terms and COG categories to the proteins predicted by Prokka. eggNOG-mapper was run in DIAMOND mode against the eggNOG database with a bacterial taxonomic scope to obtain orthology-based functional predictions and map COG categories.

R7 has more annotated genes, more seed orthologs and slightly more unique GO terms than HP126 (Table 5.2), which fits with its larger genome size. However, both strains show similar distributions across the main functional categories, suggesting that core biological functions are still present in HP126.

**Table 5.2: eggNOG-mapper Summary**

| Feature         | HP126  | R7     | What it means                           |
|-----------------|--------|--------|-----------------------------------------|
| Annotated Genes | 6,418  | 7,007  | Genes with known functions              |
| Seed Orthologs  | 7,362  | 8,073  | Genes similar to those in other species |
| DB Matches      | 44,258 | 46,953 | Total matches in databases              |
| Unique GO Terms | 2,433  | 2,481  | Different types of biological functions |

When looking at COG functional categories, R7 has more genes in most categories (Table: Selected COG Categories). For secondary-metabolite biosynthesis (COG category Q), R7 has 455 genes and HP126 has 391. The number of genes whose annotation text contains the word “antibiotic” is also higher in R7 (27 vs 22) (Table: “Antibiotic”-keyword hits).

These results indicate that HP126 does not produce more oxytetracycline because it has more biosynthetic or antibiotic-related genes. Instead, the higher OTC production is more likely related to how existing genes are regulated and expressed.

**Table: Selected COG Categories**

| COG | Description                          | R7   | HP126 |
|-----|--------------------------------------|------|-------|
| S   | Function unknown                     | 1,225| 1,129 |
| K   | Replication / recombination / repair | 1,008|   914 |
| E   | Amino-acid transport & metabolism    |   740|   686 |
| G   | Carbohydrate transport & metabolism  |   550|   510 |
| T   | Transcription                        |   500|   458 |
| Q   | Secondary-metabolite biosynthesis    |   455|   391 |
| C   | Energy production & conversion       |   439|   405 |
| I   | Lipid transport & metabolism         |   394|   359 |
| L   | General functional prediction only   |   384|   319 |
| P   | Inorganic ion transport & metabolism |   382|   370 |

**Table: “Antibiotic”-keyword hits (eggNOG Description)**

| COG | R7 | HP126 |
|-----|----|-------|
| S   | 14 | 14    |
| K   |  8 |  6    |
| V   |  4 |  2    |
| T   |  1 |  1    |
| P   |  1 |  -    |
| **Total** | 27 | 22 |


---

# 5. Transcriptome Analysis: Changes in Gene Activity

## 5.1 RNA-Seq Data Processing and Differential Expression Analysis

RNA-Seq was used to compare gene expression between HP126 and R7. Raw paired-end Illumina RNA-Seq reads from three HP126 samples and three R7 samples were first checked with FastQC. Adapters and low-quality bases were then removed with Trimmomatic (v0.39) in paired-end mode, using the TruSeq3-PE adapter file and settings `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:36`. These parameters were chosen to remove low-quality 3' ends while keeping reads long enough for accurate mapping.

Trimmed RNA-Seq reads were mapped to the polished R7 reference genome with BWA (v0.7.18), and the resulting BAM files were sorted and indexed with Samtools. Gene-level read counts were then obtained with HTSeq-count (v2.0.2), using the Prokka R7 GFF annotation and the gene ID (`ID`) attribute so that counts matched the annotated genes. The HTSeq count files for all six RNA-Seq samples were combined into a count matrix.

Differential expression analysis was performed in R (v4.3.1) using DESeq2. A sample table defined the three HP126 samples as one condition and the three R7 samples as the other condition. DESeq2 was run on the HTSeq count matrix to estimate size factors, dispersions and log2 fold changes, and to perform statistical testing. The full DESeq2 result table was saved, and the top 20 differentially expressed genes between HP126 and R7 are summarised in Table 6.1.

**Table 6.1: Top 20 Differentially Expressed Genes between HP126 and R7**

| Gene ID         | Gene Function (Abbreviated)                        | COG Cat. |
| :-------------- | :------------------------------------------------- | :------- |
| EBONDDJH_00547  | Serine/threonine protein kinase                    | KLT      |
| EBONDDJH_00667  | RNA polymerase sigma factor                        | K        |
| EBONDDJH_00725  | Tetratricopeptide repeat                           | S        |
| EBONDDJH_00046  | Transposase IS116/110/902 family                   | L        |
| EBONDDJH_00036  | Peptidase M1, membrane ala-aminopeptidase          | E        |
| EBONDDJH_01369  | N/A                                                | N/A      |
| EBONDDJH_00634  | Zn peptidase                                       | E        |
| EBONDDJH_04807  | PFAM monooxygenase FAD-binding                     | CH       |
| EBONDDJH_00432  | N/A                                                | N/A      |
| EBONDDJH_00497  | N/A                                                | N/A      |
| EBONDDJH_05225  | Domain of unknown function (DUF4287)               | S        |
| EBONDDJH_08329  | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH_05903  | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH_04538  | Phenylacetate-CoA oxygenase, PaaJ subunit          | L        |
| EBONDDJH_00905  | N/A                                                | N/A      |
| EBONDDJH_00184  | N/A                                                | N/A      |
| EBONDDJH_02750  | Belongs to UPF0246 family                          | S        |
| EBONDDJH_08385  | Transcriptional regulator (Amidase/AraC-HTH)       | K        |
| EBONDDJH_08395  | N/A                                                | N/A      |
| EBONDDJH_02620  | Periplasmic lipoprotein (Fe transport)             | P        |

## 5.2 Visualising Expression Differences

To explore the overall expression patterns, three plots were generated from the DESeq2 results:

- **PCA plot:** Principal component analysis (PCA) on the normalized counts showed that all HP126 samples cluster together and all R7 samples cluster together. PC1 explained about 95% of the variance, indicating clear global expression differences between the two strains.
- **Heatmap:** A heatmap of the 50 most variable genes showed two distinct clusters: one containing all HP126 samples and one containing all R7 samples. Some genes were highly expressed in R7 and low in HP126, while others showed the opposite pattern.
- **MA plot:** The MA plot displayed many genes with large positive or negative log2 fold changes, indicating that numerous genes are upregulated or downregulated in HP126 compared with R7.

**Figure 5: PCA plot of RNA-Seq samples**

<img src="https://github.com/user-attachments/assets/57385802-83ff-461d-841d-616898190b07"
     alt="PCA of HP126 and R7 RNA-Seq samples"
     width="480">

**Figure 6: Heatmap of the 50 most variable genes**

<img src="https://github.com/user-attachments/assets/d3a4b8c7-307a-4598-8ba1-e2f9e5ee8a61"
     alt="Heatmap of top 50 differentially expressed genes"
     width="480">

**Figure 7: MA plot of differential expression (HP126 vs R7)**

<img src="https://github.com/user-attachments/assets/f42da8e4-3266-4358-9e9a-be9349353399"
     alt="MA plot HP126 vs R7"
     width="480">

## 5.3 Interpretation of Gene Expression Changes in HP126

The DESeq2 results show that HP126 and R7 use their genes in different ways.

- **Regulator genes up:** Regulatory genes, such as the serine/threonine protein kinase (EBONDDJH_00547) and the sigma factor (EBONDDJH_00667), are strongly upregulated in HP126 (more than 12-fold). These regulators may alter transcription of many downstream genes, including those involved in OTC production.
- **Metabolic genes up:** Several metabolic genes, including peptidases and monooxygenases, are more highly expressed in HP126. These genes may increase the availability of precursors and cofactors needed for OTC biosynthesis.
- **Other genes down:** Some genes that are not directly related to OTC production show lower expression in HP126. This may help the strain reduce unnecessary energy use and focus resources on antibiotic production.

Overall, the transcriptome data suggest that HP126 has reprogrammed its gene expression: it increases expression of regulatory and metabolic genes that can support high OTC production and decreases expression of genes that are less important under the tested conditions.

---

# 6. Overall Conclusions and Discussion

This project asked why the mutant strain HP126 produces more oxytetracycline (OTC) than the wild-type strain R7, using both genome and RNA-Seq data.

Genomically, HP126 has a smaller and more rearranged genome than R7 (about 8.77 Mb and 7,753 genes versus 9.65 Mb and 8,524 genes). This means HP126 has lost roughly 800 genes and around 880 kb of DNA, with clear inversions, deletions and plasmid changes, but it still keeps almost all essential genes.

Transcriptomically, HP126 shows a very different expression pattern from R7. PCA, heatmap and MA plots all separate the two strains, and many genes change expression. Regulatory and metabolic genes that can support OTC biosynthesis are upregulated in HP126, while some genes not needed for OTC production are downregulated.

Overall, HP126 does not produce more OTC because it has more biosynthetic genes. Instead, it has a smaller, reorganised genome and a shifted gene expression programme that channels more resources into OTC production and less into other functions.
