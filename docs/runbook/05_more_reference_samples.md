# 5. More reference samples (report 03)

Reconstructed from `docs/reports/03-more-reference-samples/` (README, plan, run record) and the shell drivers used to queue the jobs.

### 5.1 Write the plan

Manual step, before any of these samples is run.

1. Write `docs/reports/03-more-reference-samples/plan.md`: samples, regions, analyses 1 to 3 and how each result will be read; analyses 4 to 8 added while the Oslo BAMs were still downloading, before any sample was run.
2. Add per-genome parameters, so the pipeline commands for HG001 stay as in 26941b8: `config/params/<genome>.yaml` (samplesheet, capture BED, evaluable BED, truth VCF and BED, output folder; `downsample: "20,30,50,75"` for HG002 only) and `config/samplesheet.<genome>.csv`.
3. Merge before step 5.2.

### 5.2 Run v2 on each genome

Commit: cb514bc for HG003 and HG002, a14ed93 for HG005 and HG004 (same pipeline code as 26941b8). Env: ngs-panel-validation. Inputs from 1.5.

```bash
cd "$REPO"
nohup scripts/run_genomes.sh HG003 HG002 HG005 HG004 > results_v2_genomes.log 2>&1 < /dev/null &
```

For each genome `run_genomes.sh` builds the evaluable region (2.2), writes the commit to the first line of `results_v2_<genome>/pipeline_info/run.log`, then runs

```bash
caffeinate -i nextflow run workflow/main.nf -profile local -resume -ansi-log false -params-file config/params/<genome>.yaml
```

Output: `results_v2_HG002/` to `results_v2_HG005/`. For HG002 the pipeline also runs MEAN_DEPTH and DOWNSAMPLE (samtools, fixed seed) to 20x, 30x, 50x and 75x over the capture, and calls, filters and scores each level.
Check: no failed task; HG002 has 178 tasks including the depth levels, the others 37 each.
Notes: on 16 GB, convert each genome's BAM to FASTQ (1.5) only after the previous genome has finished BWA_MEM (MARKDUP submitted), and keep one heavy job at a time. After an interruption, rerun the interrupted genome first (`-resume` picks up the latest session), then the ones not yet run.

### 5.3 Analysis 1: each genome against the criteria

Reconstructed from the script usage note (several results folders go into one set of tables).

```bash
python scripts/02_report.py --name 03-more-reference-samples \
    --results results_v2_HG002 results_v2_HG003 results_v2_HG004 results_v2_HG005
```

Output in `docs/reports/03-more-reference-samples/`: `accuracy.tsv` (including the HG002 depth levels), `coverage_by_gene.tsv`, `low_coverage_regions.tsv`, `acceptance_checks.tsv`, `between_library.tsv`.

Steps 5.4 to 5.9 were run one after another, one vcfeval at a time.

### 5.4 Diagnosis of each genome

```bash
for g in HG002 HG003 HG004 HG005; do
  tb=data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark_noinconsistent.bed
  [ -f "$tb" ] || tb=data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark.bed
  python scripts/03_diagnose.py --name 03-more-reference-samples --results results_v2_$g --samples $g \
    --truth data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark.vcf.gz --truth-bed $tb \
    --capture data/raw/oslo/sureselect_v5_b37.baits.slop50.bed.gz --tag $g
done
```

Output: `diagnosis_false_negatives.<genome>.tsv`, `diagnosis_snv_filter_rules.<genome>.tsv`, `diagnosis_indel_false_positives.<genome>.tsv`.

### 5.5 Analyses 2 and 5: pooled panel accuracy and depth

```bash
python scripts/06_pooled.py
```

Inputs: `accuracy.tsv` of this report, and of report 02 for HG001 (NIST7035_run1).
Output: `pooled_panel_accuracy.tsv`, `pooled_panel_inputs.tsv`, `depth_downsampling.tsv`.

### 5.6 Analysis 4: ClinVar pathogenic sites

```bash
python scripts/07_clinvar_sites.py --clinvar data/reference/clinvar_20261019.vcf.gz
```

Output: `clinvar_sites_summary.tsv`, `clinvar_sites_by_gene.tsv`, `clinvar_sites_below_20x.tsv`.

### 5.7 Analysis 6: difficult regions and PMS2

```bash
python scripts/08_strata.py
```

Inputs: the stratification BEDs from 1.6 and each genome's BAM and VCF.
Output: `strata_accuracy.tsv` (5 genomes x 6 strata x 2 variant types = 60 rows), `pms2.tsv`.
Notes: the read counts over PMS2 and MLH1 scan each whole BAM, so this is the slowest step.

### 5.8 Analysis 7: identity, sex and trio

```bash
python scripts/09_identity.py
```

Output: `identity.tsv`, `sex_check.tsv`, `trio_mendelian.tsv`.

### 5.9 Analysis 8: the sequencing laboratory's calls

```bash
python scripts/10_interlab.py
```

Inputs: Oslo's VCFs from 1.6.
Output: `interlab_accuracy.tsv`, `interlab_concordance.tsv`.

### 5.10 Analysis 3: independent check of change 02

```bash
for g in HG002 HG003 HG004 HG005; do
  tb=data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark_noinconsistent.bed
  [ -f "$tb" ] || tb=data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark.bed
  python scripts/04_split_eval.py --set all --candidates v1 B --pipeline-filter B \
    --results results_v2_$g --samples $g --tag $g \
    --truth data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark.vcf.gz --truth-bed $tb \
    --capture data/raw/oslo/sureselect_v5_b37.baits.slop50.bed.gz \
    --panel-evaluable data/panels/panel_evaluable.$g.bed \
    --out docs/reports/03-more-reference-samples
done
```

Output: `all_candidates.<genome>.tsv`.
Check: the script refilters the calls with B and stops unless that reproduces the pipeline's v2 output exactly.

### 5.11 Check the outputs by content

Manual step. Exit codes in the queue log were not reliable, so each table was checked by content:

1. No error in the logs.
2. Row counts as expected (for example 60 rows in `strata_accuracy.tsv`).
3. In each `diagnosis_false_negatives.<genome>.tsv`, the classes sum to the allele-mode false negatives in that genome's vcfeval summary.
4. The v2 rows of `all_candidates.<genome>.tsv` give the same counts as the pipeline's vcfeval in `accuracy.tsv`.
5. `pooled_panel_inputs.tsv` equals the panel rows of `accuracy.tsv` here and in report 02.
