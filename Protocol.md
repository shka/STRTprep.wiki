# Preprocessing and Analysis Protocol

1. Overview of [[a typical protocol|Protocol#typical-protocol]]
2. Step 1: [[Preparation of indexes|Protocol#preparation-of-indexes]]

## Typical protocol

- [[Step 1|Protocol#preparation-of-indexes]]: Build indexes of reference genome and transcriptome, like as
```bash
. bin/setup.sh
bin/index_hg19_ercc92_ynbA_u13369.sh
bin/index_refGene.sh hg19 src/ebwt/hg19_ercc_ynbA_u13369/ref
```
- Step 2: Edit `conf.yaml` and `src/samples.csv`
- Step 3: Run preprocessing and quality-check as follows, then check `out/byGene/samples.xls`
```bash
rake -m -j `gnproc` qc > qc.log 2>&1
```
- Step 4: Run differential expression tests as follows, then check `out/byGene/diffexp.xls` and analyze more further!
```bash
rake gene > gene.log 2>&1
```

> You need `. bin/setup.sh` again before the steps 3 and 4, when you logout/exit before the step.

> See also a typical protocol [[on UPPMAX|Protocol#on-uppmax]].

## Preparation of indexes

You need to prepare at least two indexes to align the STRT reads with (i) reference genome and spike-in, and (ii) reference transcriptome. Moreover, you may need to prepare one more index to exclude phyX sequences in the raw output reads, when the sequencing facility added. The following is an example to build the indexes on hg19 and RefSeq.

```bash
. bin/setup.sh
bin/index_phyX.sh
bin/index_hg19_ercc92_ynbA_u13369.sh
bin/index_refGene.sh hg19 src/ebwt/hg19_ercc92_ynbA_u13369/ref
```

These indexes are for bowtie version 1, so you can build index as you want (but we are grateful if you could provide the build code).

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
