# Preprocessing and Analysis Protocol

1. [[Typical protocol|Protocol#typical-protocol]]

## Typical protocol

- Step 1: Build indexes of reference genome and transcriptome, like as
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