# Runbook

Every command and manual step of the analysis, in the order it was done, from setting up the environment to the tables in `docs/reports/`. Following these files from the top reproduces every report. What was found and decided at each step is in `docs/analysis_log/`, with the same numbering.

These files were reconstructed from the scripts, the report READMEs, the two run records (`docs/reports/03-more-reference-samples/run_record.md`, `docs/reports/05-deepvariant-update/run_record.md`) and the shell drivers used to queue the report 03 jobs. Where a command was rebuilt rather than copied from a record, the step says so and gives a check against a committed output.

## Stages

| File | Stage | Report |
|---|---|---|
| [`01_data.md`](01_data.md) | Download and check every input, build the reference indexes | |
| [`02_panel.md`](02_panel.md) | Build the panel BED files from PanelApp Australia and Ensembl | |
| [`03_initial_validation.md`](03_initial_validation.md) | Run pipeline v1 on HG001, score it, diagnose the failures | 01 |
| [`04_snv_filter_change.md`](04_snv_filter_change.md) | Choose, apply and accept the SNV filter change (v2) | 02 |
| [`05_more_reference_samples.md`](05_more_reference_samples.md) | Run v2 on HG002 to HG005 and the eight analyses of report 03 | 03 |
| [`06_run_qc.md`](06_run_qc.md) | Run-level QC metrics and ranges | 04 |
| [`07_deepvariant_update.md`](07_deepvariant_update.md) | Verify DeepVariant 1.9.0 to 1.10.0 on NCI Gadi under SOP-02 | 05 |
| [`08_test_data_ci.md`](08_test_data_ci.md) | Build the small test data set and run the CI check | |

The full pipeline steps are in `workflow/main.nf`; the README has a diagram.

## One-time setup

```bash
git clone https://github.com/taowis/ngs-panel-validation.git
cd ngs-panel-validation
REPO=$(pwd)

conda env create -f environment.yml     # the env path must not contain spaces
conda activate ngs-panel-validation
nextflow -version                        # Nextflow is installed separately; CI uses 25.04.6
```

Tool versions are pinned in `environment.yml`: BWA 0.7.19, samtools, bcftools and htslib 1.24, GATK 4.6.2.0, mosdepth 0.3.14, RTG Tools 3.13, bedtools 2.31.1, Python 3.10. The Docker image (`Dockerfile`, linux-64 lock in `containers/`) holds the same tools; with it, use `-profile docker` or `-profile apptainer` in place of `-profile local`.

All commands below are run from `$REPO` with the environment active, unless a step says otherwise.

Variables used in the stage files:

| Variable | Meaning |
|---|---|
| `$REPO` | the clone of this repository |
| `$BASE` | the work folder on NCI Gadi for report 05, `/scratch/xx12/yyy123/ngs-panel-validation` (project and user masked; replace with your own) |

Machine used for reports 01 to 04: an Apple M4 laptop with 10 cores and 16 GB of memory, Nextflow local executor. Resource limits are in `nextflow.config`. On 16 GB only one heavy job (alignment, BAM to FASTQ conversion, vcfeval) should run at a time; see the analysis log, entry 5.2.

## Inputs and outputs that are not committed

Raw data, references and truth sets (`data/raw/`, `data/reference/`, `data/truth/`) are downloaded in stage 1 and listed with URL, version, md5 and size in `data/MANIFEST.tsv` and `data/README.md`. Pipeline outputs (`results*/`) and the report 05 VCFs (`work_dv/`) are not committed; the tables built from them are in `docs/reports/`.
