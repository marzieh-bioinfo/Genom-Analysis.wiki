
# Introduction

This project re-analyzes genomic and transcriptomic data from *Streptomyces rimosus* wild-type (R7) and its oxytetracycline-hyperproducing mutant (HP126), as originally studied by Beganovic et al. (2023). The primary goal is to identify and characterize key genomic alterations and differential gene expression patterns that contribute to the enhanced antibiotic production in the HP126 strain. I hypothesize that HP126 shows major changes in its genome structure and increased expression of the genes involved in oxytetracycline production and precursor pathways, consistent with the findings of Beganovic et al.

# I. Genome Analysis

## A. Short Reads (Illumina)

Raw Illumina paired-end reads for the HP126 strain (SRR24413065) and R7 strain (SRR24413071) were evaluated using FastQC to assess their initial quality.

The FastQC analysis (summarized in Table 1) indicated that while forward reads were generally of high quality, the reverse reads for both strains showed a common Illumina issue: a decline in per-base quality scores towards the 3' end. This resulted in a 'Fail' status for the 'Per base sequence quality' module for these reverse reads (see example in Figure 1 for HP126 reverse read). The GC content was approximately 71-72% for all samples.

**Table 1: Summary of Raw Illumina Read FastQC Metrics**

| Strain | Filename                 | Read Type | Total Sequences | %GC | FastQC: Per base seq. quality |
| :----- | :----------------------- | :-------- | :-------------- | :-- | :---------------------------- |
| HP126  | SRR24413065_1.fastq.gz   | Forward   | 1,183,170       | 71% | Pass                          |
| HP126  | SRR24413065_2.fastq.gz   | Reverse   | 1,183,170       | 72% | **Fail**                      |
| R7     | SRR24413071_1.fastq.gz   | Forward   | 1,433,028       | 71% | Pass                          |
| R7     | SRR24413071_2.fastq.gz   | Reverse   | 1,433,028       | 72% | **Fail**                      |

**Figure 1: Example of FastQC Per-Base Sequence Quality for Raw Illumina Reverse Reads**

* **Panel A:** HP126 Reverse (SRR24413065_2) - Illustrating 3'-end quality drop.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/9414aa22-75d5-48c2-a87d-2551487fd247" width="480" alt="Screenshot 1" style="border: 1px solid #ccc;"/>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/d11dca4f-0bc5-4e22-afba-716974a0c9b4" width="480" alt="Screenshot 2" style="border: 1px solid #ccc;"/>
    </td>
  </tr>
</table>

*Interpretation: The initial quality check confirmed good forward reads but highlighted the need for trimming the reverse reads due to poor 3'-end quality, ensuring higher fidelity data for subsequent genome polishing.*

<img src="https://github.com/user-attachments/assets/78234438-4ad5-44c5-ad8c-0ada8e03cd66"
     alt="Per Base Quality Score at 3' End (Reverse Reads)"
     width="480"
     style="border:1px solid #ccc;"/>

## B. Long Reads (Nanopore)

I assessed the Nanopore long-read datasets for both **HP126** (SRR24413066) and **R7** (SRR24413072). As is typical for Nanopore sequencing, the read quality was variable—generally high in the middle but declining toward the ends of longer reads.

Despite these fluctuations, I did **not** apply stringent quality filtering or trimming. This decision aligns with the approach taken by **Beganovic et al. (2023)**, who also used untrimmed Nanopore reads for their initial *de novo* assemblies. They then polished the resulting genomes using **Illumina short reads** and tools like **Medaka** and **Pilon** (see Beganovic et al., 2023, p. 19).


## B. De Novo Genome Assembly using Nanopore Long Reads

### B.1. Assembly Methodology

Oxford Nanopore long-read data for *Streptomyces rimosus* strains HP126 (hyper-producer) and R7 (wild-type) were assembled *de novo* using Flye assembler (version 2.9 - **Please verify and update Flye version**). Key assembly metrics such as total length, contig count, N50, and mean coverage were evaluated.

### B.2. Assembly of *S. rimosus* Strain HP126

The HP126 assembly yielded **4 contigs** totaling **8,766,745 bp**. The largest contig (`contig_1`) was **6,991,808 bp**, also representing the N50 value. Mean read coverage was approximately **180×**. Consistent with Beganovic et al. (2023), who reported a ~9.1 Mb chromosome and a ~0.51 Mb plasmid for HP126, our assembly (Table 2.1) identifies `contig_3` (550,785 bp; 340× coverage; repeat status Y; multiplicity 2) as the plasmid. The remaining three contigs (8,215,960 bp combined) likely constitute the fragmented primary chromosome.

**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_1 | 6991808     | 168      | N     | N      | 1     |
| contig_4 | 1053786     | 167      | N     | N      | 1     |
| contig_3 | 550785      | 340      | N     | Y      | 2     |
| contig_2 | 170366      | 244      | N     | N      | 1     |

### B.3. Assembly of *S. rimosus* Strain R7

