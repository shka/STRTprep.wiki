# Preprocessing and Analysis Protocol

1. Overview of [[a typical protocol|Protocol#typical-protocol]]
2. Step 1: [[Preparation of indexes|Protocol#preparation-of-indexes]]
3. Step 2: [[Configuration|Protocol#configuration]]
4. Step 3: [[Quality check|Protocol#quality-check]]
5. Step 4: [[Differential expression tests|Protocol#differential-expression-tests]]

## Typical protocol

- [[Step 1|Protocol#preparation-of-indexes]]: Build indexes of reference genome and transcriptome, like as
```bash
. bin/setup.sh
bin/index_hg19_ercc92_ynbA_u13369.sh
bin/index_refGene.sh hg19 src/ebwt/hg19_ercc_ynbA_u13369/ref
```
- [[Step 2|Protocol#configuration]]: Edit `conf.yaml` and `src/samples.csv`
- [[Step 3|Protocol#quality-check]]: Run preprocessing and quality-check as follows, then check `out/byGene/samples.xls` and `out/byGene/fig_heatmap_global.pdf`
```bash
rake -m -j `gnproc` qc > qc.log 2>&1
```
- [[Step 4|Protocol#differential-expression-tests]]: Run differential expression tests as follows, then check `out/byGene/diffexp.xls` and analyze more further!
```bash
rake gene > gene.log 2>&1
```

> You need `. bin/setup.sh` again before the steps 3 and 4, when you logout/exit before the step.

> You can download sample raw sequences from https://ki.box.com/s/13lyx34ubuwuuvlh2k0bc54h72qy3313 ; however, the sample data are quite small, and do not link with `src/samples.csv`.

> See also a typical protocol [[on UPPMAX|UPPMAX#protocol]], when you run it on a typical PC-cluster system.

## Preparation of indexes

You need to prepare at least two indexes to align the STRT reads with (i) reference genome and spike-in, and (ii) reference transcriptome. Moreover, you may need to prepare one more index to exclude phyX sequences in the raw output reads, when the sequencing facility added. The following is an example to build the indexes on hg19 and RefSeq.

```bash
. bin/setup.sh
bin/index_phyX.sh
bin/index_hg19_ercc92_ynbA_u13369.sh
bin/index_refGene.sh hg19 src/ebwt/hg19_ercc92_ynbA_u13369/ref
```

These indexes are for bowtie version 1, so you can build index as you want (and we are grateful if you could provide the build code!).

### Index of reference genome and spike-in

Currently there are four scripts to prepare index of the reference genome and the spike-ins.

- `bin/index_hg19_ercc92_ynbA_u13369.sh` creates index of (i) human hg19 genome, (ii) ERCC92 spike-ins, (iii) ynbA spike-in, and (iv) U13369 human ribosomal DNA complete repeating unit, at `src/ebwt/hg19_ercc92_ynbA_u13369/ref`.
- `bin/index_mm9_ercc92_ynbA_bk000964.sh` creates index of (i) mouse mm9 genome, (ii) ERCCC92 spike-ins, (iii) ynbA spike-in, and (iv) BK000964 mouse ribosomal DNA complete repeating unit, at `src/ebwt/mm9_ercc92_ynbA_bk000964/ref`.
- `bin/index_canFam3_ercc92_ynbA.sh` creates index of (i) dog canFam3 genome, (ii) ERCCC92 spike-ins, and (iii) ynbA spike-in, at `src/ebwt/canFam3_ercc92_ynbA/ref`.
- `bin/index_susScr3_ercc92_ynbA.sh` creates index of (i) pig susScr3 genome, (ii) ERCCC92 spike-ins, and (iii) ynbA spike-in, at `src/ebwt/susScr3_ercc92_ynbA/ref`.

### Index of reference transcriptome

Currently there are three scripts to prepare index of the reference transcriptome. It requires two options, (i) genome version, and (ii) genome+spike-in index; for example `bin/index_refGene.sh hg19 src/ebwt/hg19_ercc92_ynbA_13369`.

- `bin/index_ensGene.sh` creates index based on ENSEMBL at `src/ebwt/ver_ensGene/ref`.
- `bin/index_knownGene.sh` creates index based on UCSC known genes at `src/ebwt/ver_knownGene/ref`.
- `bin/index_refGene.sh` creates index based on RefSeq at `src/ebwt/ver_refGene/ref`.

While update of the genome sequence is rarely, the reference transcriptome updates very frequently, twice a year as usual.

### Index of PhyX

- `bin/index_phyX.sh` creates index at `src/ebwt/phyX/ref`

## Configuration

There are two configuration files in your STRTprep project folder, (i) `conf.yaml`, and (ii) `src/samples.csv`. 

### `conf.yaml`; STRT library information

https://github.com/shka/STRTprep/blob/v3dev/conf.yaml

This is information about your libraries, written by [YAML](http://www.yaml.org/start.html) format. You can edit it by any text editor.

- Keys `UMI`, `BARCODE`, `GAP`, `CDNA` (lines 2-5): Lengths of UMI, barcode, gap and cDNA in each STRT read.
- `LAYOUT` (line 6): Barcode layout file with barcode+gap sequences and well names; although there are two predefined mapping for 48-plex STRT with 6 bp barcodes (and 3 bp gap), (i) `src/barcodes.old.txt`, and (ii) `src/barcodes.txt`, but you can specify your own layout.
- `PHYX` (line 7): PhyX index; you need to specify if you need to exclude phyX sequences from the raw sequences.
- `GENOMESPIKERIBO` (line 8): Genome index
- `TRANSCRIPT` (line 9): Transcriptome index
- `FLUCTUATION` (line 10): Fluctuation p-value threshold for heatmaps
- `DIFFEXP` (line 11): Differential expression q-value threshold for heatmaps
- `TEST1` (line 13): `TEST1` itself is name of the first library; you can give any name as you want.
- Line 16 & 17 after `FASTQS`: Raw sequences (fastq format) for the first library; you must give at least one, and you can give more sequences.
- Line 18-22, 23-27, and 28-32: Configurations of the second to fourth libraries; you must give at least one, and you can give more libraries.

### `src/samples.csv`; sample information and study design

https://github.com/shka/STRTprep/blob/v3dev/src/samples.csv

This is sample information and the study design, written by [CSV](https://tools.ietf.org/html/rfc4180) format. You can edit it by various spreadsheet editor, for example Microsoft Excel.

> Microsoft Office uses ";" (semicolon) instead of "," (colon) as column separater, when you your computer with European environment. In case of OSX, please change the primary "Language" of your OSX at System Preferences to, for example, US.

- Column `LIBRARY`: Library name, given in `conf.yaml`
- `WELL`: Well name, based on the barcode layout, specified in `conf.yaml`
- `NAME`: Sample name; "NA" in case of empty or ignore
- `CLASS.TFE` (experimental): Sample class name for transcript assembly and TFE definition; "NA" in case of empty or ignore
- `CLASS.n` (n=0, 1, ...): Sample class number for differential expression test; 1 or 2 for two class comparison; 1, 2, 3, … for multiclass comparison; "NA" in case of empty or ignore
- `BLOCK.n` (n=0, 1, ...): Permutation block number for the differential expression test; 1, 2, … ; identical number is assigned to a pair for the paired comparison, to a same gender, and/or to a library for canceling of library bias, for example; "NA" in case of empty or ignore

> `CLASS.TFE` is an experimental feature for the version 3.

The `src/samples.csv` file can contain any other columns about the sample/layout information.

## Quality check

There are four important files about the quality check report, (i) `out/byGene/samples_all.csv`, (ii) `out/byGene/samples.xls` (or `out/byGene/samples.csv`, which is identical content but different format), (iii) `out/byGene/fig_heatmap_global.pdf` and (iv) `out/byGene/fig_pca.pdf`.

The former table is the statistical report about the qualities by samples on the rows, and the the latter one is the report only about the qualified samples. You must check whether there are enough number of qualified samples for your study.

The two figures are for overview of differential expression in all the qualified samples. According to the results, you can find (i) major variation in your samples, (ii) library bias, (iii) sample batch bias, (iv) outlier samples in the expression profile, due to sampling/experimental errors in the sample preparation steps (rather than technical errors during STRT library preparation/sequencing), and so on. You can design the study again by re-editing of `src/samples.csv` based on this figure.

### `out/byGene/samples_all.csv`; quality check report, all samples

https://ki.box.com/s/n4mzmudawbp0271z8c4duclusljbqubc

- Columns `LIBRARY`, `WELL`, and `NAME`: Library name, well name and sample name, which were given by `src/samples.csv`.
- `QUALIFIED_READS`: Read count just before the redundant-read exclusion
- `TOTAL_READS`: Read count just after the redundant-read exclusion
- `REDUNDANCY`:	= QUALIFIED_READ / TOTAL_READS
- `MAPPED_READS`: Read count, which are aligned at only one location
- `MAPPED_RATE`: = MAPPED_READS / TOTAL_READS
- `SPIKEIN_READS`: Read count, which are aligned on spike-in sense strand
- `MAPPED/SPIKEIN`: ~ Relative abundance of endogenous polyA+ transcripts
- `SPIKEIN_5END_READS`: Read count, which are aligned within 5'-end 50 nt region of spike-in sense strand
- `SPIKEIN_5END_RATE`: = SPIKEIN_5END_READS / SPIKEIN_READS
- `CODING_READS`: Read count, which are aligned within any exon or the proximal upstream (500bp) of coding gene sense strand
- `CODING_5END_READS`: Read count, which are aligned within 5'-UTR or the proximal upstream of coding gene sense strand
- `CODING_5END_RATE` = CODING_5END_READS / CODING_READS
- `SPIKEIN_READS.OUTLIER`: TRUE if it is outlier of SPIKEIN_READS in the library
- `MAPPED/SPIKEIN.OUTLIER`: TRUE if it is outlier of MAPPED/SPIKEIN in the library
- `SPIKEIN_5END_RATE.OUTLIER`: TRUE if it is outlier of SPIKEIN_5END_RATE in the library
- `CODING_5END_RATE.OUTLIER`: TRUE if it is outlier of CODING_5END_RATE in the library
- ... and the other columns given by `src/samples.csv`.

The outlier wells are not used for further statistics, for example differential expression tests, because it suspects any experimental errors. You can find the distribution and the outliers by figures `out/byGene/fig_outliers_*.pdf`, as below.

- https://ki.box.com/s/cx99ft9dof67o6u4sfui4mv4vs5v8y76
- https://ki.box.com/s/td2nyyy006ay63tdc018abj5c6re9oxb
- https://ki.box.com/s/z9x4elckio8kmhrgvsv9jdelkip4jggo
- https://ki.box.com/s/gmw5b50z39f2rens1it103mcyje2klws

### `out/byGene/samples.xls`; quality check report, qualified samples only

https://ki.box.com/s/barzu1mnjxftzoj69cuxtkffx5al2okg

This file contains only the qualified samples in `out/byGene/samples_all.xls` - all samples must be that (i) `NAME` is not `NA`, and (ii) all '*.OUTLIER' values are FALSE.

### `out/byGene/fig_heatmap_global.pdf`; heatmap and clustering of fluctuated gene expression in the qualified samples

https://ki.box.com/s/ms1zvx614lf4vzxmydlnt5dw57k6u8uv

The pipeline selects fluctuated genes automatically by significance of coefficient of variance between the qualified samples; the significance is estimated by comparison with the expected technical variation in the spike-in RNAs.

### `out/byGene/fig_pca.pdf`; PCA plot in the qualified samples with the fluctuated gene expression

https://ki.box.com/s/o7z8r2nh8ic32eg8yannyi65do8fqikf

## Differential expression tests

The table `out/byGene/diffexp.xls` (or `out/byGene/diffexp.csv`, which is identical content but different format) contains statistical results by protein coding genes on the rows, and the columns are as below. There are three important purposes for this table.

1. You can find the differentially regulated genes from this table. Reasonable thresholding is by both of `q-value` and `fluctuation`.
2. You can find the normalized expression changes in your genes of interest, and draw the figure by any your favorite tool, for example R or Microsoft Excel.
3. You can apply the other statistics using the other third-party tools with the raw read counts or the normalized expression levels (and we are grateful if you could provide the analysis code!).

### `out/byGene/diffexp.xls`; expression levels and the differential expression in the qualified samples

https://ki.box.com/s/tm84ny7o81hn30ned49ohq29847epxyj

- Column `Gene`: Gene name
- `fluctuation.global`: Adjusted p-value of relative fluctuation between the non-outlier wells
- `Score.n` (n=0, 1, ...): Statistical score of differential expression in comparison n; n is the test number given in `src/samples.csv`; positive `Score` in two class comparison is up-regulation in the class 2 samples than the class 1, and negative is down-regulation; in case of multiclass comparison, `Score` is all positive.
- `pvalue.n` (n=0, 1, ...): Adjusted p-value of differential expression in comparison n
- `qvalue.n` (n=0, 1, ...): Q-value of differential expression in comparison n
- `fluctuation.n` (n=0, 1, ...): Adjusted p-value of relative fluctuation in comparison n
- `N|*library.well*|*name*`: Normalized expression level
- `R|*library.well*|*name*`: Raw read count

