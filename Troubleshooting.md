## Common errors

**My Krona plot looks strange, some species are not as we have detected?**

If abundance table `.tsv` looks difference to the Krona plot, do check the `taxonomy.tab` file to see whether your custom database support taxonomy in this file. This might have made krona confused in quantifying the plot.

**My pipeline stops at taxonomic classification step, it returns error that it couldn't find anything?**

It might not be your data. It might just be that you didn't enable `--quality-filtering` correctly, or you gave them a threshold that removes every reads. Hence kraken2 and emu can't detect anything. We suggests you give it a go and check fastqc for the reads length distribution to see where your reads normally fall into.

**The results didn't have species that we suspected?**

Check your custom database. Normally we would recommend using `EMU`'s built in database, but we won't be able to use krona plot.