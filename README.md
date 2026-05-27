# Snakemake-Based circRNA Extraction and Identification Pipeline

Overview

This project presents an automated bioinformatics pipeline developed for the identification and analysis of circular RNAs (circRNAs) from RNA-Seq datasets of ginger (Zingiber officinale). The pipeline integrates preprocessing, quality control, read alignment, circRNA detection, and downstream analysis into a reproducible and efficient workflow.

The workflow was designed to facilitate large-scale transcriptomic analysis and improve the identification of non-coding RNAs involved in gene regulation and functional genomics studies in ginger.

### Features
- Automated circRNA identification workflow
- RNA-Seq preprocessing and quality assessment
- Detection of back-splice junctions
- circRNA prediction and filtering
- Modular Linux-based pipeline
- Reproducible and scalable workflow
- Compatible with high-throughput sequencing datasets
### Objectives
- Process RNA-Seq datasets of ginger (Zingiber officinale)
- Perform quality assessment and preprocessing of sequencing reads
- Align reads to the reference genome
- Detect circRNAs through back-splice junction analysis
- Filter and identify high-confidence circRNA candidates
- Generate outputs for downstream functional analysis
### Workflow
1. Quality Control

Raw RNA-Seq FASTQ files were assessed for sequencing quality before analysis.

Steps
- Adapter contamination check
- Per-base sequence quality analysis
- GC content evaluation
- Sequence duplication analysis
2. Read Preprocessing

Low-quality reads and adapter sequences were removed to improve alignment accuracy.

Steps
- Adapter trimming
- Quality filtering
- Removal of low-quality bases
3. Read Alignment

Processed reads were aligned to the ginger reference genome using splice-aware aligners.

Output
- SAM/BAM alignment files
- Sorted BAM files
- Indexed BAM files
4. circRNA Detection

circRNA candidates were identified using back-splice junction detection approaches. CIRI2 and circtools were used for this purpose.

Analysis Included
- Junction read identification
- circRNA prediction
- Filtering candidates predicted by both tools
- High-confidence circRNA selection 
5. Downstream Analysis

Identified circRNAs were prepared for further biological interpretation and functional analysis.

Possible Analyses
- Differential expression analysis
- Functional annotation
- miRNA interaction prediction
- Data visualization and plotting
### Tools and Software Used

FastQC - Quality assessment

fastp -	Read preprocessing

STAR / BWA - Read alignment

SAMtools - BAM file processing

Circplant , CIRI2 -	circRNA identification

R / Python - Data analysis and visualization

### Input Requirements
- RNA-Seq FASTQ files of ginger (Zingiber officinale)
- Reference genome sequence
- Genome annotation files (GTF/GFF)
### Output Files
- Quality control reports
- Trimmed FASTQ files
- Sorted BAM files
- circRNA candidate lists
- circRNA annotation files

### Applications
- circRNA identification in ginger (Zingiber officinale)
- Non-coding RNA analysis
- Transcriptomics research
- Functional genomics studies


Author

Muhsina Shahul

POstgraduate in Bioinformatics

License

This project is intended for academic and research purposes.
