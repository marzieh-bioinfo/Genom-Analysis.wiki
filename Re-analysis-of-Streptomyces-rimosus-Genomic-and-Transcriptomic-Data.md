
# 1. Introduction

I am doing a project again with genomic and transcriptomic data of Streptomyces rimosus, R7(the wild-type) and the mutant one, HP126.
The HP126 makes more oxytetracycline antibiotic. I am using the paper from Beganovic.
My question is: **what are the changes in the genes and their transcription that make HP126 produce more antibiotic than R7?**

* For the **genomic data**, I think I will find some changes in the structure of the genome in HP126 rather than R7.(paper found that a hyper-producing mutant, HP126, had many mutations, like genomic rearrangements.)
* For the **transcriptomic data**, I want to see that the genes for making oxytetracycline are expressed more. 

---
# 2. Genome Analysis: From Raw Reads to Assembled Genomes 
## 2.1  Quality Control of Raw Sequencing Reads

The first step was to assess the quality of the raw sequencing data for both strains.

### Short Reads (Illumina)
I checked the Illumina reads with FastQC. The forward reads are good. But the reverse reads are not so good at the end. The "Per base seq. quality" check did not pass for the reverse reads. The GC content is 71–72% for all of them (Table 1).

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
The Nanopore long reads were assembled de novo using the Flye assembler. The assembly resulted in a larger and more contiguous genome for R7 (9.65 Mb in 2 contigs) compared to HP126 (8.77 Mb in 4 contigs). High-coverage contigs in both assemblies were identified as plasmids, consistent with the findings of Beganovic et al. (2023).


## 2.2 _De Novo_ Genome Assembly and Polishing

I used the Nanopore long reads to assemble the genomes of HP126 and R7 without using a reference genome, using the Flye assembler. 

### Assembly of S. rimosus HP126

The Flye assembly of HP126 gave 4 contigs with a total length of about 8.77 million bp (Table 2.1).
The largest one, contig_1 (6.99 Mb), is the N50. based on its size (550,785 bp) and high coverage (340), and matching the plasmid size in Beganovic et al. (2023), we can say contig_3 is the plasmid.

**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_1 | 6991808     | 168      | N     | N      | 1     |
| contig_4 | 1053786     | 167      | N     | N      | 1     |
| contig_3 | 550785      | 340      | N     | Y      | 2     |
| contig_2 | 170366      | 244      | N     | N      | 1     |

### Assembly of S. rimosus R7

The R7 assembly gave 2 contigs with a total length of about 9.65 million bp. The largest one, contig_3 (9.36 Mb), is the N50. Our results match Beganovic et al.(2023): contig_1(about 292,000 bp, 377 coverage) is the plasmid (Table 2.2).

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

## Assembly Polishing (Pilon)

After assembling the genomes, I applied the Pilon tool with Illumina short reads to correct sequencing errors. Long reads build the structure, and short reads fix small mistakes.

- **HP126 Strain**: Pilon made **5,040 total corrections**, including **4,975 small insertions**, **53 SNPs**, and **12 small deletions**(table 3.1).

- **R7 Strain**: Pilon made **5,975 total corrections**, including **5,892 small insertions**, **66 SNPs**, and **17 small deletions**(table 3.2).  

Pilon polishing improved the accuracy of both assemblies by fixing thousands of small errors without altering the overall genome structure. 

**Table 3.1. Pilon Polishing– HP126**
| Correction Type  | Count |
|------------------|-------|
| SNPs             | 53    |
| Small Insertions | 4,975 |
| Small Deletions  | 12    |
| **Total**        | **5,040** |
| Contigs Post-Pilon | 4     |


**Table 3.2. Pilon Polishing– R7**
| Correction Type  | Count |
|------------------|-------|
| SNPs             | 66    |
| Small Insertions | 5,892 |
| Small Deletions  | 17    |
| **Total**        | **5,975** |
| Contigs Post-Pilon | 2     |


