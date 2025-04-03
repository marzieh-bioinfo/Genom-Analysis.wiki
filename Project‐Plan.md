---
### Project Plan for Paper II: Systems Biology of Industrial Oxytetracycline Production in *Streptomyces rimosus*


#### Overview
- **Title**: Re-analysis of genomic and transcriptomic mechanisms driving oxytetracycline hyperproduction in *Streptomyces rimosus*.
- **Goal**: Reproduce and extend the analyses from Beganovic et al. (2023) to uncover how mutations and gene expression changes in a hyperproducer strain (HP126) differ from the wild-type (R7), focusing on genome assembly, differential expression, and synteny.
- **Data Types**:
  - **Nanopore long reads**: De novo assembly of HP126 and R7 genomes.
  - **Illumina short reads**: Polishing assemblies and SNP detection.
  - **RNA-Seq reads**: Differential expression between HP126 and R7 under specific conditions (mannitol vs. starch media).
- **Source**: Sequence Read Archive (SRA) via BioProjects PRJNA756560 (R7) and PRJNA853543 (HP126). The raw data is stored on UPPMAX at `/proj/uppmax2025-3-3/Genome_Analysis/Paper_II/DNAorRNA_folder/`. These files are large, so soft links will be created to individual files (e.g., `SRR123456.fastq.gz`) rather than copying them to `/home/`, which has a 32GB limit.
- **Duration**: 50 days (March 28th – May 28th, 2025), aligned with course checkpoints (Appendix III).

#### Project Structure
- **GitHub Repository**: `Genom-Analysis` (public, created by April 1st)
  - `analyses/` – Subdirectories for each step (e.g., `01_assembly/`, `02_polishing/`).
  - `code/` – Scripts (e.g., `01_assembly.sh`).
  - `data/` – Subfolders for metadata (`sample_information.csv`) and soft links to raw/trimmed files.
  - `results/` – Outputs (e.g., `assembly.fasta`, `counts.txt`).
  - Wiki – Project plan, methods, results, and daily log.


#### Tools and Algorithms (Based on Appendix I)
- **Assembly**: Flye (Nanopore), Pilon (polishing with Illumina).
- **Quality Control**: FastQC, Trimmomatic.
- **Annotation**: Prokka.
- **Mapping**: BWA or HISAT2.
- **Expression**: HTSeq (read counting), DESeq2 (differential expression).
- **Synteny**: MUMmer, ACT (Artemis Comparison Tool for visualizing BLAST comparisons).
- **Extras**: eggNOG-mapper (functional annotation), BCFtools (SNPs).



#### Time Frame and Checkpoints
- **Start**: March 28th, 2025 (compulsory seminar).
- **End**: May 28th, 2025 (presentations).
- Key deadlines from Appendix III:
  - April 1st: GitHub setup (compulsory).
  - April 3rd: Project plan submission (reservation: `uppmax2025-3-3_1`).
  - April 10th: Genome assembly (compulsory).
  - April 25th: Annotation (compulsory).
  - May 9th: RNA mapping (compulsory).
  - May 23rd: Wiki finalized, GitHub link shared.
  - May 27th: Slides uploaded to Studium.
  - May 28th: 10-min presentation.

---

### Detailed 50-Day Plan