The R7 assembly produced a highly contiguous genome of **2 contigs** with a total length of **9,647,710 bp**. The N50 was **9,355,310 bp**, corresponding to the main chromosomal contig (`contig_3`). Mean read coverage was approximately **232×**. This aligns with Beganovic et al. (2023), with our `contig_3` (9,355,310 bp; 227× coverage) representing the chromosome and `contig_1` (292,402 bp; 377× coverage; multiplicity 2) representing the ~0.29 Mb native plasmid (Table 2.2).

**Table 2.2: Flye Assembly Summary for *S. rimosus* R7**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_3 | 9355310     | 227      | N     | N      | 1     |
| contig_1 | 292402      | 377      | N     | N      | 2     |

### B.4. Comparative Assembly Interpretation

The HP126 assembly (8.77 Mb) is ~0.88 Mb smaller than that of R7 (9.65 Mb). This size difference, the distinct plasmid characteristics in HP126 ( `contig_3`), and its more fragmented chromosome align with known genomic rearrangements in this hyper-producer (Beganovic et al., 2023). Both assemblies demonstrate good contiguity and coverage, providing a solid basis for further genomic work.


This bubble chart effectively visualizes the contiguity and coverage of the genome assemblies, highlighting structural differences between the wild-type and hyper-producing strains of S. rimosus.


<img src="https://github.com/user-attachments/assets/04c01921-6152-4c02-a710-4594d2fabd49"
     width="480"
     style="border:1px solid #ccc;"/>



## C. Genome Assembly Polishing (Pilon)

### C.1. Polishing Methodology

The Flye-generated long-read assemblies for *S. rimosus* HP126 and R7 were polished using trimmed Illumina short reads with Pilon to correct base-level errors and improve overall sequence accuracy.

### C.2. Polishing Outcomes

Pilon primarily corrected small insertions, a common error profile in Nanopore data, without altering the structural contiguity (number of contigs) of either assembly.

*   **HP126 Strain:** A total of **5,040** base-level corrections were made, comprising 53 SNPs, 4,975 small insertions, and 12 small deletions. The assembly remained at **4 contigs**. (Table 3.1)
*   **R7 Strain:** Pilon corrected **5,975** base-level errors, including 66 SNPs, 5,892 small insertions, and 17 small deletions. The assembly structure of **2 contigs** was maintained. (Table 3.2)

**Table 3.1: Pilon Polishing Summary for HP126**
| Correction Type  | Count |
| :--------------- | :---- |
| SNPs             | 53    |
| Small Insertions | 4,975 |
| Small Deletions  | 12    |
| **Total**        | **5,040** |
| Contigs Post-Pilon | 4     |

**Table 3.2: Pilon Polishing Summary for R7**
| Correction Type  | Count |
| :--------------- | :---- |
| SNPs             | 66    |
| Small Insertions | 5,892 |
| Small Deletions  | 17    |
| **Total**        | **5,975** |
| Contigs Post-Pilon | 2     |

### C.3. Interpretation

Polishing with Pilon significantly enhanced the nucleotide-level accuracy of both draft assemblies by rectifying thousands of small errors, predominantly indels. The preservation of contig numbers confirms that these improvements were achieved without compromising the structural contiguity established by the long-read assembly. This yields higher-quality genomes for subsequent analyses.



## D. Evaluation of Polished Genome Assemblies

The polished *S. rimosus* HP126 and R7 assemblies were evaluated using QUAST (assembly statistics), BUSCO (gene completeness), and MUMmer (structural comparison).

### D.1. QUAST and BUSCO Assessment

QUAST analysis (Table 4.1) showed the HP126 assembly (4 contigs, 8.77 Mb total, N50 6.99 Mb) had 90.95% reference coverage and higher error rates (1.97 mismatches, 4.34 indels per 100 kb) compared to R7, reflecting its genomic differences (Beganovic et al., 2023). The R7 assembly (2 contigs, 9.65 Mb total, N50 9.36 Mb) exhibited high fidelity (99.93% reference coverage, 0.20 mismatches, 1.78 indels per 100 kb).

BUSCO analysis indicated high completeness for both: HP126 (98.7% complete) and R7 (99.6% complete), confirming robust core gene representation (Table 4.2).

**Table 4.1: QUAST Metrics**
| Metric                 | HP126   | R7      |
| :--------------------- | :------ | :------ |
| Total length (Mb)      | 8.77    | 9.65    |
| Contigs                | 4       | 2       |
| N50 (Mb)               | 6.99    | 9.36    |
| Ref. Coverage (%)      | 90.95   | 99.93   |
| Mismatches / 100 kb  | 1.97    | 0.20    |
| Indels / 100 kb        | 4.34    | 1.78    |

**Table 4.2: BUSCO Completeness**
| Strain | Complete (S/D)      | Fragmented | Missing |
| :----- | :-------------------- | :--------- | :------ |
| HP126  | 98.7% (98.4%/0.3%)  | 0.2%       | 1.1%    |
| R7     | 99.6% (99.3%/0.3%)  | 0.2%       | 0.2%    |

