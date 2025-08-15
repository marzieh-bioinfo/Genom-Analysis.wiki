
# Introduction

I am reanalyzing genomic and transcriptomic data from Streptomyces rimosus wild-type (R7) and its mutant strain (HP126), which produces higher amounts of oxytetracycline. This project is based on the work of Beganovic et al. (2023).
The main goal is to identify and describe genetic and transcriptional changes that could explain why HP126 produces more antibiotic than R7.
From the genomic data, I expect to see major structural differences in HP126’s genome compared to R7. From the transcriptomic data, I expect higher expression of genes linked to oxytetracycline biosynthesis and to the production of its precursor molecules.


# Genome Analysis

## A. Short Reads (Illumina)

I used FastQC to check the quality of the raw Illumina paired-end reads for HP126 (SRR24413065) and R7 (SRR24413071). The forward reads looked good overall, but the reverse reads had a noticeable drop in quality towards the end.  *Per base sequence quality* check failed for the reverse reads. The GC content for all samples was between 71–72% (Table 1).

**Table 1. FastQC summary for raw Illumina reads**

| Strain | Filename                | Read Type | Total Sequences | %GC | Per base seq. quality |
| ------ | ----------------------- | --------- | --------------- | --- | --------------------- |
| HP126  | SRR24413065\_1.fastq.gz | Forward   | 1,183,170       | 71% | Pass                  |
| HP126  | SRR24413065\_2.fastq.gz | Reverse   | 1,183,170       | 72% | **Fail**              |
| R7     | SRR24413071\_1.fastq.gz | Forward   | 1,433,028       | 71% | Pass                  |
| R7     | SRR24413071\_2.fastq.gz | Reverse   | 1,433,028       | 72% | **Fail**              |



**Figure 1: FastQC Plot**

* **Panel A:** HP126 Reverse (SRR24413065_2) - Illustrating quality drop.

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

*Interpretation: The quality check showed that the forward reads were fine, but the reverse reads needed trimming because of low quality. Trimming them helps make the data more reliable for later steps like genome polishing.*

<img src="https://github.com/user-attachments/assets/78234438-4ad5-44c5-ad8c-0ada8e03cd66"
     alt="Per Base Quality Score"
     width="480"
     style="border:1px solid #ccc;"/>

## B. Long Reads (Nanopore)

I checked the Nanopore long reads for HP126 and R7. The read quality was noticeably lower at the ends. I didn’t trim the reads, based on advice from the TA and following the same approach as Beganovic et al. (2023), who also used untrimmed reads and polished the genome later. I used Illumina data for the polishing step.


## De Novo Genome Assembly using Nanopore Long Reads

### 1. Assembly

I used the Nanopore long reads to assemble the genomes of HP126 and R7 without using a reference genome, using the Flye assembler. 

### 2. Assembly of *S. rimosus* HP126

The Flye assembly of HP126 gave 4 contigs with a total length of about 8.77 million bp (Table 2.1).
The largest one, contig_1 (6.99 Mb), is the N50 because it alone covers more than half of the genome. A higher N50 means better assembly quality.

Based on its size (550,785 bp) and high coverage (340×), and matching the plasmid size in Beganovic et al. (2023), we can say contig_3 is the plasmid.


**Table 2.1: Flye Assembly Summary for *S. rimosus* HP126**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_1 | 6991808     | 168      | N     | N      | 1     |
| contig_4 | 1053786     | 167      | N     | N      | 1     |
| contig_3 | 550785      | 340      | N     | Y      | 2     |
| contig_2 | 170366      | 244      | N     | N      | 1     |

### 3. Assembly of *S. rimosus* R7

The R7 assembly gave 2 contigs with a total length of about 9.65 million bp. The largest one, contig_3 (9.36 Mb), is the N50. The average coverage was around 232×.
Our results match Beganovic et al. (2023): contig_1 (about 292,000 bp, 377× coverage) is the plasmid (Table 2.2).

**Table 2.2: Flye Assembly Summary for *S. rimosus* R7**
| seq_name | length (bp) | cov. (×) | circ. | repeat | mult. |
| :------- | :---------- | :------- | :---- | :----- | :---- |
| contig_3 | 9355310     | 227      | N     | N      | 1     |
| contig_1 | 292402      | 377      | N     | N      | 2     |


The bubble chart helps show these differences clearly, especially the contig sizes and coverage levels between the wild-type and the hyper-producer.