In both strains, **small insertions** were the most common type of correction, followed by SNPs and small deletions.  
R7 had slightly more corrections than HP126 (**5,975 vs. 5,040**), suggesting it had more base-level differences to fix.  
Since the number of contigs did not change for either strain, the polishing improved the quality without altering the genome structure.

---
# 3.Genome Evaluation and Comparison
## 3.1 Assembly Quality Assessment(QUAST and BUSCO)

After polishing, I evaluated the final assemblies.


### QUAST 
QUAST metrics (Table 4.1) show that R7 is larger and more contiguous than HP126. R7 covers almost all of the reference genome (~99.9%), while HP126 has lower coverage (~91%), likely due to structural changes.

**Table 4.1. QUAST Metrics**

| Metric                   | HP126         | R7           |
|--------------------------|--------------|--------------|
| Genome size (Mb)         | 8.77         | 9.65         |
| Contigs                  | 4            | 2            |
| Largest contig (Mb)      | 6.99         | 9.36         |
| Reference coverage (%)   | 90.95        | 99.93        |
| Mismatches / 100 kb      | 1.97         | 0.20         |
| Indels / 100 kb          | 4.34         | 1.78         |



### BUSCO 
BUSCO results (Table 4.2) show that both the HP126 and R7 assemblies are in high quality. Both genomes show a BUSCO completeness score of 99.2%, which is generally considered good for a genome assembly.This high level of completeness, with very few fragmented genes (0.8%) and no missing core genes in either assembly, indicates that the assemblies are almost fully perfect.The majority of the complete genes are single-copy (96.0% in HP126 and 95.2% in R7), with a low percentage of duplicated genes (3.2% in HP126 and 4.0% in R7). These findings suggest that despite any structural differences in the HP126 genome, its core gene completeness has not been compromised.

**Table 4.2. BUSCO Completeness**

| Strain | Complete (S/D)       | Fragmented | Missing |
|--------|----------------------|------------|---------|
| HP126  | 99.2% (96.0% / 3.2%) | 0.8%       | 0.0%    |
| R7     | 99.2% (95.2% / 4.0%) | 0.8%       | 0.0%    |


## 3.2. Whole-Genome Structural Comparison (MUMmer and ACT)

### MUMmer 

I used MUMmer to align both assemblies to the reference genome. The alignment of R7(Figure D.1A) produced a straight, continuous diagonal line, indicating its structure is conserved. In contrast, the HP126 alignment(Figure D.1B) is fragmented, displaying multiple inversions (blue lines) and rearrangements (red lines), demonstrating significant structural changes.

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

To visualize the differences between the two strains directly, I compared them using BLASTN and ACT. The ACT plot shows that HP126’s DNA has many changes compared to R7, including inverted DNA (blue lines), rearrangements (crossing lines), and deletions (gaps).

 **Figure 4: ACT Comparison of R7 (top) and HP126 (bottom)**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
  alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
  width="480"
  style="border:1px solid #ccc;"/>

These changes suggest that HP126 lost non-essential DNA, kept key antibiotic genes, and reorganized its DNA, which possibly allows for better control of antibiotic production.


## 3.3 Genome Annotation: Identifying the Genetic Parts

Genome annotation finds genes and predicts their functions. Prokka was used for structural annotation and eggNOG-mapper for functional annotation.

### Structural and Functional Annotation
Prokka showed R7 has a larger genome and more genes than HP126 (Table 5.1). HP126’s smaller genome and fewer protein-coding genes may mean it has lost some non-essential genes. EggNOG-mapper confirmed R7 has more annotated genes, though both strains retain similar biological capabilities (Table 5.2).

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
| Annotated Genes | 7,366  | 8,077  | Genes with known functions                 |
| Seed Orthologs  | 7,373  | 8,086  | Genes similar to those in other species    |
| DB Matches      | 20,085 | 21,538 | Total matches in databases                 |
| Unique GO Terms | 548    | 558    | Different types of biological functions    |


