# 1.Introduction
In this project, I analyse genomic and transcriptomic data from two _Streptomyces rimosus _strains: the wild-type R7 and the mutant HP126 produces more of the antibiotic oxytetracycline (OTC) than R7.

My main question is: which DNA changes and which gene expression changes explain why HP126  produces more OTC than R7?

---
# 2. Sequencing Data and Quality Control

## 2.1 Quality Control of Raw Sequencing Reads
### Short Reads (Illumina)
I used FastQC to check the Illumina reads. The forward reads had good quality, but the reverse reads had low quality at the 3'ends and failed the "Per base sequence quality" test. 
All files had a GCcontent of about 71-72%, which fits the high-GC _Streptomyces_ genome(Table 1)

Because the reverse reads were poor at the ends, I trimmed them. This removed low-quality bases at the tails and improved the quality of the data used in later steps.



**Table 1. FastQC summary for raw Illumina reads**
| Strain | Filename                | Read Type | Total Sequences | %GC | Per base seq. quality |
| ------ | ----------------------- | --------- | --------------- | --- | --------------------- |
| HP126  | SRR24413065\_1.fastq.gz | Forward   | 1,183,170       | 71% | Pass                  |
| HP126  | SRR24413065\_2.fastq.gz | Reverse   | 1,183,170       | 72% | **Fail**              |
| R7     | SRR24413071\_1.fastq.gz | Forward   | 1,433,028       | 71% | Pass                  |
| R7     | SRR24413071\_2.fastq.gz | Reverse   | 1,433,028       | 72% | **Fail**              |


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



### Long Reads (Nanopore)
I also checked the Nanopore reads. As usual for Nanopore, the read quality was lower at the ends. I did not trim these reads. Instead, I followed the strategy used in Beganovic et al. (2023): I used the long reads for assembly and uses Illumina reads later for polishing and error correction.

---

# 3. Genome Assembly and Polishing
## 3.1 De Novo Genome Assembly

I used the Nanopore long reads to assemble the genomes of HP126 and R7 without using a reference genome, using the Flye assembler.

### Assembly of S. rimosus HP126
I assembled the HP126 genome from Nanopore reads with Flye. The assembly contained 4 contigs with a total length of about 8.77 Mb (Table 2.1). The largest contig (contig_1) was about 6.99 Mb and was the N50. A smaller contig of 550,785 bp with very high coverage (340×) matched the plasmid description in Beganovic et al., so I interpreted contig_3 as the plasmid.

**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_1 | 6991808     | 168      | N     | N      | 1     |
| contig_4 | 1053786     | 167      | N     | N      | 1     |
| contig_3 | 550785      | 340      | N     | Y      | 2     |
| contig_2 | 170366      | 244      | N     | N      | 1     |

### Assembly of S. rimosus R7

For R7, Flye produced 2 contigs with a total length of about 9.65 Mb (Table 2.2). The largest contig (contig_3) was 9.36 Mb and was the N50. A contig of 292,402 bp with coverage 377× matched the reported plasmid size, so I considered contig_1 to be the plasmid.
The bubble chart (Figure 2) helps to visualize the differences between the assemblies. It shows that R7 has a larger main chromosome and plasmid, while HP126 has more contigs and a smaller total genome size.

**Table 2.2: Flye Assembly Summary for *S. rimosus* R7**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_3 | 9355310     | 227      | N     | N      | 1     |
| contig_1 | 292402      | 377      | N     | N      | 2     |

**Figure 2: Bubble Chart of Assembly Contigs**

The bubble chart helps show these differences clearly, especially the contig sizes and coverage levels between the wild-type and the hyper-producer.

<img src="https://github.com/user-attachments/assets/04c01921-6152-4c02-a710-4594d2fabd49"
     width="480"
     style="border:1px solid #ccc;"/>

## 3.2 Assembly Polishing (Pilon)

I used Pilon with Illumina reads to correct base‑level errors in both assemblies. Pilon corrected thousands of small errors, but it did not change the number of contigs, so the main structures of the assemblies stayed the same.
For HP126, Pilon made 5,043 corrections, including 4,972 small insertions, 53 SNPs, and 12 small deletions (Table 3.1). For R7, Pilon made 5,978 corrections, including 5,892 small insertions, 66 SNPs, and 17 small deletions (Table 3.2). In both strains, small insertions were the most common error type.
R7 needed slightly more corrections than HP126 (5,978 vs 5,043), which suggests more base‑level differences from the reference, but both assemblies became more accurate after polishing. 