<img src="https://github.com/user-attachments/assets/04c01921-6152-4c02-a710-4594d2fabd49"
     width="480"
     style="border:1px solid #ccc;"/>



## Genome Assembly Polishing (Pilon)

After assembling the genomes of HP126 and R7 using **Nanopore long reads** with Flye, I applied the **Pilon** tool with **Illumina short reads** to correct sequencing errors and improve base-level accuracy.  
Long reads were used to build the genome structure, and short reads were used to fix small base mistakes such as SNPs (single base changes), small insertions, and small deletions.  

---

### HP126 Strain

- **Polishing:** Pilon made **5,040 total corrections**, including **4,975 small insertions**, **53 SNPs**, and **12 small deletions**.  
- **Assembly:** Contig count stayed at 4, showing that polishing did not change the genome structure.  
- **Pattern:** Most corrections were **small insertions**, followed by SNPs and small deletions.  

**Table 3.1. Pilon Polishing Summary – HP126**

| Correction Type  | Count |
|------------------|-------|
| SNPs             | 53    |
| Small Insertions | 4,975 |
| Small Deletions  | 12    |
| **Total**        | **5,040** |
| Contigs Post-Pilon | 4     |

---

### R7 Strain

- **Polishing:** Pilon made **5,975 total corrections**, including **5,892 small insertions**, **66 SNPs**, and **17 small deletions**.  
- **Assembly:** Contig count stayed at 2, meaning the overall genome structure was unchanged.  
- **Pattern:** Most corrections were **small insertions**, then SNPs, then small deletions.

**Table 3.2. Pilon Polishing Summary – R7**

| Correction Type  | Count |
|------------------|-------|
| SNPs             | 66    |
| Small Insertions | 5,892 |
| Small Deletions  | 17    |
| **Total**        | **5,975** |
| Contigs Post-Pilon | 2     |

---

Pilon polishing improved the accuracy of both assemblies by fixing thousands of small errors.  
In both strains, **small insertions** were the most common type of correction, followed by SNPs and small deletions.  
R7 had slightly more corrections than HP126 (**5,975 vs. 5,040**), suggesting it had more base-level differences to fix.  
Since the number of contigs did not change for either strain, the polishing improved the quality without altering the genome structure.


## Evaluation of Polished Genome Assemblies

After polishing the HP126 and R7 genomes with **Pilon** using Illumina short reads, I evaluated their quality with three tools:

- **QUAST** – assembly statistics  
- **BUSCO** – gene completeness  
- **MUMmer** – structural comparison against the reference genome

---

### 1. QUAST 

**Table 4.1. QUAST Metrics**

| Metric                   | HP126         | R7           |
|--------------------------|--------------|--------------|
| Genome size (Mb)         | 8.77         | 9.65         |
| Contigs                  | 4            | 2            |
| Largest contig (Mb)      | 6.99         | 9.36         |
| Reference coverage (%)   | 90.95        | 99.93        |
| Mismatches / 100 kb      | 1.97         | 0.20         |
| Indels / 100 kb          | 4.34         | 1.78         |

 
- R7 is larger and more contiguous (fewer contigs, bigger N50) than HP126.  
- R7 covers almost all of the reference genome (~99.9%).  
- HP126 has lower coverage (~91%), likely due to structural changes.  
- Both have low error rates, but R7’s are even lower.

---

### 2. BUSCO 

**Table 4.2. BUSCO Completeness**

| Strain | Complete (S/D)       | Fragmented | Missing |
|--------|----------------------|------------|---------|
| HP126  | 99.2% (96.0% / 3.2%) | 0.8%       | 0.0%    |
| R7     | 99.2% (95.2% / 4.0%) | 0.8%       | 0.0%    |

 
- Both genomes are almost completely intact in terms of core genes.  
- Very few fragmented genes (<1%) and no missing genes in either assembly.  
- HP126’s structural differences do not reduce core gene completeness.

---

### 3. MUMmer 

I used **MUMmer** to align both assemblies to the reference genome.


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



| Comparison            | Result |
|-----------------------|--------|
| **R7 vs. reference**  | Alignment almost perfect and straight – genome structure matches the wild type, only small differences. |
| **HP126 vs. reference** | Alignment broken with many inversions, rearrangements, and deletions – major structural changes compared to wild type. |

 
- R7’s structure is almost identical to the reference, supporting the high contiguity and coverage seen in QUAST.  
- HP126 shows large rearrangements, which explains its lower reference coverage in QUAST, even though BUSCO shows high completeness.