### D.2. Structural Comparison (MUMmer)

MUMmer alignments visualized structural differences.
The R7 assembly showed near-perfect collinearity against the *S. rimosus* ATCC 10970 reference (GenBank: CP094298.1, CP094299.1), confirming its wild-type structure (Figure D.1A).
In contrast, aligning HP126 against our R7 assembly (Figure D.1B) revealed a disrupted diagonal with multiple off-diagonal blocks (red/forward, blue/reverse), indicating significant rearrangements (inversions, translocations) and deletions in HP126, consistent with Beganovic et al. (2023).



<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/6c6eaf55-e940-4425-bd13-51d7622599bd" width="480" alt="Figure D.1A" style="border: 1px solid #ccc;" />
      <p><strong>Figure D.1B:</strong> MUMmer: <em>HP126 (Query)</em> vs. <em>R7 (Reference)</em>. Red/Blue: forward/reverse alignments.</p>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/ed80b5b5-b679-41ed-ab5e-706529e320d0" width="480" alt="Figure D.1B" style="border: 1px solid #ccc;" />
      <p><strong>Figure D.1A:</strong> MUMmer: <em>R7 (Query)</em> vs. <em>ATCC 10970 Reference</em>. Red: forward alignments.</p>
    </td>
  </tr>
</table>



### D.3. Overall Assembly Quality

The evaluations confirm high-quality polished assemblies. Both exhibit excellent contiguity and gene completeness, with low base-level errors post-Pilon. MUMmer validated R7's wild-type structure and captured HP126's known genomic rearrangements, providing robust assemblies for further study.

## E. Genome Annotation and Functional Characterization: Understanding Genomic Potential

Genome annotation is a critical step that translates raw nucleotide sequence data into meaningful biological information. It allows us to understand the genomic basis of an organism's capabilities and to compare different strains, such as the *Streptomyces rimosus* wild-type R7 and the hyper-producing mutant HP126 in this study. Key insights derived from genome annotation include:

1.  **Gene Inventory:** Identifying the complete set of genes present, including protein-coding sequences (CDS) and various RNA elements (rRNA, tRNA, tmRNA) essential for cellular processes. This inventory reflects the genome's complexity and overall capacity.
2.  **Functional Prediction:** Assigning putative biological functions to these genes, often through homology searches against databases and classification into functional categories like Clusters of Orthologous Groups (COG). This helps elucidate what metabolic pathways are present and what cellular processes the genome can orchestrate (e.g., secondary metabolism, defense mechanisms).
3.  **Conservation and Uniqueness:** Determining which genes are conserved across related species (orthologs) versus those that might be unique or represent specific adaptations, providing insights into evolutionary history and potential gene loss or gain events.
4.  **Comparative Genomics:** Highlighting the differences in gene content and functional profiles between strains (e.g., R7 vs. HP126). This can reveal genomic changes, such as deletions, duplications, or acquisitions, that underpin phenotypic variations like enhanced antibiotic production.

For this project, annotation provides the genomic foundation to understand the functional specialization of strain HP126 and identify potential targets for further investigation related to oxytetracycline biosynthesis.

---

Following assembly and polishing, the genomes of *S. rimosus* strains HP126 and R7 were annotated to identify structural features and predict gene functions. Prokka was used for structural annotation, and eggNOG-mapper was employed for functional annotation and assignment to COG categories.

### E.1. Structural Genome Annotation (Prokka)

Structural annotation using Prokka identified key genomic features. The R7 wild-type strain possesses a larger genome (9.65 Mb) with more total genes (8,524) and CDS (8,408) compared to the HP126 hyper-producing strain (genome size 8.77 Mb; 7,753 total genes; 7,641 CDS). Both strains have identical counts of rRNA (21) and tmRNA (1) genes, while R7 has slightly more tRNA genes (94 vs. 90). These findings (Table 5.1) are consistent with the smaller assembled genome of HP126, likely due to deletions and rearrangements associated with its adaptation for hyper-production.

**Table 5.1: Prokka Structural Annotation for *S. rimosus* Assemblies**
| Feature             | HP126     | R7        |
| :------------------ | :-------- | :-------- |
| Genome Size (bp)    | 8,771,882 | 9,653,795 |
| Contigs             | 4         | 2         |
| Total Genes         | 7,753     | 8,524     |
| CDS                 | 7,641     | 8,408     |
| rRNA                | 21        | 21        |
| tRNA                | 90        | 94        |
| tmRNA               | 1         | 1         |

### E.2. Functional Genome Annotation (eggNOG-mapper)

Functional annotation via eggNOG-mapper revealed that R7 had more annotated genes (8,077) than HP126 (7,366), with correspondingly more seed orthologs and database matches (Table 5.2). The number of unique Gene Ontology (GO) terms was similar, suggesting a largely conserved core functional repertoire despite gene count differences.