### COG Functional Categories
When comparing COG functional categories, **R7** has more genes in most categories. However, the count for **Q (Secondary metabolites)** is almost the same (R7 = 31, HP126 = 29). This is a crucial finding: HP126 makes more oxytetracycline not by having more antibiotic genes, but likely due to how its other genes are regulated.

**Table: Selected COG Categories**

| COG | Description                                           | R7    | HP126 |
|-----|-------------------------------------------------------|-------|-------|
| P   | Inorganic ion transport and metabolism                | 2,171 | 2,030 |
| D   | Cell cycle control, division, chromosome partitioning | 1,708 | 1,560 |
| C   | Energy production and conversion                      | 1,538 | 1,458 |
| S   | Function unknown                                      | 885   | 885   |
| K   | Transcription                                         | 109   | 109   |
| V   | Defense mechanisms                                    | 48    | 46    |
| Q   | Secondary metabolites (e.g., antibiotic production)   | 31    | 29    |

---
# 4. Transcriptome Analysis: Changes in Gene Activity
## 4.1. RNA-Seq Data Processing and Differential Expression Analysis

I used RNA-Seq to compare gene activity. Reads were checked, cleaned, mapped to the R7 genome, and gene counts were generated. Gene expression differences between HP126 and R7 were tested with DESeq2. The top 20 differentially expressed genes are shown in Table 6.1.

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
    
## 4.2. Visualizing Expression Differences

To compare gene activity between HP126 and R7, I used three plots.
- **PCA Plot:** My plot shows all my samples as dots. PC1 explains 95% of all the difference! All the HP126 are on one side and all the R7 are on the other. This tells me that their gene use is completely different.
- **Heatmap Plot:** I made a heatmap for the 50 genes that changed the most. All the R7 are grouped together on one side, and all the HP126 samples are grouped on the other, showing very different gene usage patterns.
- **MA Plot:** This plot is very strong proof that there are real, big differences. There are many blue dots high above the middle line (genes turned ON in HP126) and many far below (genes turned OFF in HP126).


**Figure 5 – PCA Plot** <img src="https://github.com/user-attachments/assets/57385802-83ff-461d-841d-616898190b07" width="480"/>

**Figure 6 – Heatmap of Top 50 DEGs** <img src="https://github.com/user-attachments/assets/d3a4b8c7-307a-4598-8ba1-e2f9e5ee8a61" width="480"/>

**Figure 7 – MA Plot** <img src="https://github.com/user-attachments/assets/f42da8e4-3266-4358-9e9a-be9349353399" width="480"/>

## 4.3. Interpretation of Gene Expression Changes in HP126
When I checked the DESeq2 results, I saw that HP126 uses its genes in a very different way from R7.
-  **Regulator genes turned on:** Genes like protein kinase (EBONDDJH_00547) and sigma factor (EBONDDJH_00667) were more than 12 times higher in HP126. These genes may help **switch on the OTC pathway indirectly**.
-  **Metabolism genes up:** Genes like peptidase and monooxygenase were also higher in HP126. These genes probably make more precursors, which are needed to build OTC.
-  **Unneeded genes down**: Some genes not directly related to OTC were reduced, which helps save energy.

In short, HP126 did not only change its DNA; it also **changed how it uses its genes**. It turns on genes for regulation and precursors while turning off less important ones.

---
# 5. Overall Conclusions and Discussion
I wanted to know why HP126 makes much more oxytetracycline (OTC) than R7. My results were very close to Beganovic et al. (2023).

* **HP126’s DNA is smaller and rearranged**.
-  * HP126 lost DNA that was not needed.
-  * Some parts of its DNA were flipped, deleted, or moved.
-  * This makes the genome “streamlined,” so the bacteria uses less energy.
* **HP126 uses its genes in a smarter way**.
-  * Regulator genes are more active, turning on the OTC pathway even though the OTC genes themselves did not change.
-  * Metabolic genes for making building blocks are higher, giving more material for OTC.
-  * Unimportant genes are turned down, saving energy.


