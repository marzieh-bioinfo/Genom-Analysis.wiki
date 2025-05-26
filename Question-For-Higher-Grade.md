**Reads quality control**

1.  **What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?**
    A FASTQ file is where my DNA sequence data is kept. For every little piece of DNA (a read), there are four lines:
    *   Line 1: The ID for that read (starts with '@').
    *   Line 2: The actual DNA letters (A, T, G, C).
    *   Line 3: Just a '+' sign.
    *   Line 4: Quality scores for each DNA letter in line 2, written as weird characters.
    The quality scores tell me how sure the machine was about each DNA letter. For paired reads (like when you get two reads for each DNA fragment, a forward and a reverse one), they usually come in two separate files, like `_1.fastq` and `_2.fastq` for my project, or sometimes the ID in that first line will have a `/1` or `/2`.

2.  **What is read preprocessing?**
    This is basically cleaning up my raw DNA data before I use it. For example, in my project, some of my Illumina reads had bad quality at the ends, so I trimmed those off. For my RNA data, I used a tool to cut off bits called adapters and other low-quality parts. It just makes the data better for the later steps like assembly.

3.  **What parameters are of interest when looking into read quality?**
    When I checked my read quality (using FastQC), I looked at:
    *   **Quality per base:** This shows if the quality of DNA letters was good all the way along the reads. I saw in my project that the quality dropped at the very end of some reads.
    *   **GC content:** This is just the percentage of G and C letters in my DNA data. Mine was around 71-72%.
    FastQC also looks for other stuff like if there are too many adapters left.

**Genome and Metagenome Assembly**

4.  **What does it mean to assemble genomic reads and what should the output be?**
    Assembling is like taking all the short DNA pieces I got from sequencing and trying to put them together in the right order to rebuild the long, original DNA sequence (like the whole genome).
    The main thing I get out of assembly is **contigs**. These are the longer stretches of DNA that the assembler managed to piece together. When I used Flye (my assembler), it gave me the contigs in a FASTA file and also some stats like how many contigs I got, how long they were (like the N50 value), and how many reads covered each part.

5.  **What information can you get from the plots and reports given by the assembler (if you get any)?**
    My assembler, Flye, gave me a report that was pretty helpful. It told me:
    *   General stats: like the total size of my assembly, the N50 (a measure of how long my contigs were), and how many contigs I got.
    *   Details for each contig: like its length, how many reads covered it, and if it looked like it might be a circle (like a plasmid). I saw this in Tables 3.1 and 3.2 in my report.
    My report also mentioned a "bubble chart" from Flye that helped me see how good my assembly looked.

6.  **What intermediate steps generate informative output about the assembly?**
    A couple of steps in my project gave me useful info about the assembly:
    *   The **first assembly with Flye**: This gave me my first set of contigs and numbers like N50 and coverage (Tables 3.1, 3.2). It was my first proper look at the genome.
    *   **Polishing with Pilon**: After assembling, I used Pilon to try and fix any small mistakes. Pilon then told me how many mistakes (like SNPs) it corrected (Tables 4.1, 4.2). This showed me how much the polishing helped.

7.  **How many contigs do you expect? How many do you obtain?**
    *   **Expected:** For the bacteria I was working on (*Streptomyces rimosus*), I was hoping to get just a few contigs – ideally one for its main chromosome and one for any plasmid it might have. The paper I read (Beganovic et al., 2023) said they usually have one chromosome and one plasmid, so ideally, 2 contigs.
    *   **Obtained:** After I ran Flye and Pilon:
        *   For the HP126 strain, I got **4 contigs**.
        *   For the R7 strain, I got **2 contigs**.
    So, my R7 assembly was pretty much what I hoped for! The HP126 was a little more broken up.

8.  **What are “contigs”, “unitigs” and “scaffolds"?**
    *   **Contigs:** These are the solid, continuous pieces of DNA sequence that I built from the overlapping reads. My project mostly talks about these.
    *   **Unitigs:** I didn't really talk about these much in my project. I think they are like simple, definite paths that assemblers figure out before making contigs.
    *   **Scaffolds:** I didn't have these in my final assembly either. Scaffolds are when you take contigs and try to put them in order, maybe with gaps of 'N's in between if you don't know the DNA sequence there.

9.  **Do you expect the same result between different assemblers, for the same data?**
    No, probably not exactly the same. Different assemblers use different ways (algorithms) to put the reads together. So, even if I gave them the exact same DNA data, they might give me a different number of contigs or a different N50.

10. **What does it mean that coverage of a genome is 98% at depth of 40X?**
    This means that 98% of the genome's DNA sequence was covered by my sequencing reads (so I got data for almost all of it). And for those parts that were covered, each spot, on average, had about 40 reads piled on top of it. So, it means most of the genome was covered, and covered pretty well. My project mentioned "mean read coverage" was around 180x for one of my assemblies, which is even higher!

