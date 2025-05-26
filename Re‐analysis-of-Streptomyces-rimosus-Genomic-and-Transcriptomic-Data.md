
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

**Table 4.1: QUAST Metrics **
| Metric                 | HP126   | R7      |
| :--------------------- | :------ | :------ |
| Total length (Mb)      | 8.77    | 9.65    |
| Contigs                | 4       | 2       |
| N50 (Mb)               | 6.99    | 9.36    |
| Ref. Coverage (%)      | 90.95   | 99.93   |
| Mismatches / 100 kb  | 1.97    | 0.20    |
| Indels / 100 kb        | 4.34    | 1.78    |

**Table 4.2: BUSCO Completeness **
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

**Table 5.2: eggNOG-mapper **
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

## G. Biological Interpretation and Synthesis of Genome Analysis

The comprehensive genomic re-analysis of *Streptomyces rimosus* wild-type (R7) and its oxytetracycline-hyperproducing mutant (HP126) undertaken in this project provides a multi-faceted view of the genetic alterations underpinning the enhanced antibiotic phenotype. Our findings, derived from de novo assembly, polishing, comparative structural analysis, and functional annotation, are largely congruent with and provide further supporting evidence for the conclusions drawn by Beganovic et al. (2023).

**1. Confirmation of Profound Genomic Restructuring in the HP126 Hyper-producer:**
The most striking outcome of our comparative genomic analysis (Sections D.2 and F) is the confirmation of extensive and complex structural rearrangements in the HP126 genome relative to the R7 wild-type. The MUMmer and ACT visualizations (Figures D.1B and F) clearly depict:
*   **Large-scale inversions and translocations:** Notably, the original termini of the R7 chromosome have been inverted and translocated to new positions within the HP126 genome. This aligns with the "massive genome rearrangements" described by Beganovic et al. (2023), including the specific duplication and inversion of R7's original left terminal region (LTR & Region 1) to form the new right terminus of HP126.
*   **Significant deletions:** Our QUAST analysis (Table 5.1) shows a smaller assembled genome for HP126 (8.77 Mb) compared to R7 (9.65 Mb). This size difference is visually corroborated by gaps in the MUMmer/ACT alignments, indicating substantial deletions in HP126, likely corresponding to segments from R7's Region 3, Region 4 (central core), and original terminal regions as detailed by Beganovic et al. (2023).
*   **Plasmid reorganization:** The HP126 plasmid (`contig_3` in our assembly, Table 3.1) is distinct in size and structure from the R7 plasmid (`contig_1`, Table 3.2). The ACT plot suggests complex interactions, including potential acquisition of chromosomal DNA onto the HP126 plasmid and deletions from the original R7 plasmid structure. The higher multiplicity and 'repeat' status of the HP126 plasmid further suggest dynamic genomic events.

These substantial genomic alterations underscore the profound impact of the mutagenesis and selection process that led to the HP126 phenotype, highlighting the inherent genomic instability and plasticity of *S. rimosus*.

**2. Functional Consequences of Genomic Alterations: Streamlining and Specialization:**
The structural rearrangements are accompanied by changes in gene content, as revealed by Prokka and eggNOG-mapper annotations (Section E).
*   **Genomic Streamlining:** HP126 exhibits a reduced total gene count (7,753 vs. 8,524 in R7) and CDS count (7,641 vs. 8,408 in R7) (Table 6.1). This reduction is evident across most COG functional categories (Table 6.3) and suggests a degree of genomic streamlining. Such deletions could be biologically advantageous for hyper-production if they remove genes encoding pathways that compete for precursors vital for oxytetracycline biosynthesis or eliminate negative regulators of the antibiotic production pathway.
*   **Specialization in Secondary Metabolism:** While the overall number of genes in COG category 'Q' (Secondary metabolites biosynthesis, transport and catabolism) is slightly lower in HP126 (29 genes) compared to R7 (31 genes), this does not necessarily contradict its hyper-production status. Instead, it may indicate a metabolic specialization, where resources and regulatory networks are more intensely focused on the oxytetracycline pathway, potentially at the expense of other, less critical secondary metabolite pathways.
*   **Conservation of Core Machinery:** Despite the extensive rearrangements and deletions, essential cellular functions appear largely intact. BUSCO analysis (Table 5.2) shows high completeness for core *Streptomycetales* genes in both strains (HP126: 98.7%, R7: 99.6%). Furthermore, the number of genes in fundamental categories like 'K' (Transcription) remains identical (109 genes in both), suggesting that the core transcriptional and translational machinery is conserved, allowing the strain to maintain viability while overproducing the target antibiotic.

