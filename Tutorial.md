# Data
We will base our example on the dataset provided by Trapnell _et al._, which is available on the GeneExpressionOmnibus database under the accession number [GSE37703](http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE37703). Trapnell _et al._ performed a RNA-sequencing of a HOXA1 knock-down experiment in human lung fibroblasts (Trapnell C _et al._ Differential analysis of gene regulation at transcript resolution with RNA-seq. Nat Biotechnol 2013 Jan;31(1):46-53)

RNA-sequencing was performed in triplicates with paired-end reads and consequently we have the following files (SRA IDs SRR493366 to SRR493371, renamed for clarity):
* repA.ctrl.1.fq : Replicate A, scrambled siRNA, first part of paired reads
* repA.ctrl.2.fq : Replicate A, scrambled siRNA, second part of paired reads
* repA.kd.1.fq : Replicate A, knock-down, first part of paired reads
* repA.kd.2.fq : Replicate A, knock-down, second part of paired reads
* repB.ctrl.1.fq : Replicate B, scrambled siRNA, first part of paired reads
* …
* repC.kd.2.fq : Replicate C, knock-down, second part of paired reads

# Read alignment with STAR

STAR is an ultrafast read aligner that also returns junction reads. (For details, please read their paper: A. Dobin _et al._, “STAR: ultrafast universal RNA-seq aligner”, Bioinformatics 2012). Note that for each organism, STAR requires to generate genome files, which can be done with or without annotations. Fastq reads from our RNA-sequencing experiment are then aligned with the following commands (and similarly for replicate B and C):

`$ STAR --genomeDir hg19 --readsFilesIn repA.ctrl.1.fq repA.ctrl.2.fq --outFileNamePrefix repA.ctrl.`

`$ STAR --genomeDir hg19 --readsFilesIn repA.kd.1.fq repA.kd.2.fq --outFileNamePrefix repA.kd.`

Aligned reads are in:
* repA.ctrl.Aligned.out.sam
* repA.kd.Aligned.out.sam
* …

Junction reads are in :
* repA.ctrl.SJ.out.tab
* repA.kd.SJ.out.tab
* …

One still need to convert SAM files to BAM files (it saves disk space and computation time) through the [SAMtools](http://samtools.sourceforge.net) utility. At the same time, we sort the files. 

`$ samtools sort -@ 4 -O BAM -o repA.ctrl.bam -T repA.ctrl repA.ctrl.Aligned.out.sam`

`$ samtools sort -@ 4 -O BAM -o repA.kd.bam -T repA.ctrl repA.kd.Aligned.out.sam`

STAR junction reads are not in BED format, hence we provide a small python script to convert STAR junction files to BED format. (Note that the script takes the “uniquely mapped reads” number from STAR; column 7)

`$ starJxn2bed -f repA.ctrl.SJ.out.tab -o repA.ctrl.SJ.bed`

`$ starJxn2bed -f repA.kd.SJ.out.tab -o repA.kd.SJ.bed`

Note that each step should be executed for all three replicates.

# Running jSplice

jSplice requires a tab-separated text file which summarizes all experiments. In our case the file would look like this (the first line is not mandatory and any line starting with ‘#’ will be skipped):

    $ cat expdesign.txt
    #exp	cond	jxnFile	bamFile
    repA	Ctrl	repA.ctrl.SJ.bed	repA.ctrl.bam 
    repA	KD	repA.kd.SJ.bed	repA.kd.bam
    repB	Ctrl	repB.ctrl.SJ.bed	repB.ctrl.bam
    repB	KD	repB.kd.SJ.bed	repB.kd.bam
    repC	Ctrl	repC.ctrl.SJ.bed	repC.ctrl.bam
    repC	KD	repC.kd.SJ.bed	repC.kd.bam

jSplice is executed with the following command. (The Ensembl annotation file can be found here: http://www.ensembl.org/info/data/ftp/index.html) The Trapnell data consists of 100nt reads and as they are more reliable than smaller reads, one can lower the count threshold to 10 reads (“-c 10”).

`$ jsplice –d expdesign.txt –o results -a Homo_sapiens.GRCh37.74.gtf -c 10`

Results will be available in “results/jSplice_results.html”.

Note that had we aligned our reads with Tophat, we would not have to transform its output. Tophat directly outputs BAM files for aligned reads and BED files for junctions. However, Tophat junctions are exon-based and jSplice expects intron-based junctions. Therefore one should add the ‘-e’ parameter to jsplice to indicate exon-based junction files.

`$ jsplice –e –d expdesign.txt –o results -a Homo_sapiens.GRCh37.74.gtf`

# Interpreting results

Once opened in a browser window, the result page jSplice_results.html looks like this:

![results - global view](img/results-all.png)

A recapitulation of the parameters used to compute this file is displayed at the very top. 
The “Avg relative log2 fold-change” is the largest difference, in terms of log2(Ctrl/KD) ratio, between two elements of an ASM. ASMs are sorted according to this value. Note that genes can contain several ASMs.

Each line can be clicked to display detailed information. For instance, if one clicks on TBX3, one gets the following result:

![results - open ASM](img/results-open.png)

The two elements that were used to compute the largest ratio difference are highlighted in red. Here, two exons were selected since the average, across all experiments, of their ratio difference is larger than in any other pair of elements. Based on junctions, one can deduce that the first one is a flanking exon and that the second is the cassette exon. However, the start of the second exon does not match any junction. It is thus likely to be artefact of the annotation. The real cassette exon, is probably the one just above. However, if exon annotations sound overrated, one can always re-run jSplice in junction-only mode (using the “-j” option). 