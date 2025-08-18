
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


* **R7** has more genes overall (P: 2,171 vs 2,030; D: 1,708 vs 1,560; C: 1,538 vs 1,458).
* **Q (secondary metabolites)** is almost the same (R7 = 31, HP126 = 29), showing both can make antibiotics.
* The key difference is that **HP126 makes more oxytetracycline not by having more Q genes, but likely due to how its genes in transcription (K = 109 vs 109) and unknown functions (S = 885 vs 885)** are regulated.

**antibiotic genes (Q)** → R7: 31, HP126: 29, but HP126 is still the stronger antibiotic producer.

---

## Comparative Genome Analysis (BLASTN and ACT)

I compared the genomes of **R7** (wild-type) and **HP126** (mutant) to see how their DNA is different.

* **BLASTN**: Finds similar regions between two genomes.
* **ACT (Artemis Comparison Tool)**: Shows the similarities and differences as a picture.

---

### 1. Methodology

1. I made a **BLAST database** from the polished R7 genome.
2. I used **blastn** with a strict cutoff (e-value < 1e-10) to compare HP126 against R7.
3. I used **ACT** to visualize the results:

   * **Red lines** = DNA matches in the same direction.
   * **Blue lines** = DNA matches but inverted (opposite direction).
   * **Gaps** = missing regions (deletions).

**Figure F: ACT-Plot**

<img src="https://github.com/user-attachments/assets/b11be396-0a25-4460-99f3-5a1e6cd48c30"
  alt="Figure F: Linear ACT comparison of *S. rimosus* R7 (reference, top) and HP126 (query, bottom). Red lines: forward matches; blue lines: inverted matches."
  width="480"
  style="border:1px solid #ccc;"/>

---

### 2. Interpretation of Genomic Rearrangements

The ACT plot shows that HP126’s DNA has many changes compared to R7:

* **Blue lines** = Inversions (DNA flipped direction).
* **Crossing lines** = Rearrangements (pieces of DNA moved around).
* **Gaps** = Deletions (HP126 lost over **800 kb of DNA**, Beganovic et al. 2023).
* **Red lines** = Conserved regions (important genes kept).

These changes suggest that HP126:

* **Lost non-essential DNA** → less “extra baggage.”
* **Kept key antibiotic genes** → still makes oxytetracycline.
* **Reorganized DNA** → possibly controls antibiotic genes better.

HP126’s genome was **streamlined** by deletions and rearrangements, which likely helped it produce **more oxytetracycline** than R7.

---

## Interpretation of Genome Analysis

The assemblies showed that **R7 (9.65 Mb, 8,524 genes)** has a larger genome than **HP126 (8.77 Mb, 7,753 genes)**, meaning HP126 lost \~**800 genes** and \~**880 kb DNA**. Polishing improved accuracy, and BUSCO (\~99% complete) confirmed that essential genes were kept.
COG and eggNOG-mapper showed both strains have nearly the same functional categories, including **secondary metabolism (Q: 31 vs. 29 genes)**, while many genes remain in the **unknown group (S: 885 each)**. ACT and MUMmer revealed major **inversions, deletions, and plasmid changes** (HP126 plasmid: 551 kb vs. 292 kb in R7).

This means HP126’s genome is **streamlined and reorganized**, focusing more on **oxytetracycline production**.

---

## II. Transcriptome Analysis

### RNA-Seq Preprocessing, Alignment, and Counting

I used RNA-Seq to compare gene activity in **HP126** (mutant) and **R7** (wild type). Reads were checked with *FastQC*, cleaned with *Trimmomatic*, mapped to the polished **R7** genome using *BWA*, and then converted from SAM to BAM. Most read pairs aligned correctly and reads typically mapped to a single place in the genome, which shows good data quality. Counts per gene were obtained with *featureCounts* in paired, and the assignment summaries were used to confirm that the annotation fits the data.

### Differential Gene Expression Analysis (DESeq2)