#### **Days 1–4 (March 28th – March 31st): Setup and Planning**
- **Tasks**:
  - **Paper Review**: Study Beganovic et al. (2023) to understand methods and hypotheses related to oxytetracycline hyperproduction.
  - **Define Aims**: Identify mutations and expression changes in HP126 vs. R7 that enhance oxytetracycline production.
  - **Data Prep**:
    - **Explore SRA**: Visit http://www.ncbi.nlm.nih.gov/sra and search for BioProjects PRJNA756560 (R7) and PRJNA853543 (HP126). Review each entry for sequencing details (e.g., Nanopore, Illumina paired-end).
    - **Check All Runs**: Navigate to “Study” > “All Runs” to list all related datasets (e.g., SRR accessions for DNA and RNA-Seq).
    - **Download Metadata**: From the “Select” table, download `SraRunTable.txt` under “Download” > “Metadata.” Transfer to UPPMAX:
      ```bash
      scp your_local_machine:SraRunTable.txt marziehhhh@rackham.uppmax.uu.se:/home/marziehhhh/Genom-Analysis/data/metadata/
      ```
    - **Link Raw Data**: Create soft links to raw files on UPPMAX:
      ```bash
      mkdir -p /home/marziehhhh/Genom-Analysis/data/raw_data
      ln -s /proj/uppmax2025-3-3/Genome_Analysis/Paper_II/DNA/SRR*.fastq.gz /home/marziehhhh/Genom-Analysis/data/raw_data/
      ln -s /proj/uppmax2025-3-3/Genome_Analysis/Paper_II/RNA/SRR*.fq.gz /home/marziehhhh/Genom-Analysis/data/raw_data/
      ```
      Verify links:
      ```bash
      ls -l /home/marziehhhh/Genom-Analysis/data/raw_data/
      ```
  - **GitHub**:
    - Create repo: `https://github.com/marziehhhh/Genom-Analysis`.
    - Clone to UPPMAX:
      ```bash
      git clone https://github.com/marziehhhh/Genom-Analysis.git
      cd Genom-Analysis
      ```
    - Initialize with README.md and folder structure (`analyses/`, `code/`, `data/`, `results/`).
  - **Plan**: Draft workflow (Nanopore assembly → polishing → annotation → RNA-Seq → synteny) and document in Wiki.
- **Outcome**:
  - Repo ready by April 1st (compulsory).
  - Project plan draft, including data links and metadata, ready for April 3rd submission.
  - Initial Wiki entry with SRA exploration notes.


#### **Days 5–9 (April 1st – April 5th): Genome Assembly**
- **Tasks**:
  - **Link Data**: Already linked in Days 1–4.
  - **Quality Check**: Use FastQC (Appendix I):
    ```bash
    module load FastQC
    fastqc data/raw_data/SRR*.fastq.gz -o results/fastqc
    ```
  - **Assembly with Flye** (Appendix I, ~2h per strain, 2 cores):
    ```bash
    module load Flye
    flye --nano-raw data/raw_data/SRR_HP126.fastq.gz --genome-size 9m --out-dir analyses/01_assembly/flye_HP126 --threads 2
    flye --nano-raw data/raw_data/SRR_R7.fastq.gz --genome-size 9m --out-dir analyses/01_assembly/flye_R7 --threads 2
    ```
  - **Submit as Batch Job** (April 3rd reservation):
    ```bash
    sbatch -A uppmax2025-3-3 -M snowy -p core -n 2 -t 04:00:00 --reservation=uppmax2025-3-3_1 code/01_assembly.sh
    ```
- **Outcome**:
  - Draft assemblies (`flye_HP126/assembly.fasta`, `flye_R7/assembly.fasta`) by April 7th (checkpoint).
  - Stats (contigs, N50) in Wiki.


#### **Days 10–14 (April 6th – April 10th): Polishing**
- **Tasks**:
  - **Preprocess Illumina Reads**:
    - Trimmomatic (~15 min/sample, 2 cores):
      ```bash
      module load Trimmomatic
      java -jar $TRIMMOMATIC_HOME/trimmomatic-0.39.jar PE -threads 2 data/raw_data/SRR_HP126_R1.fq.gz data/raw_data/SRR_HP126_R2.fq.gz data/trimmed_data/HP126_R1_paired.fq.gz data/trimmed_data/HP126_R1_unpaired.fq.gz data/trimmed_data/HP126_R2_paired.fq.gz data/trimmed_data/HP126_R2_unpaired.fq.gz ILLUMINACLIP:adapters.fa:2:30:10
      ```
    - Post-QC with FastQC:
      ```bash
      fastqc data/trimmed_data/HP126_*.fq.gz -o results/fastqc
      ```
  - **Polish with Pilon** (~5 min, 2 cores):
    ```bash
    module load bwa samtools Pilon
    bwa index analyses/01_assembly/flye_HP126/assembly.fasta
    bwa mem -t 2 analyses/01_assembly/flye_HP126/assembly.fasta data/trimmed_data/HP126_R1_paired.fq.gz data/trimmed_data/HP126_R2_paired.fq.gz | samtools sort -o analyses/02_polishing/HP126.sorted.bam
    java -Xmx16G -jar $PILON_HOME/pilon-1.23.jar --genome analyses/01_assembly/flye_HP126/assembly.fasta --frags analyses/02_polishing/HP126.sorted.bam --output analyses/02_polishing/polished_HP126
    ```
  - **Repeat for R7**.
