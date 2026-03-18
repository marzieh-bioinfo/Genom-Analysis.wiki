# 1. Introduction

In this project, I analyse genomic and transcriptomic data from two *Streptomyces rimosus* strains: the wild-type R7 and the mutant HP126. HP126 produces higher levels of the antibiotic oxytetracycline (OTC) than R7.

My main question is which DNA and gene expression changes can explain why HP126 makes more OTC than R7. To answer this, I analyse the genomes and RNA‑Seq data of both strains to evaluate their DNA differences and see how gene activity differs between HP126 and R7.

----

## 2. Sequencing Data and Quality Control

### 2.1 Illumina short reads

I used FastQC to check the quality of the Illumina DNA reads for HP126 and R7. The forward reads had good quality, but the reverse reads were low quality at the 3′ ends and failed the per‑base sequence quality test. All samples had a GC content of about 71–72% (Table 1).

To improve the data, I trimmed adapters and low‑quality bases with Trimmomatic (v0.39) in paired‑end mode using the TruSeq3‑PE adapter file. I used the following main settings: `ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:150` for DNA and `MINLEN:36` for RNA. After trimming, the low‑quality bases at the read ends were reduced, and I used the trimmed reads in all downstream analyses.

**Table 1. FastQC summary for raw Illumina reads**

| Strain | Filename               | Read type | Total sequences | %GC | Per base seq. quality |
|--------|------------------------|-----------|-----------------|-----|------------------------|
| HP126  | SRR24413065_1.fastq.gz | Forward   | 1,183,170       | 71% | Pass                   |
| HP126  | SRR24413065_2.fastq.gz | Reverse   | 1,183,170       | 72% | **Fail**               |
| R7     | SRR24413071_1.fastq.gz | Forward   | 1,433,028       | 71% | Pass                   |
| R7     | SRR24413071_2.fastq.gz | Reverse   | 1,433,028       | 72% | **Fail**               |



Figure 1 shows the quality profiles of HP126 reverse reads before and after trimming and how the low‑quality tail was removed.

<figure>
  <table>
    <tr>
      <td>
        <img src="https://github.com/user-attachments/assets/9414aa22-75d5-48c2-a87d-2551487fd247"
             width="480" alt="FastQC before trimming"/>
      </td>
      <td></td>
      <td>
        <img src="https://github.com/user-attachments/assets/d11dca4f-0bc5-4e22-afba-716974a0c9b4"
             width="480" alt="FastQC after trimming"/>
      </td>
    </tr>
  </table>
  <figcaption><strong>Figure 1.</strong> FastQC quality plots for HP126 reverse reads before (left) and after trimming (right).</figcaption>
</figure>

## 2.2 Nanopore long reads

I also checked the Nanopore long reads for both strains with FastQC. The base quality was lower towards the ends of these long reads.

I did not trim the Nanopore reads. I used them directly for the genome assembly, and later used the Illumina reads to polish and correct the assemblies.

---

# 3. Genome Assembly and Polishing

## 3.1 De novo genome assembly

I used the Nanopore long reads to assemble the genomes of HP126 and R7 without a reference, using the Flye assembler (v2.9). The two strains were assembled separately.

### Assembly of *S. rimosus* HP126

For HP126, Flye produced 4 contigs with a total genome length of about 8.77 Mb (Table 2.1). The largest contig (contig_1, 6.99 Mb) is shorter than the 9.11 Mb chromosome reported for HP126 in Beganovic et al. (Figure 2A), which is expected because my assembly still has several contigs and some regions are missing or rearranged. A smaller contig of 550,785 bp has very high coverage (340×) and a size close to the enlarged HP plasmid shown in Beganovic et al. (Figure 2A, 511,447 bp), so contig_3 was interpreted as the plasmid. In the bubble plot (Figure 2B), this plasmid contig appears as a small bubble with very high coverage, separate from the main chromosome bubble.

**Table 2.1. Flye assembly summary for *S. rimosus* HP126**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_1 | 6,991,808   | 168      | N     | N      | 1     |
| contig_4 | 1,053,786   | 167      | N     | N      | 1     |
| contig_3 |   550,785   | 340      | N     | Y      | 2     |
| contig_2 |   170,366   | 244      | N     | N      | 1     |
| **Total** | **8,766,745** |         |       |         |        |

### Assembly of *S. rimosus* R7