---

### 4. Overall Quality

- **QUAST** → R7 has better contiguity, higher reference coverage, and fewer errors.  
- **BUSCO** → Both have ~99% of expected core genes.  
- **MUMmer** → Confirms R7 is structurally intact, while HP126 has major structural changes described by Beganovic et al. (2023).  

**Conclusion:**  
Both assemblies are high quality and ready for further analysis.  
R7 is closer to the original wild-type genome, while HP126 contains expected genome rearrangements.


## Genome Annotation 

Genome annotation is the process of finding genes in the DNA and predicting what they do.  
In my project, I used it to compare the **wild-type strain (R7)** with the **mutant strain (HP126)** to understand why HP126 produces more oxytetracycline.

I used two tools:

1. **Prokka** – to find the structural parts of the genome (genes, tRNAs, rRNAs, etc.).
2. **eggNOG-mapper** – to predict the functions of these genes and group them into **COG categories**.

---

### 1. Structural Genome Annotation (Prokka)

I used **Prokka** to find the main features of each genome.

- **R7** has a larger genome and more genes than **HP126**.  
- It also has more protein-coding genes, so it can make a wider variety of proteins.  
- Both strains have the same number of rRNA and tmRNA genes.  
- **R7** has a few more tRNA genes than **HP126**.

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
 
HP126’s smaller genome and fewer protein-coding genes may mean it has lost some non-essential genes.  
This could help it focus more on making oxytetracycline instead of performing a wider range of functions.

---

### 2. Functional Genome Annotation (eggNOG-mapper)

Next, I used **eggNOG-mapper** to link genes to known functions.

- R7 has more annotated genes than HP126.
- Both strains still have almost the same biological abilities (GO).

**Table 5.2: eggNOG-mapper Summary**

| Feature         | HP126  | R7     | What it means                              |
|-----------------|--------|--------|--------------------------------------------|
| Annotated Genes | 7,366  | 8,077  | Genes with known functions                 |
| Seed Orthologs  | 7,373  | 8,086  | Genes similar to those in other species    |
| DB Matches      | 20,085 | 21,538 | Total matches in databases                 |
| Unique GO Terms | 548    | 558    | Different types of biological functions    |

---

### 3. COG Functional Categories

I compared the distribution of genes in selected COG (Clusters of Orthologous Groups) functional categories between **R7** and **HP126**.

- **R7** has more genes in most categories because it has a larger genome.
- **HP126** retains most important functional categories despite having fewer total genes.
- Both strains have similar counts in **Q** (secondary metabolites), meaning both can produce antibiotics, but HP126 might be optimized for oxytetracycline production.
- The high number in **S** (unknown function) shows that many genes have roles we still don’t know.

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

**Chart: COG Functional Categories – R7 vs HP126**

<img src="https://github.com/user-attachments/assets/99300ded-7eea-41ae-b5a1-d80af24fbd74"
     width="480"
     style="border:1px solid #ccc;"/>














### 3. COG Functional Categories

- Both strains have a similar COG pattern.
- R7 usually has more genes in each category because it has a larger genome.

**Table 5.3: Selected COG Categories**

| COG | Description                                           | R7    | HP126 |
|-----|-------------------------------------------------------|-------|-------|
| P   | Inorganic ion transport and metabolism                | 2,171 | 2,030 |
| D   | Cell cycle control, division, chromosome partitioning | 1,708 | 1,560 |
| C   | Energy production and conversion                      | 1,538 | 1,458 |
| S   | Function unknown                                      | 885   | 885   |
| K   | Transcription                                         | 109   | 109   |
| V   | Defense mechanisms                                    | 48    | 46    |
| Q   | Secondary metabolites (e.g., antibiotic production)   | 31    | 29    |
 
- HP126 has fewer genes overall but keeps most of the important ones.  
- The similar counts in **Q (secondary metabolites)** show that both can make antibiotics, but HP126 might be optimized for oxytetracycline production.  
- Many genes are in **S (unknown function)**, meaning their roles are still unknown.

---

### E.4. Key Points from My Analysis

- **R7** → Bigger genome, more genes, slightly more variety in functions.  
- **HP126** → Smaller genome, fewer genes, but still able to perform almost all major functions.  
- Gene differences might explain why HP126 is more specialized for antibiotic production.  
- Both strains share a very similar functional profile despite size differences.


























