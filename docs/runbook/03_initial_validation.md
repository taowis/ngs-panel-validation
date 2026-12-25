# 3. Initial validation (report 01)

Reconstructed from `docs/reports/01-initial-validation/README.md`, the script usage notes and the project notes.

### 3.1 Fix the acceptance criteria

Manual step, before any result exists.

1. Write `config/acceptance.yaml`: thresholds for panel and exome SNV and indel sensitivity, precision and genotype concordance, panel bases at >= 20x, within-run and between-library reproducibility, and the change-control rules.
2. Commit and merge it before the first pipeline run.

### 3.2 Run pipeline v1 on HG001

Commit: 50fc13e. Env: ngs-panel-validation.

```bash
cd "$REPO"
nextflow run workflow/main.nf -profile local
```

If the run stops, rerun the same command with `-resume`.

Inputs: `config/samplesheet.csv` (NIST7035 twice, as `NIST7035_run1` and `NIST7035_run2`, and NIST7086, two lanes each), paths and parameters from `nextflow.config`.
Output: `results/`: `bam/`, `vcf/`, `vcfeval/`, `coverage/`, `reproducibility/`, `pipeline_info/` (trace, report and run log).

Processes, in order (`workflow/main.nf`):

| Process | Core command |
|---|---|
| PREP_REGIONS | capture and evaluable BEDs for calling and scoring |
| BWA_MEM | `bwa mem -K 100000000 -Y` per lane, piped to `samtools sort` |
| MARKDUP | `gatk MarkDuplicates`, lanes of a sample merged |
| HAPLOTYPECALLER | `gatk HaplotypeCaller` per chromosome over the capture BED |
| GATHER_FILTER | `bcftools concat`, then `bcftools filter` with GATK's generic hard-filter thresholds (SNP_HARD, INDEL_HARD) |
| VCFEVAL | `rtg vcfeval` against the truth, panel and exome regions, SNV and indel, genotype and allele mode |
| COVERAGE | `mosdepth` over the panel targets and capture |
| WITHIN_RUN | records of `NIST7035_run1` and `NIST7035_run2` compared |
| BETWEEN_LIBRARY | NIST7035 against NIST7086 at positions >= 20x in both |

Check: no failed task in `results/pipeline_info/trace.tsv`.

### 3.3 Score the run against the criteria

```bash
python scripts/02_report.py --name 01-initial-validation
```

Output in `docs/reports/01-initial-validation/`: `accuracy.tsv` (with 95% Wilson intervals), `coverage_by_gene.tsv`, `low_coverage_regions.tsv`, `within_run.NIST7035_run1_vs_NIST7035_run2.tsv`, `between_library.tsv`, `acceptance_checks.tsv`.

### 3.4 Diagnose the failures

```bash
python scripts/03_diagnose.py --name 01-initial-validation
```

Output: `diagnosis_false_negatives.tsv` (each miss classed as filtered or not called, and by depth), `diagnosis_snv_filter_rules.tsv` (which hard-filter rules removed each filtered true SNV), `diagnosis_indel_false_positives.tsv` (false indels by length and neighbouring homopolymer).

### 3.5 Write up

Manual step. `docs/reports/01-initial-validation/README.md` written from the tables above; merged with `03_diagnose.py` in one pull request.
