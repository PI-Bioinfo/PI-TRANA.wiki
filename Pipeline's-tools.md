Here you can find description of the bioinformatics tools we used, as well as configurations.

### 1. [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/): Sequencing quality control

- **FastQC** is a program designed to spot potential problems in high througput sequencing datasets. It runs a set of analyses on one or more raw sequence files in fastq or bam format and produces a report which summarises the results.

### 2. [NanoPlot](https://github.com/wdecoster/NanoPlot): Sequencing quality control

- **NanoPlot** is a plotting tool for long read sequencing data and alignments.

### 3. [Porechop_ABI](https://github.com/bonsai-team/Porechop_ABI): Adapter trimming

- **Porechop_ABI** is an adapter trimmer for Oxford Nanopore reads using ab initio method.
- It does not use any external knowledge or database, but rather, the adapters are discovered directly from the reads using approximate k-mers counting and assembly. These sequences are then used for trimming, using all standard Porechop options.

- Options: <br>
`--adapter_trimming`: enable adapter trimming using porechop_abi.

### 4. [Filtlong](https://github.com/rrwick/Filtlong): Quality and length filtering

- **Filtlong** is a tool for filtering long reads by quality. It can take a set of long reads and produce a smaller, better subset.
- It uses both read length (longer is better) and read identity (higher is better) when choosing which reads pass the filter.

- Options: <br>
`--quality_filtering`: enable reads quality filtering with Filtlong <br>
`--longread_qc_qualityfilter_minlength`: minimum length of reads, all reads under this threshold will be removed. <br>
`--longread_qc_qualityfilter_maxlength`: maximum length of reads, all reads above this threshold will be removed. <br>
`--longread_qc_qualityfilter_min_mean_q`: minimum average (mean) base quality score per read.

### 5. [NanoPlot](https://github.com/wdecoster/NanoPlot): Downsampling

- **NanoPlot** is a plotting tool for long read sequencing data and alignments.
- Here in this step, we used **NanoPlot** to reduce dataset to N reads by random sampling.

### 6. [EMU](https://github.com/treangenlab/emu): Taxonomic classfication

- **Emu** is a relative abundance estimator for 16S genomic sequences. The method is optimized for error-prone full-length reads, but can also be utilized for short-read data.

### 7. [Kraken2](https://github.com/DerrickWood/kraken2): Taxonomic classfication

- **Kraken2** is a taxonomic classification system using exact k-mer matches to achieve high accuracy and fast classification speeds. This classifier matches each k-mer within a query sequence to the lowest common ancestor (LCA) of all genomes containing the given k-mer. 

- Options: <br>
`--run_kraken2`: enable taxonomic classification with Kraken2. <br>
`--kraken2_db`: location to the directory which contains the Kraken2's database. For more information on how to construct a kraken2 database, visit the [manual](https://github.com/DerrickWood/kraken2/wiki/Manual) <br>
`--kraken2_save_output_fastqs`: enable saving FASTQ files after Kraken2 classification. <br>
`--kraken2_save_read_assignment`: enable saving the read-to-taxon assignment table from Kraken2 <br>

### 8. [Krona](https://github.com/marbl/Krona): Abundance plot

- **Krona** allows hierarchical data to be explored with zooming, multi-layered pie charts. Krona charts can be created using an Excel template or KronaTools, which includes support for several bioinformatics tools and raw data formats. 

- Options: <br>
`--run_krona`: enable krona plot from taxonomic classification <br>
`--krona_taxonomy_tab`: file location to a `taxonomy.tab` file, which is used by krona to match lineages information of species.

### 9. [Diamond](https://github.com/bbuchfink/diamond): AMR detection

- **Diamond** is a sequence aligner for protein and translated DNA searches, designed for high performance analysis of big sequence data. Here in this pipeline we utilizes Diamond to search for protein signals of anti-microbial resistance genes.

- Options: <br>
`--diamond_index`: path location specifying the DIAMOND index file to use.
`--amr_database`: path location to the antimicrobial resistance (AMR) reference database that is used for detection.

### 10. [MultiQC](https://pubmed.ncbi.nlm.nih.gov/27312411/): Summary outputs of pipeline

- **MultiQC** is a tool to create a single report with interactive plots for multiple bioinformatics analyses across many samples.