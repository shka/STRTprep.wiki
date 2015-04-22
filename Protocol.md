# Preprocessing and Analysis Protocol

1. [[Typical protocol|Protocol#typical-protocol]]

## Typical protocol

- Step 1: Build an index of reference genome, like as
```bash
. bin/setup.sh
bin/index_hg19_ercc92_ynbA_u13369.sh
```
- Step 2: Build an index of reference transcriptome
```bash
. bin/setup.sh
bin/index_refGene.sh hg19 src/ebwt/hg19_ercc_ynbA_u13369/ref
```
- Step 3: Edit `conf.yaml`
- Step 4: Edit `src/samples.csv`
- Step 5: Run as follows
```bash
. bin/setup.sh
rake -m -j `gnproc` qc > qc.log 2>&1
```
- Step 6: Check `out/byGene/samples.xls`
- Step 7: Run as follows
```bash
. bin/setup.sh
rake gene > gene.log 2>&1
```
- Step 8: Check `out/byGene/diffexp.xls` and analyze more further!