**HP126 works like an efficient antibiotic factory that removed useless machines, reorganized important ones, and made them run faster. That is why it makes much more oxytetracycline than R7**.






















I compared the distribution of genes in selected COG (Clusters of Orthologous Groups) functional categories between **R7** and **HP126**.

- **R7** has more genes in most categories because it has a larger genome.
- **HP126** retains most important functional categories despite having fewer total genes.
- Both strains have similar counts in **Q** (secondary metabolites), meaning both can produce antibiotics, but HP126 might be optimized for oxytetracycline production.
- The high number in **S** (unknown function) shows that many genes have roles we still don’t know.




* **R7** has more genes overall (P: 2,171 vs 2,030; D: 1,708 vs 1,560; C: 1,538 vs 1,458).
* **Q (secondary metabolites)** is almost the same (R7 = 31, HP126 = 29), showing both can make antibiotics.
* The key difference is that **HP126 makes more oxytetracycline not by having more Q genes, but likely due to how its genes in transcription (K = 109 vs 109) and unknown functions (S = 885 vs 885)** are regulated.

**antibiotic genes (Q)** → R7: 31, HP126: 29, but HP126 is still the stronger antibiotic producer.

---
## Comparative Genome Analysis (BLASTN and ACT)

I compared the genomes of **R7** (wild-type) and **HP126** (mutant) to see how their DNA is different.

* **BLASTN**: Finds similar regions between two genomes.
* **ACT (Artemis Comparison Tool)**: Shows the similarities and differences as a picture.

### Methodology

1. I made a **BLAST database** from the polished R7 genome.
2. I used **ACT** to visualize the results

**Figure F: ACT-Plot**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
  alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
  width="480"
  style="border:1px solid #ccc;"/>

### Interpretation of Genomic Rearrangements

The ACT plot shows that HP126’s DNA has many changes compared to R7:

* **Blue lines** = DNA matches but inverted (opposite direction).
* **Crossing lines** = Rearrangements (pieces of DNA moved around).
* **Gaps** = Deletions(missing regions) (HP126 lost over **800 kb of DNA**, Beganovic et al. 2023).
* **Red lines** = Conserved regions (important genes kept).

These changes suggest that HP126:

* **Lost non-essential DNA** → less “extra baggage.”
* **Kept key antibiotic genes** → still makes oxytetracycline.
* **Reorganized DNA** → possibly controls antibiotic genes better.

---
## Interpretation of Genome Analysis

The assemblies showed that **R7 (9.65 Mb, 8,524 genes)** has a larger genome than **HP126 (8.77 Mb, 7,753 genes)**, meaning HP126 lost \~**800 genes** and \~**880 kb DNA**. Polishing improved accuracy, and BUSCO (\~99% complete) confirmed that essential genes were kept.
COG and eggNOG-mapper showed both strains have nearly the same functional categories, including **secondary metabolism (Q: 31 vs. 29 genes)**, while many genes remain in the **unknown group (S: 885 each)**. ACT and MUMmer revealed major **inversions, deletions, and plasmid changes** (HP126 plasmid: 551 kb vs. 292 kb in R7).

This means HP126’s genome is **streamlined and reorganized**, focusing more on **oxytetracycline production**.

---
# Transcriptome Analysis

## RNA-Seq Preprocessing, Alignment, and Counting

I used RNA-Seq to compare gene activity in **mutant** and **wild type**. Reads were checked with *FastQC*, cleaned with *Trimmomatic*, mapped to the polished **R7** genome using *BWA*, and then converted from SAM to BAM. Most read pairs aligned correctly and reads typically mapped to a single place in the genome, which shows good data quality. Counts per gene were obtained with *featureCounts* in paired.