For R7, Flye produced 2 contigs with a total genome length of about 9.65 Mb (Table 2.2). The large contig (contig_3, 9.36 Mb) is very close to the 9.37 Mb chromosome size reported for the R7 ancestor in Beganovic et al. (Figure 2A), so it was taken as the chromosome. The smaller contig of 292,402 bp has very high coverage (377×) and matches well with the R7 plasmid size in the same figure (Figure 2A, 292,578 bp), so contig_1 was considered the plasmid. In the bubble plot (Figure 2B), this plasmid contig is visible as a small bubble with very high coverage next to the large chromosome bubble.

**Table 2.2. Flye assembly summary for *S. rimosus* R7**

| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
|:---------|:------------|:---------|:------|:-------|:------|
| contig_3 | 9,355,310   | 227      | N     | N      | 1     |
| contig_1 |   292,402   | 377      | N     | N      | 2     |
| **Total** | **9,647,712** |         |       |         |        |



**Figure 2. Chromosome/plasmid structure and contig coverage for R7 and HP126**

<table>
  <tr>
    <td style="text-align:center;">
      <!-- Left: Beganovic figure -->
      <img width="632" height="230"
           alt="Chromosome and plasmid organisation in R7 and HP (Beganovic et al.)"
           src="https://github.com/user-attachments/assets/8b26d089-c939-4ebf-9145-9e327dd1aaa6" />
      <br><em>(A) Chromosome and plasmid organisation in R7 and HP (Beganovic et al.).</em>
    </td>
    <td style="width:20px;"></td>
    <td style="text-align:center;">
      <!-- Right: your bubble chart -->
      <img src="https://github.com/user-attachments/assets/04c01921-6152-4c02-a710-4594d2fabd49"
           alt="Bubble chart of HP126 and R7 contigs"
           width="400" />
      <br><em>(B) Bubble chart of contig length and coverage for HP126 and R7 .</em>
    </td>
  </tr>
</table>



## 3.2 Assembly Polishing (Pilon)

After assembling the genomes of the HP126 and R7 strains with Illumina short-read data, I used the Pilon tool (v1.24) to fix sequencing errors and make the assemblies more accurate. I mapped the trimmed Illumina reads to the assemblies with BWA and then used Samtools to create BAM files for Pilon.

**HP126 strain**

- Polishing: 5,079 total corrections (4,884 SNPs and 195 complex variants).
- Assembly: The number of contigs did not change, so Pilon mainly fixed base-level errors.
- VCF: 8,766,745 SNPs and 5,058 complex variants were reported.

**R7 strain**

- Polishing: 6,013 total corrections (5,763 SNPs and 250 complex variants).
- Assembly: The number of contigs stayed the same, so the genome structure was stable.
- VCF: 9,647,673 SNPs and 5,976 complex changes were reported.

Pilon polishing improved the base-level accuracy in both genomes. The VCF files showed many more variants than the number of real corrections, so only some of the called variants were actually used to change the assemblies.


---

# 4. Genome Evaluation and Comparison

## 4.1 Assembly Quality Assessment (QUAST and BUSCO)

After polishing, the assemblies were evaluated with QUAST and BUSCO to check their quality and completeness.

### QUAST

QUAST was used to compare the HP126 and R7 assemblies against the same reference genome (Table 4.1). QUAST reports basic statistics such as genome size, number of contigs, N50, reference coverage, and error rates (mismatches and indels per 100 kb).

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

### BUSCO

To check the quality and completeness of the HP126 and R7 assemblies, I ran BUSCO (Benchmarking Universal Single-Copy Orthologs) on both genomes using the bacteria dataset.


| Metric              | HP126                  | R7                     |
|---------------------|------------------------|------------------------|
| Genome size (Mb)    | 8.77                   | 9.65                   |
| Contigs             | 4                      | 2                      |
| N50 (Mb)            | 6                      | 9                      |
| Gaps (%)            | 0.000                  | 0.000                  |
| BUSCO complete (%)  | 99.2 (124 groups)      | 99.2 (124 groups)      |
| Single‑copy (%)     | 96.0                   | 95.2                   |
| Duplicated (%)      | 3.2                    | 4.0                    |
| Fragmented (%)      | 0.8                    | 0.8                    |
| Missing (%)         | 0.0                    | 0.0                    |


Both assemblies show very high completeness and contiguity, with no assembly gaps and all BUSCO genes detected. Most BUSCO genes are single-copy, and only a few are duplicated, which supports the overall high quality of the HP126 and R7 genomes.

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