- **Outcome**:
  - Polished genomes (`polished_HP126.fasta`, `polished_R7.fasta`) by April 10th (compulsory checkpoint).
  - Mapping stats in Wiki.

#### **Days 15–18 (April 11th – April 14th): Assembly Evaluation**
- **Tasks**:
  - **QUAST** (<1 min, 2 cores):
    ```bash
    module load quast
    quast.py analyses/02_polishing/polished_HP126.fasta analyses/02_polishing/polished_R7.fasta -o results/quast
    ```
  - **BUSCO** (time varies, 2 cores):
    ```bash
    module load BUSCO
    run_busco -i analyses/02_polishing/polished_HP126.fasta -o results/busco_HP126 -m genome -l actinobacteria_odb10 -c 2
    ```
- **Outcome**:
  - Quality metrics (e.g., N50, completeness) in Wiki.

#### **Days 19–22 (April 15th – April 18th): Annotation**
- **Tasks**:
  - **Prokka** (<10 min, 2 cores):
    ```bash
    module load prokka
    prokka analyses/02_polishing/polished_HP126.fasta --outdir analyses/03_annotation/prokka_HP126 --prefix HP126 --genus Streptomyces --species rimosus --cpus 2
    ```
  - **Repeat for R7**.
- **Outcome**:
  - Annotated genomes (`HP126.gff`, `R7.gff`) by April 25th (compulsory).
  - Gene counts in Wiki.

#### **Days 23–27 (April 19th – April 23rd): RNA-Seq Preprocessing**
- **Tasks**:
  - **FastQC** (~15 min, 2 cores):
    ```bash
    fastqc data/raw_data/SRR_RNA_HP126_*.fq.gz -o results/fastqc_rna
    ```
  - **Trimmomatic** (~15 min/sample, 2 cores):
    ```bash
    java -jar $TRIMMOMATIC_HOME/trimmomatic-0.39.jar PE -threads 2 data/raw_data/SRR_RNA_HP126_R1.fq.gz data/raw_data/SRR_RNA_HP126_R2.fq.gz data/trimmed_data/RNA_HP126_R1_paired.fq.gz data/trimmed_data/RNA_HP126_R1_unpaired.fq.gz data/trimmed_data/RNA_HP126_R2_paired.fq.gz data/trimmed_data/RNA_HP126_R2_unpaired.fq.gz ILLUMINACLIP:adapters.fa:2:30:10
    ```
  - **Post-QC**: Re-run FastQC on trimmed files.
- **Outcome**:
  - Trimmed RNA-Seq data (`RNA_HP126_R1_paired.fq.gz`, etc.) by May 2nd (checkpoint).


#### **Days 28–32 (April 24th – April 28th): RNA-Seq Mapping**
- **Tasks**:
  - **HISAT2** (~15 min/sample, 2 cores):
    ```bash
    module load HISAT2 samtools
    hisat2-build analyses/02_polishing/polished_HP126.fasta analyses/04_mapping/HP126_index
    hisat2 -x analyses/04_mapping/HP126_index -1 data/trimmed_data/RNA_HP126_R1_paired.fq.gz -2 data/trimmed_data/RNA_HP126_R2_paired.fq.gz -S analyses/04_mapping/HP126.sam -p 2
    samtools sort analyses/04_mapping/HP126.sam -o analyses/04_mapping/HP126.sorted.bam
    samtools index analyses/04_mapping/HP126.sorted.bam
    ```
 - **Repeat for R7**.
- **Outcome**:
  - BAM files (`HP126.sorted.bam`, `R7.sorted.bam`) by May 9th (compulsory).