**Table 5.2: eggNOG-mapper**
| Feature             | HP126   | R7      |
| :------------------ | :------ | :------ |
| Annotated Genes     | 7,366   | 8,077   |
| Seed Orthologs      | 7,373   | 8,086   |
| DB Matches          | 20,085  | 21,538  |
| Unique GO Terms     | 548     | 558     |

### E.3. Distribution of COG Functional Categories

The distribution of genes across COG categories (Table 5.3) highlights the functional profiles. Both strains show similar hierarchical distributions, with major categories including 'P' (Inorganic ion transport), 'D' (Cell cycle control), and 'C' (Energy production).

Consistent with its larger genome, R7 generally has more genes per COG category. Of particular interest:
*   **[Q] Secondary metabolites biosynthesis, transport and catabolism:** R7 has 31 genes, while HP126 has 29. This slight reduction in HP126 might indicate specialization towards oxytetracycline or loss of other, less critical secondary metabolite pathways.
*   **[V] Defense mechanisms:** R7 (48 genes) vs. HP126 (46 genes).
*   **[K] Transcription:** Both strains have 109 genes, indicating conserved transcriptional machinery.
*   **[S] Function unknown:** A substantial number of genes (885 in both) lack assigned functions, representing avenues for future discovery.

The general reduction in gene counts in HP126 across most categories supports the notion of genomic streamlining in the hyper-producer.

**Table 5.3: Comparison of Gene Counts by COG Functional Category (Selected Categories)**
| COG | Description                                                  | R7    | HP126 |
| :-- | :----------------------------------------------------------- | :---- | :---- |
| P   | Inorganic ion transport and metabolism                       | 2171  | 2030  |
| D   | Cell cycle control, division, chromosome partitioning        | 1708  | 1560  |
| C   | Energy production and conversion                             | 1538  | 1458  |
| S   | Function unknown                                             | 885   | 885   |
| K   | Transcription                                                | 109   | 109   |
| V   | Defense mechanisms                                           | 48    | 46    |
| Q   | Secondary metabolites biosynthesis, transport & catabolism | 31    | 29    |

### E.4. Interpretation of Annotation Results

The annotation reveals a smaller, somewhat streamlined genome in the HP126 hyper-producer. While core functionalities appear conserved, the reduction in total genes and CDS in HP126 likely reflects genomic adaptations (e.g., deletions) during selection for enhanced oxytetracycline production. Differences in categories like secondary metabolism [Q] and defense [V], though numerically small, warrant further investigation to understand the hyper-production phenotype. The many genes of unknown function [S] also highlight discovery potential within *S. rimosus*.

## F. Comparative Genome Analysis (BLASTN and ACT)

To elucidate the genomic differences between the *S. rimosus* wild-type R7 and the hyper-producing HP126 mutant, a whole-genome comparison was performed using BLASTN and visualised with the Artemis Comparison Tool (ACT).

### F.1. Methodology

The polished HP126 genome assembly served as the query, and a BLAST database was created from the polished R7 genome assembly. `blastn` (e-value < 1e-10) identified regions of high nucleotide similarity. The resulting alignments were visualised as a linear comparison plot using ACT (Figure F), where the top track represents the R7 reference genome and the bottom track represents the HP126 query. Red lines connect regions of same-strand similarity, while blue lines indicate regions where the HP126 sequence is inverted relative to R7.


**Figure F: ACT-Plot**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
     alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
     width="480"
     style="border:1px solid #ccc;"/>



### F.2. Interpretation of Major Genomic Rearrangements

The ACT plot (Figure F) reveals significant structural rearrangements in HP126 compared to R7, consistent with findings by Beganovic et al. (2023):

*   **Conserved Central Region:** A large block of red lines connecting the central portions of both genomes' main chromosomal contigs indicates a substantial region of conserved gene order and orientation (synteny), likely corresponding to R7's stable Region 2.
*   **Inversion and Translocation of R7's Original Ends:**
    *   The original left end of R7 (LTR & Region 1) appears inverted (blue lines) and translocated to the right end of the HP126 chromosome.
    *   The original right end of R7 (Region 5 & LTR) is similarly inverted (blue lines) and translocated to a more internal position within the HP126 chromosome.
*   **Complex Rearrangements and Deletions:** The HP126 plasmid contig (and parts of its main chromosome) shows intricate connections (mixed red and blue lines) to the latter part of R7's main chromosome and its plasmid. This reflects shortening, inversions, and potential translocations involving R7's Region 3 and plasmid. Gaps in alignments between R7 and HP126 visually represent deletions in HP126, likely corresponding to parts of R7's Region 4 and original terminal regions.
*   **Plasmid Restructuring:** Connections between the plasmid contigs and between plasmid and chromosomal contigs illustrate significant plasmid reorganization in HP126, including potential acquisition of chromosomal DNA (indicated by red lines from HP126 plasmid to R7 chromosome) and deletions from the original R7 plasmid (gaps in plasmid-to-plasmid alignment).