11. **Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?**
    Yeah, sometimes. The most common one you see is 'N'. If there's an 'N' in my assembled sequence, it just means the assembler wasn't sure what letter (A, T, G, or C) was supposed to be there.

**Assembly evaluation**

12. **What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.**
    From what I did in my project (using QUAST and BUSCO), here are three:
    1.  **N50:** (I got this from QUAST, Table 5.1). This tells me how long my assembled pieces (contigs) are. A bigger N50 is generally better because it means my assembly is less fragmented. My R7 assembly had an N50 of 9.36 Mb, which is pretty long!
    2.  **BUSCO Completeness:** (Table 5.2). BUSCO checks if my assembly has a bunch of standard genes that you'd expect to find in that kind of organism. If I have a high percentage of "Complete" BUSCOs, it means my assembly probably has most of the genes it's supposed to. My HP126 assembly had 98.7% complete BUSCOs.
    3.  **Number of Contigs:** (From QUAST, Table 5.1). This is just how many pieces my final assembly is in. Fewer pieces is usually better – ideally, just one per chromosome or plasmid. My R7 assembly had 2 contigs, while HP126 had 4.

**Annotation**

18. **What is the difference between structural and functional annotation?**
    In my project:
    *   **Structural annotation** was about finding *where* things like genes are located on the DNA sequence. I used Prokka for this, and it marked out where the protein-coding genes (CDS) and different RNA genes were on my contigs. It’s like making a map of the genome.
    *   **Functional annotation** was about trying to figure out *what those genes do* – their biological job. I used eggNOG-mapper for this, which compared my genes to known genes in databases to guess their function.

19. **What types of features are detected by the software? Would you trust the prediction of some features over others and why?**
    The software I used (Prokka) found features like:
    *   Protein-Coding Sequences (CDS) – these are the genes that make proteins.
    *   Ribosomal RNA (rRNA) genes.
    *   Transfer RNA (tRNA) genes.
    *   tmRNA genes.

    I'd probably trust the predictions for **rRNA and tRNA genes** the most. They have very specific patterns, so they're usually easy for software to find accurately.
    **CDS (protein gene) predictions** are generally good, but sometimes it's hard to be sure about the exact start or end.
    For the **function** (what the gene does), it's more of a prediction. If my gene looks a lot like a well-known gene, I'd trust the function more. If it just says "hypothetical protein," it means we don't really know what it does yet.

20. **Why is it more difficult to do the functional annotation in eukaryotic genomes?**
    My project was on bacteria (*Streptomyces*), which are prokaryotes. Eukaryotes (like humans, plants, or yeast) are generally much harder to do functional annotation for. That's because:
    *   Their genomes are usually HUGE and have way more genes.
    *   Their genes are often split into pieces called **exons** (coding parts) and **introns** (non-coding parts that get cut out). This makes just finding the genes harder.
    *   One gene can often make several different versions of a protein (called alternative splicing).
    *   They have lots more types of RNA that don't make proteins but do other important jobs.
    *   Gene control is way more complicated.
    *   There are often more genes that we just don't know the function of yet.

**Mapping**

25. **What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?**
    My project mentioned I used SAMtools for SAM/BAM files.
    *   A **SAM file** is a text file. It stores all the information about how my sequencing reads (the short DNA pieces) lined up (or mapped) to a reference genome. For every read, it says things like its name, where it mapped, how good the mapping was, its sequence, and its quality.
    *   A **BAM file** is just the binary (computer-readable) and compressed (squished down) version of a SAM file. It has all the same info.

    We pretty much always want to use **BAM files** instead of SAM because:
    *   **They're smaller:** BAM files take up much less disk space because they're compressed.
    *   **They're faster:** Computers can read and work with BAM files much faster, especially if they're sorted and indexed.

26. **What percentage of your reads map back to your contigs? Why do you think that is?**
    For my RNA-Seq part of the project (Section II.A), when I mapped my RNA reads back to the R7 genome I'd assembled (which is made of contigs):
    *   **Percentage:** A lot of them mapped! The report says "an average of 92.82% of input read pairs properly paired" and "96.54% of individual reads uniquely mapped."
    *   **Why:** That's a really high mapping rate, which is good! It probably means:
        *   My R7 genome assembly was pretty good and accurate for the parts that make RNA.
        *   My RNA reads were good quality after I cleaned them up.
        *   The settings I used for mapping (with BWA-MEM) were right.
        *   There wasn't much contamination from other things in my RNA samples.