#### **Days 33–37 (April 29th – May 3rd): Differential Expression**
- **Tasks**:
  - **HTSeq** (~30 min/sample, 2 cores):
    ```bash
    module load HTSeq
    htseq-count -f bam -r pos -s no -t CDS -i gene_id analyses/04_mapping/HP126.sorted.bam analyses/03_annotation/prokka_HP126/HP126.gff > analyses/05_expression/HP126_counts.txt
    htseq-count -f bam -r pos -s no -t CDS -i gene_id analyses/04_mapping/R7.sorted.bam analyses/03_annotation/prokka_HP126/HP126.gff > analyses/05_expression/R7_counts.txt
    ```
    - Note: BAM files must be position-sorted (done in previous step), and `.gff` must exclude nucleotide sequences (Prokka output is compatible).
  - **DESeq2** (few minutes, run locally or on UPPMAX):
    ```R
    library(DESeq2)
    counts_HP126 <- read.table("analyses/05_expression/HP126_counts.txt", header=FALSE, row.names=1)
    counts_R7 <- read.table("analyses/05_expression/R7_counts.txt", header=FALSE, row.names=1)
    counts <- cbind(counts_HP126, counts_R7)
    colnames(counts) <- c("HP126", "R7")
    coldata <- data.frame(condition=c("HP126", "R7"), row.names=c("HP126", "R7"))
    dds <- DESeqDataSetFromMatrix(countData=counts, colData=coldata, design=~condition)
    dds <- DESeq(dds)
    res <- results(dds, contrast=c("condition", "HP126", "R7"))
    write.csv(res, "results/deseq2_results.csv")
    ```
- **Outcome**:
  - DE results (`deseq2_results.csv`) by May 20th (checkpoint).
  - Counts and analysis notes in Wiki.

#### **Days 38–41 (May 4th – May 7th): Synteny**
- **Tasks**:
  - **MUMmer** (<1 min, 2 cores):
    ```bash
    module load MUMmer
    nucmer --prefix=analyses/06_synteny/HP126_vs_R7 analyses/02_polishing/polished_HP126.fasta analyses/02_polishing/polished_R7.fasta
    mummerplot --png analyses/06_synteny/HP126_vs_R7.delta -o results/synteny_plot
    ```
  - **ACT** (visualization, <5 min locally or on UPPMAX):
    - Generate BLAST comparison:
      ```bash
      module load blast
      blastn -query analyses/02_polishing/polished_HP126.fasta -subject analyses/02_polishing/polished_R7.fasta -out analyses/06_synteny/HP126_vs_R7.blast -outfmt 6
      ```
    - Transfer `.fasta` and `.blast` files to local machine (if visualizing locally):
      ```bash
      scp marziehhhh@rackham.uppmax.uu.se:/home/marziehhhh/Genom-Analysis/analyses/06_synteny/* .
      ```
    - Load into ACT locally or run on UPPMAX with X-forwarding (`ssh -X`) for interactive visualization.
- **Outcome**:
  - Synteny plot (`synteny_plot.png`) and ACT screenshots in Wiki.

#### **Days 42–45 (May 8th – May 11th): Extra Analyses**
- **Tasks**:
  - **eggNOG-mapper** (~13h, 2 cores):
    ```bash
    module load eggnog-mapper
    emapper.py -i analyses/03_annotation/prokka_HP126/HP126.faa --output results/eggnog_HP126 -m diamond --cpu 2
    ```
  - **BCFtools** (SNPs, ~90 min, 1 core):
    ```bash
    module load bcftools
    bcftools mpileup -f analyses/02_polishing/polished_R7.fasta analyses/04_mapping/HP126.sorted.bam | bcftools call -mv -o results/HP126_snps.vcf
    ```
- **Outcome**:
  - Functional insights (`eggnog_HP126.emapper.annotations`) and SNPs (`HP126_snps.vcf`) for grade 5 potential.
  - Results summarized in Wiki.

#### **Days 46–48 (May 12th – May 22nd): Documentation**
- **Tasks**:
  - Finalize Wiki with methods, results, and interpretations (e.g., assembly stats, DE genes, synteny changes).
  - Push all code and outputs to GitHub.
- **Outcome**:
  - Repo ready by May 23rd.

#### **Day 49 (May 26th – May 27th): Presentation Prep**
- **Tasks**:
  - Create slides: Intro (oxytetracycline production), Methods (workflow), Results (assembly, DE, synteny), Conclusions (hyperproduction mechanisms).
  - Upload to Studium by May 27th.
- **Outcome**:
  - Slides ready.

#### **Day 50 (May 28th): Presentation**
- **Tasks**:
  - Deliver 10-min talk.
- **Outcome**:
  - Project completed.

---