**Table 3.1. Pilon Polishing– HP126**
| Correction Type  | Count |
|------------------|-------|
| SNPs             | 53    |
| Small Insertions | 4,972 |
| Small Deletions  | 12    |
| **Total**        | **5,043** |
| Contigs Post-Pilon | 4     |


**Table 3.2. Pilon Polishing– R7**
| Correction Type  | Count |
|------------------|-------|
| SNPs             | 66    |
| Small Insertions | 5,892 |
| Small Deletions  | 17    |
| **Total**        | **5,978** |
| Contigs Post-Pilon | 2     |


---
# 4. Genome Evaluation and Comparison

## 4.1 Assembly Quality Assessment (QUAST and BUSCO)

I evaluated the polished assemblies using QUAST and BUSCO.

### QUAST
R7 had a genome size of 9.65 Mb in 2 contigs, while HP126 had 8.77 Mb in 4 contigs (Table 4.1). R7 covered 99.99% of the reference genome, but HP126 covered only 90.93%. Error rates (mismatches and indels per 100 kb) were lower in R7 than in HP126. This suggests that R7 is closer to the reference and that HP126 has real deletions and structural changes.

**Table 4.1. QUAST Metrics**

| Metric                   | HP126         | R7           |
|--------------------------|--------------|--------------|
| Genome size (Mb)         | 8.77         | 9.65         |
| Contigs                  | 4            | 2            |
| Largest contig (Mb)      | 6.99         | 9.36         |
| Reference coverage (%)   | 90.93        | 99.99        |
| Mismatches / 100 kb      | 1.31         | 0.22         |
| Indels / 100 kb          | 2.07        | 0.64         |



### BUSCO 

BUSCO completeness was high for both strains. HP126 was 98.7% complete, and R7 was 99.6% complete, with most genes present as single copies and very few missing. This means that even though HP126 has a smaller genome, it still contains almost all expected essential genes.

Together, these results show that both assemblies are high quality, but HP126 is smaller and less similar to the reference genome than R7, consistent with a genome that has lost and rearranged some regions.

## 4.2 Whole-Genome Structural Comparison (MUMmer and ACT)

I used MUMmer to align the assemblies to the reference genome and ACT to visualize the alignments.

### MUMmer 

For R7, the MUMmer plot showed a single continuous diagonal, indicating a genome structure that is very close to the reference (Figure D.1A). For HP126, the plot was broken into several blocks with many inversions and rearrangements (Figure D.1B).

**Figure 3: MUMmer Alignments of HP126 (left) and R7 (right) vs. Reference**
<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/6c6eaf55-e940-4425-bd13-51d7622599bd" width="480" alt="Figure D.1A" style="border: 1px solid #ccc;" />
      <p><strong>Figure D.1B:</strong> <em>HP126 </em> vs. <em> Reference </em>. Red/Blue: forward/reverse alignments.</p>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/ed80b5b5-b679-41ed-ab5e-706529e320d0" width="480" alt="Figure D.1B" style="border: 1px solid #ccc;" />
      <p><strong>Figure D.1A:</strong> <em>R7 </em> vs. <em> Reference</em>. Red: forward alignments.</p>
    </td>
  </tr>
</table>

### BLASTN and ACT

The ACT comparison between R7 and HP126 (Figure 4) showed inverted regions (blue lines), crossing lines (rearrangements), and gaps (deletions) in HP126. These patterns confirm that HP126 has lost some DNA and has a more complex chromosome structure compared with R7.

 **Figure 4: ACT Comparison of R7 (top) and HP126 (bottom)**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
  alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
  width="480"
  style="border:1px solid #ccc;"/>



## 4.3 Genome Annotation: Identifying the Genetic Parts

Genome annotation finds genes and predicts their functions. I used Prokka for structural annotation and eggNOG-mapper for functional annotation.

### Structural and Functional Annotation

