# 4. SNV filter change (report 02)

Reconstructed from `docs/reports/02-snv-filter-change/`, the script usage notes and the project notes. Procedure: SOP-01 section 9.

### 4.1 Write the change plan

Manual step, before any candidate is run.

1. Write `docs/reports/02-snv-filter-change/plan.md`: reason, the two candidates, the data split (development set odd autosomes, test set even autosomes, panel targets removed from both), the selection rule and the acceptance rules.
2. Add `scripts/04_split_eval.py` with the candidate filter expressions written into it (`SNP_RULES`: v1, A, B).
3. Merge both in one pull request (PR #6) before step 4.2.

### 4.2 Choose between the candidates on the development set

Env: ngs-panel-validation. Uses the v1 calls in `results/vcf/`.

```bash
cd "$REPO"
python scripts/04_split_eval.py --set dev --candidates v1 A B --samples NIST7035_run1
```

Output: `docs/reports/02-snv-filter-change/dev_candidates.tsv` (SNV and indel sensitivity, precision and F per candidate).
Check: the v1 row reproduces the pipeline's own filtering (the script stops if it does not).

### 4.3 Make the chosen candidate the pipeline default

Manual step. In `workflow/main.nf`, process GATHER_FILTER, change the SNP_HARD expression of `bcftools filter`

from `TYPE="snp" && (INFO/QD<2 || INFO/FS>60 || INFO/MQ<40 || INFO/MQRankSum<-12.5 || INFO/ReadPosRankSum<-8 || INFO/SOR>3)`
to `TYPE="snp" && (INFO/QD<2 || INFO/FS>60 || INFO/MQ<40 || INFO/MQRankSum<-12.5 || INFO/ReadPosRankSum<-8)`.

The indel filter is not changed. Commit: 26941b8 (pipeline v2).

### 4.4 Rerun the pipeline as v2

Commit: 26941b8.

```bash
nextflow run workflow/main.nf -profile local -resume --outdir results_v2
```

Output: `results_v2/`. Alignment, duplicate marking, calling and coverage come from the Nextflow cache of 3.2 (same inputs and code); GATHER_FILTER and everything after it rerun.

### 4.5 Test set, v1 against v2

```bash
python scripts/04_split_eval.py --set test --dirs results results_v2
```

Output: `docs/reports/02-snv-filter-change/test_pipeline.tsv`.

### 4.6 Score v2 against the criteria

```bash
python scripts/02_report.py --name 02-snv-filter-change --results results_v2
```

Output in `docs/reports/02-snv-filter-change/`: `accuracy.tsv`, `coverage_by_gene.tsv`, `low_coverage_regions.tsv`, `within_run.NIST7035_run1_vs_NIST7035_run2.tsv`, `between_library.tsv`, `acceptance_checks.tsv`.

### 4.7 Apply the change-control rules

```bash
python scripts/05_change_control.py --before-report docs/reports/01-initial-validation \
    --after-report docs/reports/02-snv-filter-change --before results --after results_v2
```

Output: `change_control.tsv` (one row per rule) and `panel_discordant_calls.tsv` (every PASS call inside the panel targets that differs between v1 and v2).

### 4.8 Review the discordant panel calls and decide

Manual step. Each row of `panel_discordant_calls.tsv` checked against the truth genotype and the read evidence in the VCF (AD, QD, MQ), with the other library's call for comparison. Decision and review written in `docs/reports/02-snv-filter-change/README.md`.