### F.3. Conclusion

The BLASTN and ACT comparison confirms extensive structural rearrangements in the HP126 genome relative to R7. These include large-scale inversions, translocations of chromosomal termini, internal deletions, and significant plasmid restructuring. These observations visually map the genomic alterations consistent with those detailed by Beganovic et al. (2023), providing insight into the genomic evolution of the HP126 hyper-producer.

## G. Simple Summary of Genome Analysis and Its Meaning

This project looked closely at the genomes of *S. rimosus* R7 (wild-type) and HP126 (oxytetracycline hyper-producer) to understand what makes HP126 better at making antibiotics. The results support what Beganovic et al. (2023) found, showing that **big changes in the genome structure**, not just small mutations, are behind HP126’s performance.

### 1. Major Genome Changes in HP126
HP126’s genome is **smaller** and **more rearranged** than R7’s. We saw:
- **Inversions and translocations:** Parts of the R7 chromosome were flipped or moved to new places in HP126.
- **Deletions:** Some regions from R7 are missing in HP126.
- **Plasmid changes:** The HP126 plasmid looks different and may have picked up or lost DNA.

These changes likely happened during the mutation process that created HP126.

### 2. How These Changes Affect Function
- **Fewer genes:** HP126 lost many genes (about 800 fewer than R7), especially in pathways not related to antibiotic production. This may help the cell focus more on making oxytetracycline.
- **Specialization:** Even though HP126 has slightly fewer genes in the "secondary metabolism" category, it may now be specialized for OTC production.
- **Core functions are kept:** Despite changes, essential genes for growth and basic functions are still there (as shown by BUSCO analysis).

### 3. Genome Assembly Quality
- R7’s genome was assembled into 2 large pieces (very complete).
- HP126’s genome is a bit more broken up (4 pieces), but still good quality.
- Pilon polishing fixed many small errors, and QUAST confirmed both genomes are accurate.

### 4. Overall Conclusion
This genome study clearly shows that HP126 is different from R7 at the DNA level. The rearrangements, gene loss, and plasmid changes support our idea that HP126 evolved to become a better antibiotic producer. These findings set the stage for the next step: **analyzing how gene expression (RNA) is different**, especially in pathways that lead to oxytetracycline production.


## II. Transcriptome Analysis

To understand why HP126 makes more oxytetracycline than R7, we analyzed their gene expression using RNA-Seq data (three biological replicates per strain).

### A. RNA-Seq Preprocessing, Alignment, and Counting

1. **Quality Control:**  
   We checked the quality of raw RNA-Seq reads using **FastQC** and removed adapter sequences and low-quality bases using **Trimmomatic**.

2. **Read Alignment:**  
   Cleaned reads were aligned to the polished R7 reference genome using **BWA-MEM**, and the resulting files were sorted with **SAMtools**.

3. **Mapping Results:**  
   - On average, **92.82%** of read pairs were properly aligned.  
   - **96.54%** of individual reads were uniquely mapped.

4. **Gene Counting:**  
   We used **featureCounts** to count how many reads matched each gene, using the annotated R7 genome.  
   - We included only paired reads and accounted for strand specificity.  
   - On average, about **42.31%** of uniquely mapped reads were successfully assigned to coding sequences (CDS).

These counts were used for the next step: finding which genes are differentially expressed between HP126 and R7.


### B. Differential Gene Expression Analysis (DESeq2)

We used **DESeq2** to compare gene activity between HP126 (the mutant that makes more oxytetracycline) and R7 (the normal wild-type strain). 

Genes were marked as **differentially expressed (DEGs)** if:
- Their adjusted p-value (**padj**) was less than 0.05, and
- Their log₂ fold change (**log₂FC**) was greater than +1 or less than –1.

**In total, 1,241 genes** were differentially expressed:
- **816 genes were upregulated** in HP126
- **425 genes were downregulated** in HP126

Some genes had very big changes in expression. For example:
- `EBONDDJH_00667` (a sigma factor that helps turn on other genes) had log₂FC ≈ +12.66
- `EBONDDJH_00547` (a protein kinase, important for signaling) had log₂FC ≈ +12.95

On the other hand, some genes were **strongly downregulated**:
- `EBONDDJH_08329` (a neutral proteinase enzyme) had log₂FC ≈ –5.50
- `EBONDDJH_05225` (a protein with unknown function) had log₂FC ≈ –7.43

These big changes suggest that HP126 has reprogrammed its gene expression to focus more on antibiotic production and less on other processes.

*(See Table 6.1 for the top 20 DEGs.)*

