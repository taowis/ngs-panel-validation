# 6. Run QC (report 04)

Reconstructed from `docs/reports/04-run-qc/README.md` and `scripts/11_run_qc.py`.

### 6.1 Measure the metrics

Env: ngs-panel-validation. Inputs: the duplicate-marked BAMs, MarkDuplicates metrics, mosdepth output and VCFs in `results_v2/` and `results_v2_HG002/` to `results_v2_HG005/`; dbSNP 138 from 1.7.

```bash
cd "$REPO"
python scripts/11_run_qc.py
```

Output: `docs/reports/04-run-qc/run_qc.tsv`, one row per sample (NIST7035_run1, NIST7086_run1, HG002 to HG005).
Notes: NIST7035_run2 is the same FASTQ as run1 and its BAM was not kept, so it is not in the table.

### 6.2 Cross-check the counts

Manual step. SNV and indel counts and Ti/Tv of HG002 and NIST7035_run1 were compared with `bcftools stats` and agree with `run_qc.tsv`. The exact commands were not kept; `11_run_qc.py` selects PASS records inside the capture with `bcftools view -f PASS -R` and splits them with `bcftools norm -m- -f hs37d5.fa` before counting, and a cross-check has to select records the same way. For HG005, every SNV counted as in dbSNP was checked to have the called allele among the dbSNP record's alleles (60,874 SNVs).

### 6.3 Set the ranges

Manual step. Write `config/run_qc.yaml`: one set of ranges per assay (Nextera, SureSelect V5), each limit the observed value widened by the rule stated in the file's header, on the side that matters.

### 6.4 Check the samples against the ranges

```bash
python scripts/11_run_qc.py --recheck
```

Output: the check column of `run_qc.tsv` filled in.
Check: all six samples within range. Then alter values in a copy of the table and rerun with `--out <copy> --recheck`; the altered metrics must be flagged.

### 6.5 Update SOP-01

Manual step. SOP-01 section 7 requires the check and says what to do when a metric is out of range.