Prokka showed that R7 has a larger genome and more genes than HP126 (Table 5.1). HP126’s smaller genome and lower number of protein-coding genes suggest that it has lost some non-essential genes compared with R7. eggNOG-mapper confirmed that R7 has more annotated genes, but both strains still have similar main biological functions (Table 5.2).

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


**Table 5.2: eggNOG-mapper Summary**

| Feature         | HP126  | R7     | What it means                              |
|-----------------|--------|--------|--------------------------------------------|
| Annotated Genes | 6,418  | 7,007  | Genes with known functions                 |
| Seed Orthologs  | 7,362  | 8,073  | Genes similar to those in other species    |
| DB Matches      | 44,258 | 46,953 | Total matches in databases                 |
| Unique GO Terms | 2,433    | 2,481   | Different types of biological functions    |
Overall, R7 (9.65 Mb, 8,524 genes) has a larger genome than HP126 (8.77 Mb, 7,753 genes), meaning HP126 lost about 800 genes and ~880 kb of DNA. QUAST and BUSCO show that the remaining genome is still very complete, so most essential genes are kept. Together with the MUMmer and ACT results (inversions, deletions, and plasmid changes), this suggests that HP126 has a smaller, reorganized genome but retains important functional capacity, including secondary metabolism.

### COG Functional Categories

When comparing COG functional categories, R7 has more genes in most categories than HP126 (Table: Selected COG Categories). For secondary-metabolite biosynthesis (Q), R7 has 455 genes and HP126 has 391. The number of genes with “antibiotic” in their annotation is also higher in R7 (27 vs 22) (Table: “Antibiotic”-keyword hits).

This means HP126 does not produce more oxytetracycline because it has more biosynthetic genes. Instead, the difference is likely due to regulation and expression of these genes and related pathways.


**Table: Selected COG Categories**

|COG | Description                          | R7   | HP126 |
|----|--------------------------------------| -----| ------|
|S   | Function unknown                     | 1225 | 1129  |
|K   | Replication / recombination / repair | 1008 | 914   |
|E   | Amino-acid transport & metabolism    | 740  | 686   |
|G   | Carbohydrate transport & metabolism  | 550  | 510   |
|T   | Transcription                        | 500  | 458   |
|Q   | Secondary-metabolite biosynthesis    | 455  | 391   |
|C   | Energy production & conversion       | 439  | 405   |
|I   | Lipid transport & metabolism         | 394  | 359   |
|L   | General functional prediction only   | 384  | 319   |
|P   | Inorganic ion transport & metabolism | 382  | 370   |

**Table: “Antibiotic”-keyword hits (eggNOG Description)**
|COG      | R7 | HP126 |
|---------| ---| ------|
|S        | 14 | 14    |
|K        | 8  | 6     |
|V        | 4  | 2     |
|T        | 1  | 1     |
|P        | 1  | -     |
|**Total**| 27 | 22    |

---
# 5. Transcriptome Analysis: Changes in Gene Activity

## 5.1 RNA-Seq Data Processing and Differential Expression Analysis

I used RNA-Seq to compare gene activity between HP126 and R7. Reads were checked, cleaned, mapped to the R7 genome, and gene counts were generated. Gene expression differences between HP126 and R7 were tested with DESeq2. The top 20 differentially expressed genes are shown in Table 6.1.


**Table 6.1: Top 20 Differentially Expressed Genes between HP126 and R7**