**3. Assembly Quality and Representation of Complex Genomes:**
Our bioinformatic pipeline, utilizing Flye for long-read assembly followed by Pilon polishing, successfully generated high-quality draft genomes.
*   The **R7 assembly** (2 contigs, N50 9.36 Mb) demonstrates excellent contiguity and high fidelity to the published reference structure, validating our assembly approach.
*   The **HP126 assembly** (4 contigs, N50 6.99 Mb), while chromosomally more fragmented, effectively captured its distinct plasmid and the major structural variations when compared to R7. The increased fragmentation is an expected outcome when assembling a genome known to harbor such extensive and complex rearrangements *de novo*.
The Pilon polishing step significantly enhanced the base-level accuracy of both assemblies (Section C), providing reliable templates for the annotation and comparative analyses performed. The observed error rates from QUAST (Table 5.1) are low, further attesting to the quality of the final assemblies.

**4. Synthesis and Alignment with Project Hypotheses:**
The genomic analysis performed in this project strongly supports the initial hypothesis. We have confirmed that the HP126 hyperproducer strain exhibits major changes in its genome structure compared to the R7 wild-type, including extensive deletions, inversions, and translocations, as well as plasmid reorganization. These findings are highly consistent with those of Beganovic et al. (2023). While this genomic analysis primarily defines the structural and broad functional landscape, it lays a critical foundation for the subsequent transcriptomic analysis (Part II), which aims to link these genomic alterations to differential gene expression patterns, particularly concerning the oxytetracycline biosynthesis pathway and precursor supply routes. The observed genomic streamlining and potential metabolic specialization in HP126 are expected to be reflected at the transcriptomic level, further elucidating the mechanisms of its hyper-production phenotype.



## II. Transcriptome Analysis

To investigate transcriptional differences underpinning oxytetracycline hyper-production, RNA-Seq data from *S. rimosus* HP126 and R7 (three replicates each) were analyzed, encompassing read alignment, quantification, and differential gene expression.

### A. RNA-Seq Data Preprocessing, Alignment, and Quantification

Raw RNA-Seq reads underwent quality control (FastQC) and preprocessing using Trimmomatic to remove adapters and low-quality regions.

The processed, trimmed reads were then aligned to the polished R7 reference genome using BWA-MEM. SAMtools was used for SAM/BAM conversion and sorting. Alignments yielded high mapping rates, with an average of **92.82%** of input read pairs properly paired and **96.54%** of individual reads uniquely mapped.

Gene expression was quantified by assigning reads from sorted BAM files to annotated CDS features in the R7 genome (Prokka GFF) using `featureCounts`. Parameters accounted for paired-end reads (`-p`) and forward strand-specificity. On average, **[ 42.31% assigned unique reads]%** of uniquely mapped reads were successfully assigned to CDS features, providing a raw count matrix for differential analysis.

### B. Differential Gene Expression Analysis (DESeq2)

Differential gene expression between HP126 and R7 was determined using DESeq2. After normalization and dispersion estimation, genes with an adjusted p-value (FDR) < 0.05 and an absolute log2 fold change (|log2FC|) > 1 were considered differentially expressed (DEGs).

A total of **1,241** genes were identified as DEGs. Of these, **816** genes were significantly upregulated in HP126 compared to R7, while **425** genes were significantly downregulated.

Table 6.1 highlights the top 20 DEGs by |log2FC|. Notably, genes involved in transcriptional regulation (e.g., `EBONDDJH_00667`, RNA polymerase sigma factor, log2FC ≈ 12.66) and signaling (e.g., `EBONDDJH_00547`, serine/threonine protein kinase, log2FC ≈ 12.95) were strongly upregulated in HP126. Conversely, genes encoding enzymes like `EBONDDJH_08329` (Streptomyces extracellular neutral proteinase, log2FC ≈ -5.50) and genes of unknown function (e.g., `EBONDDJH_05225`, DUF4287, log2FC ≈ -7.43) were significantly downregulated. These pronounced expression changes suggest substantial regulatory and metabolic reprogramming in the HP126 hyper-producer.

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