Gene expression differences between **HP126** and **R7** were tested with *DESeq2*. Genes were considered differentially expressed when they showed clear, statistically supported changes in expression. *(See Table 6.1 for the top 20 DEGs.)*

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
    
---

#  Differences Between HP126 and R7 Samples

To compare gene activity between HP126 and R7, I used three plots:

* **PCA Plot (Figure 4):** This showed HP126 and R7 are very different. All HP126 samples were grouped together, and all R7 samples were grouped together. This means the two strains use their genes in very different ways, and the results are reliable because the replicates matched well.

* **MA Plot (Figure 5):** This showed which genes are more or less active. Genes that were much higher in HP126 are above the center line, and genes lower in HP126 are below it. This means many genes are strongly different between the two strains.

* **Heatmap (Figure 6):** The 50 most different genes showed opposite patterns: genes high in HP126 were low in R7, and genes high in R7 were low in HP126.

These plots prove that HP126 and R7 use their genes very differently. HP126 seems to reprogram its system to make more oxytetracycline (OTC).

---

### Figures

**Figure 4 – PCA Plot** <img src="https://github.com/user-attachments/assets/57385802-83ff-461d-841d-616898190b07" width="480"/>

**Figure 5 – MA Plot** <img src="https://github.com/user-attachments/assets/d3a4b8c7-307a-4598-8ba1-e2f9e5ee8a61" width="480"/>

**Figure 6 – Heatmap of Top 50 DEGs** <img src="https://github.com/user-attachments/assets/f42da8e4-3266-4358-9e9a-be9349353399" width="480"/>

---

## E. Gene Expression Interpretation in HP126

When I checked the DESeq2 results and the annotation table (Table 6.1), I saw that HP126 uses its genes in a very different way from R7.

* **Regulator genes turned on:**

  * *EBONDDJH\_00547* (protein kinase) and *EBONDDJH\_00667* (sigma factor) were more than 12 times higher in HP126. These genes usually control many other genes, so they may help **switch on the OTC pathway**.
  * Beganovic et al. (2023) reported that the OTC gene cluster itself was not mutated. So, HP126 may make more OTC by turning on the pathway **indirectly through regulators**.

* **Metabolism genes up:**

  * *EBONDDJH\_00634* (peptidase) and *EBONDDJH\_04807* (monooxygenase) were also higher in HP126. These genes probably make more precursors like acetyl-CoA and malonyl-CoA, which are needed to build OTC.

* **Unneeded genes down:**

  * Some genes, such as *EBONDDJH\_05225* (unknown function) and *EBONDDJH\_08329* (neutral proteinase), were reduced. They are not directly related to OTC, so lowering them helps save energy.

In short, HP126 did not only change its DNA; it also **changed how it uses its genes**. It turns on genes for regulation and precursors, while turning off less important ones. This matches the results from Beganovic et al. (2023).

---

# III. Overall Conclusions and Discussion

I wanted to know why HP126 makes much more oxytetracycline (OTC) than R7. My results were very close to Beganovic et al. (2023).

1. **HP126’s DNA is smaller and rearranged.**

   * HP126 lost DNA that was not needed.
   * Some parts of its DNA were flipped, deleted, or moved.
   * This makes the genome “streamlined,” so the bacteria uses less energy.

2. **HP126 uses its genes in a smarter way.**

   * **Regulator genes** are more active, turning on the OTC pathway even though the OTC genes themselves did not change.
   * **Metabolic genes** for making building blocks (like acetyl-CoA) are higher, giving more material for OTC.
   * **Unimportant genes** are turned down, saving energy.

3. **HP126 is like an efficient antibiotic factory.**

   * The genome became smaller and focused.
   * The cell spends its resources mostly on OTC production.
   * Less waste, more output.

**Final thought:** HP126 works like a factory that removed useless machines, reorganized important ones, and made them run faster. That is why it makes much more oxytetracycline than R7.

























### 1. Differences Between HP126 and R7 Samples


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