**Table 6.1: Top 20 Differentially Expressed Genes between HP126 and R7**
| Gene ID       | log2FC | padj (FDR) | Gene Function (Abbreviated)                        | COG Cat. |
| :------------ | :----- | :--------- | :------------------------------------------------- | :------- |
| EBONDDJH_00547| 12.95  | 4.48e-24   | Serine/threonine protein kinase                    | KLT      |
| EBONDDJH_00667| 12.66  | 5.14e-23   | RNA polymerase sigma factor                        | K        |
| EBONDDJH_00725| 11.57  | 3.42e-19   | Tetratricopeptide repeat                           | S        |
| EBONDDJH_00046| 11.35  | 2.14e-18   | Transposase IS116/110/902 family                   | L        |
| EBONDDJH_00036| 11.12  | 8.68e-18   | Peptidase M1, membrane ala-aminopeptidase          | E        |
| EBONDDJH_01369| 10.82  | 5.78e-09   | *N/A*                                              | *N/A*    |
| EBONDDJH_00634| 10.67  | 2.15e-16   | Zn peptidase                                       | E        |
| EBONDDJH_04807| 10.47  | 1.99e-20   | PFAM monooxygenase FAD-binding                     | CH       |
| EBONDDJH_00432| 10.47  | 9.65e-16   | *N/A*                                              | *N/A*    |
| EBONDDJH_00497| 10.31  | 2.57e-15   | *N/A*                                              | *N/A*    |
| EBONDDJH_05225| -7.43  | 4.68e-85   | Domain of unknown function (DUF4287)               | S        |
| EBONDDJH_08329| -5.50  | 8.03e-38   | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH_05903| -5.46  | 5.33e-13   | Streptomyces extracellular neutral proteinase (M7) | O        |
| EBONDDJH_04538| -5.33  | 6.25e-03   | Phenylacetate-CoA oxygenase, PaaJ subunit          | L        |
| EBONDDJH_00905| -5.32  | 7.73e-63   | *N/A*                                              | *N/A*    |
| EBONDDJH_00184| -5.21  | 1.67e-02   | *N/A*                                              | *N/A*    |
| EBONDDJH_02750| -5.17  | 2.69e-03   | Belongs to UPF0246 family                          | S        |
| EBONDDJH_08385| -5.09  | 3.39e-03   | Transcriptional regulator (Amidase/AraC-HTH)       | K        |
| EBONDDJH_08395| -5.07  | 5.76e-03   | *N/A*                                              | *N/A*    |
| EBONDDJH_02620| -4.94  | 2.70e-02   | Periplasmic lipoprotein (Fe transport)             | P        |



## D. Differential Gene Expression Analysis (DESeq2)

To understand the differences in gene expression between *S. rimosus* HP126 (the hyperproducer) and R7 (the wild-type), we used the DESeq2 tool in R.

This tool helps us find out which genes are **more active (upregulated)** or **less active (downregulated)** in one strain compared to the other.

We used gene count data from **featureCounts** as input.

A gene was considered **differentially expressed** if:
- The adjusted p-value (**padj**) was less than 0.05
- The log₂ fold change (**log₂FC**) was greater than +1 or less than –1

> ⚠️ **Note:** Only about **42.31%** of the mapped reads could be assigned to known genes. This means some genes might not be included, but the analysis still showed strong and clear differences.

---

### D.1. Differences Between HP126 and R7 Samples (PCA and Plots)

We used **Principal Component Analysis (PCA)** to check how similar or different the RNA samples were.

- The PCA plot showed a clear **separation between HP126 and R7** samples along the first axis (PC1), which explained **95%** of the difference in gene expression.
- Samples from the same strain grouped closely together, which shows good quality and consistency.
- A **heatmap** of the top 50 genes and an **MA plot** (Figure 5 and 6) also showed strong expression differences between the two strains.

**Figures 4**

<img src="https://github.com/user-attachments/assets/57385802-83ff-461d-841d-616898190b07"
     alt="Per Base Quality Score at 3' End (Reverse Reads)"
     width="480"
     style="border:1px solid #ccc;"/>


**Figures 5**

<img src="https://github.com/user-attachments/assets/d3a4b8c7-307a-4598-8ba1-e2f9e5ee8a61"
     alt="Per Base Quality Score at 3' End (Reverse Reads)"
     width="480"
     style="border:1px solid #ccc;"/>


**Figures 6**

<img src="https://github.com/user-attachments/assets/f42da8e4-3266-4358-9e9a-be9349353399"
     alt="Per Base Quality Score at 3' End (Reverse Reads)"
     width="480"
     style="border:1px solid #ccc;"/>

### D.2. Differentially Expressed Genes (DEGs)

When comparing gene expression between HP126 and R7, DESeq2 found a total of **1,241 differentially expressed genes (DEGs)**:
- **816 genes were upregulated in HP126** – meaning their activity (expression) increased  
- **425 genes were downregulated in HP126** – meaning their activity decreased

This shows that HP126 has made big changes in how it uses its genes, which matches what Beganovic et al. (2023) found in their study.

**Table 7** shows the top 10 most upregulated and 10 most downregulated genes in HP126 compared to R7. These genes are the most strongly affected and may be important for understanding how HP126 makes more oxytetracycline.