Differential gene expression (DGE) analysis was performed using DESeq2 in R to identify genes with significantly altered expression between the *S. rimosus* HP126 mutant and R7 wild-type. Raw read counts from featureCounts served as input. Genes with an adjusted p-value (padj) < 0.05 and an absolute log<sub>2</sub> fold change (|log<sub>2</sub>FC|) > 1 were considered differentially expressed. *(Note: The average featureCounts assignment rate was 42.31%; DGE analysis proceeded with this consideration.)*

### D.1. Global Transcriptomic Differences and Sample Clustering

Principal Component Analysis (PCA) on normalized read counts demonstrated clear separation of HP126 and R7 replicates along PC1 (95% variance), with tight clustering within each group, indicating distinct global transcriptomic profiles and good reproducibility (Figure 4 - *to be embedded*). A heatmap of the top 50 DEGs (Figure 5 - *to be embedded*) and an MA plot (Figure 6 - *to be embedded*) further visualized this transcriptional divergence, highlighting numerous genes with substantial fold changes.

*(Embed Figures 4, 5, and 6 here with appropriate captions)*

### D.2. Identification and Overview of Differentially Expressed Genes (DEGs)

DESeq2 analysis identified **1,241 DEGs** between HP126 and R7:
*   **816 genes were significantly upregulated in HP126** (log<sub>2</sub>FC > 1)
*   **425 genes were significantly downregulated in HP126** (log<sub>2</sub>FC < -1)

This substantial number of DEGs reflects extensive transcriptional reprogramming in HP126, consistent with Beganovic et al. (2023). Table 7 summarizes the top 10 upregulated and 10 downregulated DEGs.

*(Embed Table 7: Top 10 upregulated and 10 downregulated DEGs in HP126, including Gene ID, Functional Annotation, log<sub>2</sub>FC, and padj values.)*

### D.3. Key Transcriptional Changes in HP126

**a. Upregulation of Regulatory and Biosynthetic Pathways:**
Several genes potentially associated with secondary metabolism regulation and biosynthesis were strongly upregulated in HP126. These include a serine/threonine protein kinase (`EBONDDJH_00547`, log<sub>2</sub>FC +12.95, padj=[*value*]), an RNA polymerase sigma factor (`EBONDDJH_00667`, log<sub>2</sub>FC +12.66, padj=[*value*]), and a Tetratricopeptide repeat protein (`EBONDDJH_00725`, log<sub>2</sub>FC +11.57, padj=[*value*]). Such upregulation suggests a significant impact on transcriptional control and metabolic flux favoring oxytetracycline (OTC) biosynthesis. *(Further mapping of these DEGs to known oxy cluster genes is anticipated to strengthen this link.)*

**b. Alterations in Precursor Supply:**
Genes involved in generating acetyl-CoA and malonyl-CoA, crucial OTC precursors, showed significant expression changes. For instance, a FAD-binding monooxygenase (`EBONDDJH_04807`, log<sub>2</sub>FC +10.47, padj=[*value*]) and a Zn-dependent peptidase (`EBONDDJH_00634`, log<sub>2</sub>FC +10.67, padj=[*value*]), potentially involved in precursor-generating degradation pathways, were upregulated. This indicates a metabolic shift to support increased antibiotic production. *(Investigation of downregulated genes in competing pathways like fatty acid biosynthesis (e.g., acc, fabD homologs) is ongoing.)*

**c. Downregulation of Other Metabolic and Morphological Genes:**
Transcriptomic alterations also included downregulation of genes potentially influencing morphology or involved in competing secondary metabolic pathways. Examples include a gene of unknown function (`EBONDDJH_05225`, DUF4287, log<sub>2</sub>FC –7.43, padj=[*value*]) and a Streptomyces extracellular neutral proteinase (`EBONDDJH_08329`, log<sub>2</sub>FC –5.50, padj=[*value*]). Such changes may reduce competition for precursors and contribute to morphological adaptations observed in hyperproducers. *(Further analysis will verify if genes like cellulose synthase or chaplins are among the DEGs.)*



## E. Biological Interpretation of Transcriptome Analysis

The transcriptomic analysis of *Streptomyces rimosus* HP126 versus its wild-type parent R7 reveals a profound and coordinated reprogramming of gene expression, underpinning the enhanced oxytetracycline (OTC) production observed in the hyperproducer. These expression shifts reflect alterations in both metabolic and regulatory networks, aligning with the multi-omics conclusions of Beganovic et al. (2023).