| Gene ID         | Gene Function (Abbreviated)                        | COG Cat. |
| :-------------- | :------------------------------------------------- | :------- |
| EBONDDJH\_00547 | Serine/threonine protein kinase                    | KLT      |
| EBONDDJH\_00667 | RNA polymerase sigma factor                        | K        |
| EBONDDJH\_00725 | Tetratricopeptide repeat                           | S        |
| EBONDDJH\_00046 | Transposase IS116/110/902 family                   | L        |
| EBONDDJH\_00036 | Peptidase M1, membrane ala-aminopeptidase          | E        |
| EBONDDJH\_01369 | *N/A*                                              | *N/A*    |
| EBONDDJH\_00634 | Zn peptidase                                       | E        |
| EBONDDJH\_04807 | PFAM monooxygenase FAD-binding                     | CH       |
| EBONDDJH\_00432 | *N/A*                                              | *N/A*    |
| EBONDDJH\_00497 | *N/A*                                              | *N/A*    |
| EBONDDJH\_05225 | Domain of unknown function (DUF4287)               | S        |
| EBONDDJH\_08329 | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH\_05903 | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH\_04538 | Phenylacetate-CoA oxygenase, PaaJ subunit          | L        |
| EBONDDJH\_00905 | *N/A*                                              | *N/A*    |
| EBONDDJH\_00184 | *N/A*                                              | *N/A*    |
| EBONDDJH\_02750 | Belongs to UPF0246 family                          | S        |
| EBONDDJH\_08385 | Transcriptional regulator (Amidase/AraC-HTH)       | K        |
| EBONDDJH\_08395 | *N/A*                                              | *N/A*    |
| EBONDDJH\_02620 | Periplasmic lipoprotein (Fe transport)             | P        |
 ## 5.2 Visualizing Expression Differences

To compare gene activity between HP126 and R7, I used three plots:

- **PCA plot:** All HP126 samples cluster together and all R7 samples cluster together. PC1 explains about 95% of the variation, showing that the overall expression patterns of the two strains are very different.  
- **Heatmap:** The heatmap of the 50 most changed genes shows clear separation between HP126 and R7 samples. Some genes are high in R7 and low in HP126, and others show the opposite pattern.  
- **MA plot:** The MA plot shows many genes with large positive or negative fold changes, indicating that many genes are either upregulated or downregulated in HP126 compared with R7. 

**Figure 5 – PCA Plot** 
<img src="https://github.com/user-attachments/assets/57385802-83ff-461d-841d-616898190b07" width="480"/>

**Figure 6 – Heatmap of Top 50 DEGs**
<img src="https://github.com/user-attachments/assets/d3a4b8c7-307a-4598-8ba1-e2f9e5ee8a61" width="480"/>

**Figure 7 – MA Plot** 
<img src="https://github.com/user-attachments/assets/f42da8e4-3266-4358-9e9a-be9349353399" width="480"/>

## 5.3 Interpretation of Gene Expression Changes in HP126

The DESeq2 results show that HP126 and R7 use their genes in different ways.

- **Regulator genes up:** Genes such as the serine/threonine protein kinase (EBONDDJH_00547) and the sigma factor (EBONDDJH_00667) are more than 12-fold higher in HP126. These regulators can change the expression of many downstream genes and may help activate the OTC pathway.  
- **Metabolic genes up:** Several metabolic genes, including peptidases and monooxygenases, are also more highly expressed in HP126. These genes may increase the supply of precursors and cofactors needed for OTC biosynthesis.  
- **Other genes down:** Some genes that are not directly related to OTC production are expressed at lower levels in HP126. This may help the cell save energy and focus its resources on antibiotic production.

In summary, HP126 differs from R7 not only in genome structure but also in gene expression. HP126 increases expression of regulatory and metabolic genes that can support OTC production and decreases expression of less important genes under these conditions.


---
# 6. Overall Conclusions and Discussion

In this project, I wanted to understand why HP126 produces much more oxytetracycline (OTC) than R7. My results are in good agreement with Beganovic et al. (2023).

1. **Genome changes in HP126**

   - HP126 has a smaller genome than R7 (8.77 Mb vs 9.65 Mb) and about 800 fewer genes.  
   - Structural analyses (MUMmer and ACT) show inversions, deletions, and plasmid changes in HP126.  
   - Despite this reduction, BUSCO results indicate that most essential genes are still present.  
   - These findings suggest that HP126 has lost non-essential DNA and has a more compact and reorganized genome.

2. **Gene expression changes in HP126**

   - RNA-Seq and DESeq2 showed clear differences in gene expression between HP126 and R7.  
   - Regulatory genes and metabolic genes that can support OTC production are upregulated in HP126.  
   - Some genes not directly involved in OTC production are downregulated, which may reduce unnecessary energy use.

Overall, HP126 does not produce more OTC because it has more biosynthetic genes. Instead, it has a smaller and structurally changed genome and a different gene expression program that together favor OTC production compared with the wild-type R7.
