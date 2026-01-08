## PI-TRANA

- **PI-TRANA** is a bioinformatics analysis pipeline for the [EMU tool](https://github.com/treangenlab/emu) and kraken2 of full length 16S/ITS sequencing.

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