27. **What do you interpret from your read coverage differences across the genome?**
    Differences in how many reads cover different parts of the genome can tell me different things:
    *   **For Genome Assembly (DNA reads):** In my Flye assembly for HP126 (Table 3.1), one contig (contig_3, which was a plasmid) had way more reads covering it (340×) compared to the chromosome contigs (around 168×). This usually means that plasmid is present in many copies in each cell. High coverage can also sometimes mean it's a repetitive part of the DNA.
    *   **For Transcriptome Analysis (RNA-Seq reads):** When I mapped my RNA reads to the genes, if a gene had lots of reads covering it, it means that gene was being "expressed" or "turned on" a lot (making lots of mRNA). If it had few reads, it was less expressed. This is the basic idea behind figuring out which genes are more active.







Okay, got it! Here are my answers, super simple, just like I'm explaining my project to a friend.

### **Reads quality control (To get a 5)**

1.  **How is the quality of your data?**
    My Illumina reads (the short ones) were mostly good. The forward ones passed the quality check. The reverse ones had a bit of a quality drop at the end, which is pretty normal for Illumina. My long Nanopore reads were okay, good in the middle but a bit worse at the ends, also normal for them. I checked my RNA reads too before cleaning them up.

2.  **How important is read preprocessing for downstream analyses and why?**
    Super important! I had to clean up (preprocess) my reads.
    *   For the Illumina ones, I trimmed the bad ends because they could mess up how I fixed my main genome assembly.
    *   For the RNA reads, I removed leftover bits from the sequencing machine (adapters) and low-quality parts because those could make my gene counts wrong.
    *   Funny enough, for my first big Nanopore assembly, I didn't clean them up *too* much, because the plan was to fix errors later with the cleaner Illumina reads. So, sometimes it depends on your plan!

3.  **What can generate the "fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**
    The main "Fail" I got in FastQC was for the quality at the end of my Illumina reverse reads. It just means the quality got a bit iffy towards the very end of those reads, which apparently happens a lot with Illumina. If I didn't fix that (by trimming), those bad ends could cause mistakes later when I tried to polish my genome or count my RNA genes. So, I made sure to trim them!

### **Reads preprocessing (To get a 5)**

4.  **How many reads have been discarded after trimming?**
    My report doesn't actually say the exact number of reads that got thrown out after I trimmed them. It just says I did it.

5.  **How can this affect your future analyses and results?**
    Well, if I threw out *too many* reads, I might not have enough good data left for my analysis, which would be bad. But if I didn't throw out *enough* bad reads, those could cause problems later. So, it's a balance, and I just assume the trimming I did was set up to help.

6.  **How is the quality of your data after trimming?**
    I don't have a picture (like a FastQC report) of what the quality looked like *after* trimming in my project report. I just know I did the trimming because the quality wasn't perfect before. I trust it got better!

7.  **What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**
    My report doesn't list the exact settings I used for trimming, like the specific numbers for Trimmomatic (the tool I used for RNA reads). It just says I used it. So, I can't really say *why* I picked specific numbers since they're not in my report.

### **Genome and Metagenome Assembly (To get a 5)**

8.  **What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**
    K-mers are like short DNA "words" of a certain length 'k'.
    I didn't really have to pick a k-mer size for my main assembler (Flye). But if I did:
    *   **Small k-mer:** Good if my data is messy or I don't have much, but can get confused by repeated DNA parts.
    *   **Large k-mer:** Better for sorting out repeats, but I need more and better data for it to work well.

9.  **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
    Yeah, some assemblers try to fix mistakes in the reads *before* building the genome. They look at all the reads and try to correct any typos or errors in them. This makes it easier for the assembler to put the pieces together correctly because the reads are cleaner. My assembler, Flye, probably did something like this.

### **Annotation (To get a 5)**

10. **How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
    So, Prokka (my annotation tool) found a bunch of genes:
    *   For HP126: around 7,600 protein-coding genes (CDS), plus some RNA genes.
    *   For R7: around 8,400 CDS, plus some RNA genes.
    My report says this is pretty similar to what the other authors (Beganovic et al.) found, but it doesn't give their exact numbers for me to compare side-by-side. If our numbers were different, it could be because our assembled genomes were slightly different, or we used different software settings.

11. **How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?**
    My report says that for both my strains, there were about 885 genes where we couldn't figure out their function – so they are like "hypothetical proteins" or "function unknown."
    This happens when a gene's sequence doesn't look like any known gene in the databases, or it doesn't have any known patterns that tell us what it does.
    To try and figure them out, I could:
    *   Use more powerful search tools.
    *   See if they are near other genes with known jobs.
    *   Check if similar genes in other bacteria have known functions.
    *   Look at my RNA data to see *when* these mystery genes are active.

### **Binning evaluation (To get a 5)**