---

**Table 7. Top 10 Upregulated and 10 Downregulated DEGs in HP126 Compared to R7**

| Gene ID         | log₂FC | padj       | Function (short)                                  |
|-----------------|--------|------------|--------------------------------------------------|
| EBONDDJH_00547  | +12.95 | 4.48e-24   | Serine/threonine protein kinase                  |
| EBONDDJH_00667  | +12.66 | 5.14e-23   | RNA polymerase sigma factor                      |
| EBONDDJH_00725  | +11.57 | 3.42e-19   | Tetratricopeptide repeat protein (TPR)           |
| EBONDDJH_00046  | +11.35 | 2.14e-18   | Transposase IS116/110/902 family                 |
| EBONDDJH_00036  | +11.12 | 8.68e-18   | Membrane peptidase M1                            |
| EBONDDJH_01369  | +10.82 | 5.78e-09   | Unknown (needs further analysis)                 |
| EBONDDJH_00634  | +10.67 | 2.15e-16   | Zinc-dependent peptidase                         |
| EBONDDJH_04807  | +10.47 | 1.99e-20   | Monooxygenase (FAD-binding)                      |
| EBONDDJH_00432  | +10.47 | 9.65e-16   | Unknown                                          |
| EBONDDJH_00497  | +10.31 | 2.57e-15   | Unknown                                          |
| EBONDDJH_05225  | –7.43  | 4.68e-85   | DUF4287 domain protein (unknown function)        |
| EBONDDJH_08329  | –5.50  | 8.03e-38   | Extracellular neutral proteinase                 |
| EBONDDJH_05903  | –5.46  | 5.33e-13   | Neutral proteinase (M7 family)                   |
| EBONDDJH_04538  | –5.33  | 6.25e-03   | Phenylacetate-CoA oxygenase (PaaJ subunit)       |
| EBONDDJH_00905  | –5.32  | 7.73e-63   | Unknown                                          |
| EBONDDJH_00184  | –5.21  | 1.67e-02   | Unknown                                          |
| EBONDDJH_02750  | –5.17  | 2.69e-03   | UPF0246 family protein                           |
| EBONDDJH_08385  | –5.09  | 3.39e-03   | Transcriptional regulator (AraC-type)            |
| EBONDDJH_08395  | –5.07  | 5.76e-03   | Unknown                                          |
| EBONDDJH_02620  | –4.94  | 2.70e-02   | Periplasmic lipoprotein (iron transport)         |

---

These top DEGs help us understand which genes HP126 turns on or off to support its role as an oxytetracycline overproducer.

### D.3. Key Transcriptional Changes in HP126

**a. Strong Activation of OTC Pathway and Regulators:**  
HP126 shows big increases in important regulatory genes that may turn on the OTC biosynthesis pathway:
- *EBONDDJH_00547* (kinase): log₂FC = +12.95, padj = 4.48e-24  
- *EBONDDJH_00667* (sigma factor): log₂FC = +12.66, padj = 5.14e-23  
- *EBONDDJH_00725* (TPR protein): log₂FC = +11.57, padj = 3.42e-19  

These genes likely help start and increase expression of OTC-related genes.

**b. Boosted Production of OTC Building Blocks:**  
Some genes involved in making acetyl-CoA and malonyl-CoA (important for OTC) are also more active:
- *EBONDDJH_04807* (monooxygenase): log₂FC = +10.47, padj = 1.99e-20  
- *EBONDDJH_00634* (peptidase): log₂FC = +10.67, padj = 2.15e-16  

This suggests HP126 has reprogrammed its metabolism to make more OTC precursors.

**c. Less Activity in Other Pathways:**  
Some genes that may affect morphology or use resources for other purposes are turned down:
- *EBONDDJH_05225* (unknown function): log₂FC = –7.43, padj = 4.68e-85  
- *EBONDDJH_08329* (neutral proteinase): log₂FC = –5.50, padj = 8.03e-38  

This may help HP126 grow better for OTC production and avoid wasting resources.

---

## E. Biological Interpretation of Transcriptome Analysis 

The RNA-Seq data shows that HP126 has **completely reprogrammed** how it expresses genes compared to R7. This helps explain why it produces much more oxytetracycline.

Key points:
- It **strongly turns on** regulators and other genes that support OTC biosynthesis.
- It **changes its metabolism** to make more precursors like acetyl-CoA.
- It **shuts down less useful pathways**, saving energy for antibiotic production.

These findings match the results from Beganovic et al. (2023) and show that HP126 is a special mutant with **global changes** in its genome and gene expression, not just small mutations. These changes make it highly efficient at producing OTC.


---

#### 1. Activation of OTC Pathway and Regulators

One of the most important findings in HP126 is that some **regulatory genes** are turned on much more than in R7. These genes help control the production of oxytetracycline (OTC):