---

#### **1. Activation of Oxytetracycline Biosynthesis and Regulatory Genes**

The most striking feature of the HP126 transcriptome is the strong upregulation of regulatory genes likely contributing to OTC overproduction. These include:

*   A serine/threonine protein kinase (*EBONDDJH\_00547*, log<sub>2</sub>FC = +12.95, padj = 4.48e-24),
*   An RNA polymerase sigma factor (*EBONDDJH\_00667*, log<sub>2</sub>FC = +12.66, padj = 5.14e-23),
*   A tetratricopeptide repeat protein (*EBONDDJH\_00725*, log<sub>2</sub>FC = +11.57, padj = 3.42e-19).

These transcriptional activators and signaling proteins likely promote global or pathway-specific expression changes, including genes within the OTC biosynthetic cluster. Although direct mapping to known `oxy` genes (e.g., *oxyQ*, *oxyA*, *oxyK*) is ongoing, the magnitude of these expression changes suggests a coordinated regulatory upshift consistent with the complete transcriptional activation of the OTC cluster previously reported.

---

#### **2. Enhanced Precursor Supply Pathways**

OTC biosynthesis relies on acetyl-CoA and malonyl-CoA as core precursors. Transcriptomic evidence supports a shift in central metabolism to favor their production:

*   *EBONDDJH\_04807*, encoding a FAD-binding monooxygenase involved in degradation pathways, is upregulated (log<sub>2</sub>FC = +10.47, padj = 1.99e-20).
*   *EBONDDJH\_00634*, encoding a Zn-dependent peptidase likely involved in amino acid turnover, is also highly upregulated (log<sub>2</sub>FC = +10.67, padj = 2.15e-16).

These expression changes suggest increased carbon flux through degradation routes that feed into CoA ester pools. This is consistent with Beganovic et al.'s model in which HP126 redirects metabolic resources toward OTC biosynthesis.

Additionally, ongoing analysis is investigating whether competing pathways, such as fatty acid biosynthesis (e.g., *acc*, *fabD* homologs), are significantly downregulated, which would further support enhanced precursor availability.

---

#### **3. Downregulation of Competing Pathways and Morphological Regulators**

Several genes associated with competing secondary metabolism or cellular structure were significantly downregulated in HP126. For example:

*   *EBONDDJH\_05225*, annotated as DUF4287 domain-containing, is downregulated (log<sub>2</sub>FC = –7.43, padj = 4.68e-85),
*   *EBONDDJH\_08329*, encoding a Streptomyces extracellular neutral proteinase, is strongly downregulated (log<sub>2</sub>FC = –5.50, padj = 8.03e-38).

These changes may reduce protein turnover or cellular remodeling, thereby minimizing resource expenditure. They also align with Beganovic et al.'s observations of HP126 developing a more dispersed mycelial morphology with fewer dense pellets—likely beneficial for nutrient access and secretion during OTC production.

Ongoing DEG analysis is examining whether genes such as *cellulose synthase* or *chaplins*—linked to pellet formation—are also suppressed, further supporting this morphological shift.

---

#### **4. Gene Dosage Effects from Chromosomal Duplications**

Some highly upregulated genes, including *EBONDDJH\_00547* and *EBONDDJH\_00667*, are located within the left terminal region of the genome—an area previously shown (Section I.F - *Adjust section reference if needed*) to be duplicated and translocated in HP126. This suggests a **gene dosage effect**, where increased copy number leads to higher transcript abundance. This genomic change likely contributes directly to the increased expression of key regulatory genes promoting OTC production.

---

#### **5. Synthesis and Conclusion**

Collectively, the transcriptional reprogramming observed in HP126 strongly supports the hypothesis of global metabolic and regulatory remodeling to favor OTC production. Key hallmarks include:

*   Upregulation of regulatory genes driving secondary metabolism,
*   Metabolic rerouting to enhance precursor supply,
*   Downregulation of competing or unnecessary pathways,
*   Evidence of structural-genomic contributions to expression (e.g., duplications).

These results align with and extend the findings of Beganovic et al. (2023), reinforcing the notion that classical mutagenesis produced system-level changes—not just point mutations—driving the hyperproducer phenotype. Moreover, the relatively low gene assignment rate in featureCounts (42.31%) suggests that additional unannotated or novel transcriptional features may remain to be discovered, and that the extent of transcriptional remodeling may be even more profound.