## E. Genome Annotation and FunctionalInsights

Genome annotation turns raw DNA sequences into meaningful information by identifying genes and predicting their functions. It helps compare strains like the wild-type R7 and mutant HP126 by showing differences in gene content and function. Annotation reveals which genes are shared or unique, helping explain traits like increased antibiotic production in HP126. This provides a foundation to study the special abilities of each strain, especially genes involved in making oxytetracycline.

After assembling and polishing the genomes of strains HP126 and R7, I annotated them to find genes and predict their functions. I used Prokka to identify structural parts of the genome and eggNOG-mapper to predict what the genes do and group them into COG categories.

### E.1. Structural Genome Annotation (Prokka)

Using Prokka, I found important parts of the genomes. The wild-type R7 strain has a bigger genome (9.65 Mb) with more genes (8,524 total and 8,408 protein-coding) than the hyper-producing HP126 strain (8.77 Mb genome, 7,753 total genes, 7,641 protein-coding(CDS)).
Both strains have the same number of rRNA genes (21) and tmRNA genes (1), but R7 has a few more tRNA genes (94 compared to 90).
These results (Table 5.1) fit with HP126’s smaller genome.
So, these differences in gene numbers and genome size help explain the biological differences between the two strains.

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

I found that R7 has more known genes than HP126. But both strains have almost the same important functions. So even though HP126 has fewer genes, it still does most of the important jobs the bacteria need.

I checked the eggNOG documentation and learned that Gene Ontology (GO) terms are labels that explain what genes do in the cell, like making proteins or breaking down food. By comparing GO terms, I saw that both strains can do similar important jobs, even though they have different numbers of genes.

**Table 5.2: eggNOG-mapper**

| Feature          | HP126  | R7     | What it shows                          |
|------------------|--------|--------|--------------------------------------|
| Annotated Genes  | 7,366  | 8,077  | Number of genes with known functions |
| Seed Orthologs   | 7,373  | 8,086  | Genes with close relatives in other species |
| DB Matches       | 20,085 | 21,538 | Total matches found in gene databases |
| Unique GO Terms  | 548    | 558    | Different types of gene functions found |


### E.3. Distribution of COG Functional Categories

The way genes are spread across different COG categories (Table 5.3) shows what functions the strains have. Both HP126 and R7 have similar patterns, with the biggest groups being 'P' (Inorganic ion transport), 'D' (Cell cycle control), and 'C' (Energy production).

Because R7 has a bigger genome, it usually has more genes in each group. Some important points:

[Q] Secondary metabolites: R7 has 31 genes, HP126 has 29. HP126 might be focusing more on making oxytetracycline and lost some other less important genes.

[V] Defense: R7 has 48 genes, HP126 has 46.

[K] Transcription: Both have 109 genes. This part works the same in both.

[S] Unknown function: Both have 885 genes that we don’t know what they do yet.

Overall, HP126 has a smaller and more focused genome compared to R7. This might be because it lost some genes that are not important for making antibiotics, which helps it concentrate on producing more oxytetracycline. So, the gene loss could be one reason HP126 makes more antibiotic, but more studies are needed to confirm this.

Also, many genes have unknown functions [S], which means there is still a lot to learn about S. rimosus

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

## F. Comparative Genome Analysis (BLASTN and ACT)

I used BLASTN to compare the DNA sequences of the whole genomes from R7 and HP126. BLASTN finds matching regions and differences between the two genomes by aligning their sequences.

Then, I used the Artemis Comparison Tool (ACT) to visualize these alignments. ACT shows the similarities and differences graphically, helping me see where big changes.

This approach helped me understand the detailed genomic differences between the wild-type and mutant strains.


### F.1. Methodology

I used the polished HP126 genome as the input and made a BLAST database from the polished R7 genome. Using blastn with a strict e-value cutoff (< 1e-10), I identified regions where the DNA sequences matched closely.

Then, I visualized these results using ACT, creating a linear comparison plot (Figure F). The top track shows the HP126 genome (input), and the bottom track shows the R7 genome (reference database).

**Red lines** connect parts that match in the same direction.

**Blue lines** show parts where the HP126 sequence is inverted (in the opposite direction) compared to R7.

**Figure F: ACT-Plot**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
     alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
     width="480"
     style="border:1px solid #ccc;"/>