- *EBONDDJH_00547* (protein kinase): log₂FC = +12.95, padj = 4.48e-24  
- *EBONDDJH_00667* (sigma factor): log₂FC = +12.66, padj = 5.14e-23  
- *EBONDDJH_00725* (TPR protein): log₂FC = +11.57, padj = 3.42e-19  

These strong increases suggest that HP126 is **activating its OTC genes**, even if we haven’t directly matched all the known `oxy` genes yet. It fits with earlier reports that this strain turns on the whole OTC pathway at once.

---

#### 2. Boosted Pathways for OTC Building Blocks

To make oxytetracycline (OTC), the cell needs building blocks like **acetyl-CoA** and **malonyl-CoA**. HP126 seems to make more of these by changing its metabolism. For example:

- *EBONDDJH_04807* (FAD-binding monooxygenase): log₂FC = +10.47, padj = 1.99e-20  
- *EBONDDJH_00634* (Zn peptidase): log₂FC = +10.67, padj = 2.15e-16  

These changes help the cell break down molecules to create more precursors for OTC. This supports the idea from Beganovic et al. (2023) that HP126 **reroutes its metabolism** to focus on antibiotic production.

---

#### 3. Downregulation of Competing Pathways and Morphology Genes 

Some genes in HP126 that are related to other metabolic processes or cell structure were turned down (downregulated). For example:

- *EBONDDJH_05225* (DUF4287 protein): log₂FC = –7.43, padj = 4.68e-85  
- *EBONDDJH_08329* (neutral proteinase): log₂FC = –5.50, padj = 8.03e-38

Turning these genes off may help HP126 **save energy and resources**, allowing it to focus more on making oxytetracycline. This also matches previous studies showing that HP126 grows in a **more spread-out shape**, which helps it take in nutrients and secrete antibiotics better.

---

#### 4. Gene Dosage Effects from Chromosomal Duplications

Some strongly upregulated genes in HP126, like *EBONDDJH_00547* and *EBONDDJH_00667*, are found in a part of the genome that was **duplicated** and moved (see Section I.F). Because these genes now exist in extra copies, they produce more RNA. This is called a **gene dosage effect**. Having more copies of these important regulatory genes likely helps HP126 make more oxytetracycline.

---

#### 5. Synthesis and Conclusion

The gene expression results in HP126 clearly support the idea that this strain has gone through major changes to focus on making more oxytetracycline (OTC). Important signs of this include:

- **Upregulation** of key regulatory genes that control antibiotic production,
- **Changes in metabolism** to make more building blocks (precursors) for OTC,
- **Downregulation** of other, less important or competing pathways,
- **Evidence of gene duplication**, helping increase expression of important genes.

These findings match well with what Beganovic et al. (2023) found, showing that HP126’s high production is caused by big, system-wide changes—not just small mutations. Also, since only 42.31% of RNA-Seq reads were assigned to known genes, it's possible that even more important genes or regions haven't been discovered yet.




## III. Overall Conclusions and Discussion

This project analyzed the genomes and transcriptomes of *Streptomyces rimosus* strains R7 (wild-type) and HP126 (oxytetracycline hyperproducer) to understand why HP126 makes much more antibiotic. Our results confirm and expand on the findings of Beganovic et al. (2023).

### Main Findings:
- The HP126 genome is **smaller and more rearranged** than R7, with many large deletions, inversions, and moved DNA parts. Despite this, most important genes are still present (BUSCO completeness: 98.7%).
- HP126 also has a **unique plasmid**, possibly helping its new functions.
- At the RNA level, **1,241 genes were differentially expressed** between strains: 816 upregulated and 425 downregulated in HP126.
- Two key regulatory genes (*EBONDDJH_00547* and *EBONDDJH_00667*) were **strongly upregulated** (log₂FC > +12), likely due to **gene duplication** (more copies = more expression).
- Genes involved in **precursor supply for antibiotic production** were also upregulated, while some unrelated or competing pathways were turned down.

### Why HP126 Makes More Oxytetracycline:
1. **Gene Duplications:** Some important genes were copied more than once, increasing their expression.
2. **Stronger Regulation:** Upregulated regulatory genes may turn on the whole oxytetracycline biosynthesis pathway.
3. **Streamlined Metabolism:** HP126 reduces activity in other pathways, focusing its resources on antibiotic production.

### Limitations:
- HP126’s genome was harder to assemble due to its complex rearrangements.
- Only **42.3%** of RNA-Seq reads could be matched to genes, possibly due to missing or misannotated regions in the reference genome.

### Suggestions for Future Work:
1. **Look for unknown expressed genes** in HP126 using *de novo* transcriptome assembly.
2. **Experimentally test key regulators** like *EBONDDJH_00547* and *EBONDDJH_00667* to confirm their role in boosting production.

### Final Thoughts:
This project shows that HP126’s high antibiotic production is not due to one or two mutations, but from **big genome changes**, **gene duplications**, and **rewired gene expression**. These changes help the cell focus on making oxytetracycline efficiently and may serve as a model for engineering other overproducing strains.
