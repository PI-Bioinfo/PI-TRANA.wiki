## PI-TRANA

- **PI-TRANA** is a bioinformatics analysis pipeline for the [EMU tool](https://github.com/treangenlab/emu) and [Kraken2](https://github.com/DerrickWood/kraken2) of full length 16S/ITS sequencing.

### Workflows:
- **PI-TRANA** includes the following steps:
1. Preprocess and quality control of FASTQ files (FastQC / NanoPlot)
2. Adapter trimming - optional (Porechop_ABI)
3. Quality and length filtering, reads downsampling (Filtlong / NanoPlot)
4. Taxonomic classification (EMU / Kraken2)
5. Abundance and taxonomy plot (Krona)
6. Antimicrobial resistance (AMR) gene detection (DIAMOND)
7. Reports (MultiQC)

### Running the pipeline:
```
nextflow run main.nf \
    -profile docker \
    --input /path/to/samplesheet.csv \
    --outdir /path/to/result_dir \
    --db /path/to/emu_db \
    --run_kraken2 \
    --seqtype map-ont \
    --quality_filtering \
    --longread_qc_qualityfilter_minlength 1000 \
    --longread_qc_qualityfilter_maxlength 1800 \
    -resume 2>&1 | tee headnode.log
```

### Contributions:
[@dinhkhoi-bui](https://github.com/dinhkhoi-bui): testing the pipeline, testing emu result, adding kraken2 option <br>
[@htramle](https://github.com/htramle): testing the pipeline, testing kraken2 result, adding diamond alignment <br>