---
## Differential Gene Expression Analysis (DESeq2)

Gene expression differences between **HP126** and **R7** were tested with *DESeq2*. Genes were considered differentially expressed when they showed clear, statistically supported changes in expression. *(See Table 6.1 for the top 20 DEGs.)*


---
## Differences Between HP126 and R7 Samples

To compare gene activity between HP126 and R7, I used three plots:

* **PCA Plot (Figure 4):**
My plot shows all my samples as dots. The most important part is PC1. It explains 95% of all the difference between my samples!
all the HP126  are on one side and all the R7 are on the other side. They are very far apart. This tells me that their gene use is completely different. The big difference shows that something major happened in the HP126 mutant to change how it uses its genes. 
The other line, PC2, only explains 2% of the difference. It means my data is very clean and there were no problems with my experiment.


* **Heatmap Plot (Figure 5):**
A heatmap is another way to see the differences. I made a heatmap for the 50 genes that changed the most.
every row is one gene. Every column is one of my samples. The colors show which genes are (high) or (low).
All the R7 are grouped together on one side, and all the HP126 samples are grouped on the other.
The genes at the top of the picture are high in R7 but low in HP126. The genes at the bottom are the opposite: they are low in R7 but high in HP126. This shows more proof that the two strains are using their genes in very different ways.


* **MA Plot (Figure 6):** 
To find the most important genes in this plot, the blue dots that are very high up (big positive change) or very low down (big negative change). This MA plot shows:
There are many blue dots high above the middle line. These are important genes that are turned ON a lot more in the mutant HP126.
There are also many blue dots far below the middle line. These are important genes that are turned OFF a lot more in the mutant HP126.

This plot is very strong proof that there are real, big differences in how the mutant HP126 uses its genes compared to the wild-type.


---
## Gene Expression Interpretation in HP126

When I checked the DESeq2 results and the annotation table (Table 6.1), I saw that HP126 uses its genes in a very different way from R7.

* **Regulator genes turned on:**

  * *EBONDDJH\_00547* (protein kinase) and *EBONDDJH\_00667* (sigma factor) were more than 12 times higher in HP126. These genes usually control many other genes, so they may help **switch on the OTC pathway**.
  * Beganovic et al. (2023) reported that the OTC gene cluster itself was not mutated. So, HP126 may make more OTC by turning on the pathway **indirectly through regulators**.

* **Metabolism genes up:**

  * *EBONDDJH\_00634* (peptidase) and *EBONDDJH\_04807* (monooxygenase) were also higher in HP126. These genes probably make more precursors, which are needed to build OTC.

* **Unneeded genes down:**

  * Some genes, such as *EBONDDJH\_05225* (unknown function) and *EBONDDJH\_08329* (neutral proteinase), were reduced. They are not directly related to OTC, so lowering them helps save energy.

In short, HP126 did not only change its DNA; it also **changed how it uses its genes**. It turns on genes for regulation and precursors, while turning off less important ones. This matches the results from Beganovic et al. (2023).

---
# Overall Conclusions and Discussion

I wanted to know why HP126 makes much more oxytetracycline (OTC) than R7. My results were very close to Beganovic et al. (2023).

1. **HP126’s DNA is smaller and rearranged.**

   * HP126 lost DNA that was not needed.
   * Some parts of its DNA were flipped, deleted, or moved.
   * This makes the genome “streamlined,” so the bacteria uses less energy.

2. **HP126 uses its genes in a smarter way.**

   * **Regulator genes** are more active, turning on the OTC pathway even though the OTC genes themselves did not change.
   * **Metabolic genes** for making building blocks are higher, giving more material for OTC.
   * **Unimportant genes** are turned down, saving energy.


**HP126 works like an efficient antibiotic factory that removed useless machines, reorganized important ones, and made them run faster. That is why it makes much more oxytetracycline than R7.**






