*(My project was about assembling individual bacteria, not a mix, so these "binning" questions don't really fit my work.)*

12. **What is the difference between the estimates of "contamination" and "heterogeneity"?**
    My project was about two specific bacteria strains that I grew separately. I wasn't sorting out different genomes from a mixed-up sample (which is what "binning" usually is for). So, I didn't really deal with "contamination" or "heterogeneity" like you would if you were trying to separate different species from a mix.

13. **Is it useful to have a rough ID of your assembled genome? Why?**
    Again, this is more for when you get a genome from a mixed sample and don't know what it is. For my project, I knew from the start I was working with *Streptomyces rimosus*. But if I *didn't* know, then yes, getting even a rough idea of what kind of bacteria I assembled would be super helpful to know what I'm dealing with!

### **Homology search (To get a 5)**

14. **What is the e-value and the bitscore? How do they relate to your database's size? Do we expect low or high values of e-values and bitscores for the best blast matches?**
    When I did a BLAST search (to find similar sequences):
    *   **E-value:** Tells me how likely it is I'd find a match that good just by random chance.
    *   **Bitscore:** A score for how good the match is, independent of how big the database is.
    The E-value can change if I search a bigger or smaller database.
    For the **best matches**:
    *   I want a really **low E-value** (close to zero is best).
    *   I want a **high bitscore**.

### **Mapping (To get a 5)**

15. **What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**
    Sometimes my RNA reads (mRNA) might not line up right with the genes on the chromosome because:
    *   There are mistakes in the reads.
    *   My sample's DNA is a bit different from the reference DNA map.
    *   The gene map itself isn't perfect.
    *   **Splicing!** This is a huge one for eukaryotes (like humans). Their genes have bits (introns) that get cut out of the mRNA. If my mapping tool doesn't know about this, the reads won't map right. My bacteria (prokaryotes) don't really do this, so it's a big difference.
    *   The reads are from genes that aren't even on my map yet.
    So yeah, mapping RNA is definitely different and often harder for eukaryotes because of splicing and other complexities.

16. **Why can there be reads that don't align to genes? How does that relate to the type of sequencing data you are mapping?**
    Even if my RNA reads map to the chromosome, they might not map *to a specific known gene* because:
    *   They could be from the bits *between* genes, like from small RNA molecules that do jobs but aren't protein-coding genes.
    *   They could be from the start or end bits of an mRNA (called UTRs) that aren't part of the actual protein-coding bit.
    *   The gene just isn't on my map yet.
    This matters for **RNA-Seq** (what I did for gene expression) because it tells me what's being *made into RNA*. So even reads not on a gene can be interesting. My report said that less than half of my mapped RNA reads actually landed on a known protein-coding gene, so the rest were probably these other RNA bits. For **DNA-Seq**, I'd expect reads to cover everything, including the spaces between genes.

### **Expression analyses (To get a 5)**

17. **What effect and implications does the p-value selection have on the expression results?**
    When I choose a p-value (or really, an FDR, which is an adjusted p-value) to say which genes have changed their expression:
    *   If I pick a **really low (strict) p-value/FDR**, I'll find *fewer* "changed" genes. Good part: I'm more sure the ones I find are real. Bad part: I might miss some real changes.
    *   If I pick a **higher (less strict) p-value/FDR**, I'll find *more* "changed" genes. Good part: I might find more of the real changes. Bad part: I might also get more false alarms.
    I used an FDR of < 0.05, which is a common balance.

18. **What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**
    *   A **p-value** is for just *one* gene. It's the chance I'd see a difference that big just by luck, if there was no real difference for *that gene*.
    *   A **q-value (or FDR)** is used when I test *thousands* of genes at once, like in RNA-Seq. It helps control how many "significant" genes are likely just false alarms because I did so many tests.
    **Difference:** p-value is for one test, q-value/FDR is for all tests together.
    **Which to use:** For RNA-Seq, I definitely need to use the **q-value or FDR** (adjusted p-value). Just using p-values would give me too many false positives. My project used FDR.

19. **What would you do to increase the statistical power of your expression analysis?**
    "Statistical power" just means my ability to find a real change in gene expression if it's there. To get more power, I could:
    1.  **Get more samples (biological replicates):** This is usually the best way. I used three for each group; more would be better.
    2.  **Sequence deeper:** Get more reads for each sample. This helps especially for genes that aren't very active.
    3.  **Be really careful in the lab:** Less lab error means less noise in my data.
    4.  **Use good statistics tools:** Like DESeq2, which I used, because it's made for RNA-Seq data.
    5.  **Maybe filter out really, really low-expressed genes:** Sometimes genes with hardly any reads just add noise. (My report doesn't say if I did this extra filtering step).