### F.2. Interpretation of Major Genomic Rearrangements

The ACT plot that compares the genomes of HP126 and R7 shows that their DNA is very different. The **blue lines** mean some parts of the DNA in HP126 are inverted compared to R7. This can change how the genes work by putting them in new places. There are also lots of **crossing lines**, which means **pieces of DNA moved around**—this is called rearrangement. The article by Beganovic et al. (2023) says that big parts of the genome, changed places in HP126. Some **parts are missing** in HP126, which show up as **gaps** in the plot. These are called **deletions**, and the paper says HP126 lost over 800 kb of DNA (page 5). This might help the cell by removing DNA it doesn’t need. Even though there are many changes, some **red lines** show that parts of the DNA are still the same—these are probably very important genes.

Overall, the plot matches what the article says: HP126 changed its DNA a lot to become better at making the antibiotic **oxytetracycline**. These changes may have helped HP126 to:

* **Make more antibiotic**
* **Lose useless genes**
* **Control its genes better**

## G. Summary of Genome Analysis and Its Meaning

In this project, I compared the genomes of S. rimosus R7 (the original strain) and HP126 (the high antibiotic producer) to see why HP126 is better at making oxytetracycline. The results match what Beganovic et al. (2023) found.

### 1. Major Genome Changes in HP126
HP126’s genome is **smaller** and **more rearranged** than R7’s. We saw:
- **Inversions and translocations:** Parts of the R7 chromosome were flipped or moved to new places in HP126.
- **Deletions:** Some regions from R7 are missing in HP126.
- **Plasmid changes:** The HP126 plasmid looks different and may have picked up or lost DNA.

These changes likely happened during the mutation process that created HP126.

### 2. How These Changes Affect Function

The Flye assembly showed that HP126’s genome is ~880 kb smaller than R7’s (Tables 2.1–2.2), meaning large deletions happened. MUMmer and ACT (Figures D.1B and F) revealed major inversions and rearrangements in the chromosome. The plasmid also changed — HP126’s plasmid (contig_3) is much bigger than R7’s, suggesting DNA gain or loss. From Prokka (Table 5.1), HP126 has ~800 fewer genes, mostly in non-essential functions. But BUSCO (Table 4.2) showed core genes are still complete. COG analysis (Table 5.3) suggests HP126 may be more focused on making oxytetracycline. Together, these results prove that HP126 went through major genome changes to become a better antibiotic producer.
These findings are consistent with Beganovic et al. (2023), who also reported large genome rearrangements, deletions, and plasmid restructuring in HP126.

## II. Transcriptome Analysis

### A. RNA-Seq Preprocessing, Alignment, and Counting

To understand why HP126 produces more oxytetracycline than R7, I analyzed how active the genes are in both strains using RNA-Seq data. The RNA-Seq workflow included several steps: checking the quality of the raw reads, cleaning them, aligning them to the reference genome, and counting how many reads map to each gene.

1. **Quality Control:**  
   First, I used FastQC to check the quality of the raw RNA-Seq reads. This helped me spot problems like low-quality bases at the ends.
To fix those issues, I used Trimmomatic, which trimmed away the bad-quality parts. This made the data cleaner for the next steps.

2. **Read Alignment:**  
   Next, I used BWA to align the cleaned reads to the polished R7 reference genome, since R7 was used as the standard for comparison.
After aligning the reads, I sorted the output files for counting.

3. **Mapping Results:**  
   - On average, **92.82%** of read pairs were properly aligned.  
   - **96.54%** of individual reads were uniquely mapped.
This shows that the data was of good quality and well-prepared.

4. **Gene Counting:**  
   I used featureCounts to count how many reads were assigned to each gene, based on the annotated R7 genome.  
   - I made sure to include only paired reads.  
   - On average, about 42.31% of the uniquely mapped reads were successfully assigned to coding sequences (CDS).

The output from this step is a count table, showing how many reads matched each gene. This data was then used in the next step — differential gene expression analysis — to compare which genes are more or less active in HP126 compared to R7.


### B. Differential Gene Expression Analysis (DESeq2)

To find out which genes were different between HP126 and R7, I used **DESeq2**. I followed standard practice and considered a gene **differentially expressed** if the **adjusted p-value was below 0.05** and the **log₂ fold change was greater than +1 or less than –1**. This means the gene was not only statistically different, but also had a meaningful change in expression — at least **2 times higher or lower**.
After running DESeq2, I filtered the results using these criteria and found:

* **816 genes were upregulated** in HP126 (more active)
* **425 genes were downregulated** in HP126 (less active)
  These numbers came directly from the DESeq2 result table after filtering based on padj and log₂FC.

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

**Note:** Only about **42.31%** of the mapped reads could be assigned to known genes. This means some genes might not be included, but the analysis still showed strong and clear differences.

---

### D.1. Differences Between HP126 and R7 Samples


Absolutely! Here’s a **short but comprehensive student-style summary**, where each plot is explained briefly and in equal length:

---

### 🔎 Summary of Expression Differences Between HP126 and R7

To explore gene expression differences between HP126 and R7, I used three main visualizations:

* **PCA Plot**(Figure 4): This showed a clear separation between the two strains. All HP126 samples clustered together, and all R7 samples clustered separately. This means gene expression is very different between them, and the replicates are consistent.

* **MA Plot**(Figure 5): This showed which genes were up or downregulated. Genes with large positive or negative log₂ fold change appeared above or below the center line, showing that many genes had strong expression differences in HP126.

* **Heatmap**(Figure 6): The top 50 differentially expressed genes showed opposite patterns between the strains. Genes that were highly expressed in HP126 were low in R7, and vice versa, clearly visualizing the expression shift.

Together, these plots confirm that HP126 and R7 have very different gene expression profiles, supporting the idea that HP126 has reprogrammed itself to produce more oxytetracycline.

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


## E. Gene Expression Interpretation in HP126

After checking the DESeq2 results and looking at the annotation table (Table 6.1), I noticed that HP126 uses its genes very differently from R7. For example, the genes **EBONDDJH\_00547** (a protein kinase) and **EBONDDJH\_00667** (a sigma factor) were **much more active** — over 12 times higher. Since these types of genes usually help turn other genes on, it’s possible that they are helping **activate the oxytetracycline (OTC) production pathway**. The article by **Beganovic et al. (2023)** says that there were **no mutations in the OTC gene cluster**, so I think HP126 might be turning the pathway on **indirectly through regulation**.

Other genes like **EBONDDJH\_00634** (a peptidase) and **EBONDDJH\_04807** (a monooxygenase) were also upregulated. Based on their names and functions, they probably help produce **precursors like acetyl-CoA and malonyl-CoA**, which are needed to build OTC. This supports the idea that HP126 has **adjusted its metabolism** to focus more on antibiotic production.

At the same time, some genes were clearly **downregulated**, like **EBONDDJH\_05225** (unknown function) and **EBONDDJH\_08329** (a neutral proteinase). Since they are not directly involved in making antibiotics, the cell may have reduced their activity to **save energy**.

Overall, this shows that HP126 didn’t just change its genome — it also **changed how it uses its genes** to produce more oxytetracycline. These results match well with the findings in **Beganovic et al. (2023)**.


## III. Overall Conclusions and Discussion

I studied why the HP126 bacteria makes much more oxytetracycline (OTC) antibiotic than the normal R7 bacteria. My results are very similar to the Beganovic paper.

**1. HP126’s DNA is smaller and mixed up.**

* The genome of HP126 is smaller because it lost extra DNA it did not need.
* Its DNA is also changed a lot—some parts are flipped, moved, or deleted. The paper called this “streamlined” and “unstable.”
* This helps HP126 work better because it does not waste energy on useless DNA.

**2. HP126 uses its genes differently to make more OTC.**

* **Control genes are more active:** Some genes that control other genes (like bosses) work harder in HP126. The paper said the OTC-making genes themselves are not changed but are turned on more. My results show these control genes help turn them on.
* **More materials for OTC:** Genes that make the building blocks for OTC (like acetyl-CoA) are more active. HP126 has more supplies ready.
* **Less energy waste:** Genes not needed for OTC are turned down. HP126 saves energy and focuses on making the antibiotic.

**3. HP126 is like a small, efficient OTC factory.**
HP126 is good at making OTC because:

* Its DNA got smaller and changed (no extra junk).
* It uses its genes smarter—turning up the important ones and turning down the others.
  The paper was right: HP126 is not just a small change. It is a bacteria that changed a lot to make more OTC.

**Final idea:** HP126 is like a factory that removed useless machines, moved important machines, and made them work faster. That is why it makes so much antibiotic!