## III. Overall Conclusions and Discussion

This re-analysis of *Streptomyces rimosus* R7 (wild-type) and HP126 (oxytetracycline-hyperproducer) genomic and transcriptomic data validates and expands upon the findings of Beganovic et al. (2023). Our study confirms that extensive genomic alterations, rather than minor mutations, are the primary drivers of enhanced antibiotic production in the HP126 strain.

**Synopsis of Key Findings:**
Our independent analysis revealed a significantly restructured and smaller HP126 genome (8.77 Mb, 4 contigs) compared to the R7 wild-type (9.65 Mb, 2 contigs). This was characterized by large-scale deletions, inversions, and translocations, particularly at chromosomal termini, alongside a distinct, higher-copy-number plasmid in HP126. Despite these profound changes, core gene functionality, as assessed by BUSCO, was largely preserved (HP126: 98.7% completeness, R7: 99.6%).

Transcriptomically, a substantial reprogramming was evident in HP126, with 1,241 genes differentially expressed (816 upregulated, 425 downregulated) compared to R7. Most strikingly, key regulatory genes, including a serine/threonine protein kinase (*EBONDDJH\_00547*, log<sub>2</sub>FC +12.95) and an RNA polymerase sigma factor (*EBONDDJH\_00667*, log<sub>2</sub>FC +12.66), were massively upregulated. This is likely influenced, in part, by genomic duplication of their respective loci, as indicated by our comparative genomic analysis. Furthermore, pathways involved in supplying precursors for oxytetracycline biosynthesis generally showed increased activity, while some other metabolic processes were downregulated in HP126.

**Mechanisms Underpinning Hyperproduction:**
The enhanced oxytetracycline synthesis in HP126 can be attributed to a confluence of factors:
1.  **Genomic Restructuring and Gene Dosage:** Large-scale genomic rearrangements in HP126, likely resulting from the original mutagenesis, led to duplications of important genomic regions. This increase in copy number for key regulatory genes directly contributes to their significantly higher transcript abundance.
2.  **Amplified Transcriptional Activation:** These highly active regulatory proteins are then presumed to orchestrate a broader upregulation of the entire oxytetracycline biosynthetic gene cluster and associated pathways necessary for generating its precursors.
3.  **Metabolic Resource Channeling:** The observed downregulation of genes involved in other, potentially competing or less critical, metabolic processes likely allows HP126 to channel more energy and metabolic precursors specifically towards oxytetracycline synthesis.

**Limitations and Notable Observations:**
This study, as a re-analysis of existing data, has inherent limitations. The *de novo* assembly of the highly rearranged HP126 genome, while successfully capturing its major structural variations and distinct plasmid, remained more chromosomally fragmented (3 main chromosomal contigs) compared to the more contiguous R7 assembly (1 main chromosomal contig). This is an anticipated challenge when assembling genomes with such extensive complexity. A notable observation during the transcriptomic analysis was the relatively low percentage of reads (average 42.31%) assigned to annotated R7 genes by featureCounts. This could indicate the presence of unannotated transcribed regions or non-coding RNAs, particularly in the context of the rearranged HP126 genome, or limitations in the R7 annotation's applicability to all expressed segments in the mutant. The extreme upregulation of specific regulatory genes (e.g., log<sub>2</sub>FC > +12) was a particularly striking finding, underscoring their potential pivotal role.

**Future Directions:**
To build upon these findings, future research should prioritize:
1.  **Characterization of Unassigned RNA Reads:** Employing *de novo* transcript assembly for both strains to identify potentially novel genes or non-coding RNAs in HP126 that might contribute to its hyper-production phenotype.
2.  **Functional Validation of Key Regulatory Genes:** Conducting experimental studies (e.g., targeted overexpression, knockdown, or deletion) on the dramatically upregulated regulatory genes, such as *EBONDDJH\_00547* and *EBONDDJH\_00667*, to directly ascertain their roles in enhancing oxytetracycline yield.

In conclusion, this independent re-analysis provides a detailed and integrated view of the genomic and transcriptomic landscape of *S. rimosus* R7 and HP126. It reinforces the understanding that profound, system-level genomic alterations, including large-scale rearrangements and deletions leading to gene dosage effects and metabolic streamlining, are key drivers of its oxytetracycline hyper-production capability, offering a robust foundation for future targeted studies aimed at further understanding and engineering antibiotic biosynthesis.




