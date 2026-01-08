## PI-TRANA: bioinformatics analysis pipeline for the [EMU tool](https://github.com/treangenlab/emu) and kraken2 of full length 16S/ITS sequencing.

## Workflow:

### 1. [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/): Sequencing quality control

- **FastQC** is a program designed to spot potential problems in high througput sequencing datasets. It runs a set of analyses on one or more raw sequence files in fastq or bam format and produces a report which summarises the results.

### 2. [NanoPlot](https://github.com/wdecoster/NanoPlot): Sequencing quality control

- **NanoPlot** is a plotting tool for long read sequencing data and alignments.

### 3. [Porechop_ABI](https://github.com/bonsai-team/Porechop_ABI): Adapter trimming

- **Porechop_ABI** is an adapter trimmer for Oxford Nanopore reads using ab initio method.
- It does not use any external knowledge or database, but rather, the adapters are discovered directly from the reads using approximate k-mers counting and assembly. These sequences are then used for trimming, using all standard Porechop options.

### 4. [Filtlong](https://github.com/rrwick/Filtlong): Quality and length filtering

- **Filtlong** is a tool for filtering long reads by quality. It can take a set of long reads and produce a smaller, better subset.
- It uses both read length (longer is better) and read identity (higher is better) when choosing which reads pass the filter.

### 5. [NanoPlot](https://github.com/wdecoster/NanoPlot): Downsampling

- **NanoPlot** is a plotting tool for long read sequencing data and alignments.
- Here in this step, we used **NanoPlot** to reduce dataset to N reads by random sampling.

### 6. [EMU](https://github.com/treangenlab/emu): Taxonomic classfication

- **Emu** is a relative abundance estimator for 16S genomic sequences. The method is optimized for error-prone full-length reads, but can also be utilized for short-read data.

### 7. [kraken2](https://github.com/DerrickWood/kraken2): Taxonomic classfication

- **kraken2** is a taxonomic classification system using exact k-mer matches to achieve high accuracy and fast classification speeds. This classifier matches each k-mer within a query sequence to the lowest common ancestor (LCA) of all genomes containing the given k-mer. 

### 8. [Krona](https://github.com/marbl/Krona): Abundance plot

- **Krona** allows hierarchical data to be explored with zooming, multi-layered pie charts. Krona charts can be created using an Excel template or KronaTools, which includes support for several bioinformatics tools and raw data formats. 

### 9. [MultiQC](https://pubmed.ncbi.nlm.nih.gov/27312411/): Summary outputs of pipeline

- **MultiQC** is a tool to create a single report with interactive plots for multiple bioinformatics analyses across many samples.