# 8. Test data and CI

Reconstructed from `tests/README.md`, `tests/make_test_data.py` and `.github/workflows/test.yml`.

### 8.1 Build the test data

Env: ngs-panel-validation. Needs the full HG001 inputs (1.2 to 1.4) and the `results_v2/` BAMs (4.4).

```bash
cd "$REPO"
python3 tests/make_test_data.py
```

Output: `tests/data/` (24 one-window contigs of hs37d5, about 60,000 read pairs per Garvan library, capture, panel and truth files shifted to the windows, `samplesheet.csv`). Committed, so CI does not need the full data. Rerunning gives the same files.

### 8.2 Run the pipeline on the test data

```bash
tests/prepare_ref.sh
nextflow run workflow/main.nf -profile local,test
```

With the container instead of conda:

```bash
docker build -t ngs-panel-validation:local .
docker run --rm -u $(id -u):$(id -g) -e HOME=/tmp -v "$PWD":"$PWD" -w "$PWD" ngs-panel-validation:local tests/prepare_ref.sh
nextflow run workflow/main.nf -profile docker,test --container ngs-panel-validation:local
```

Output: `results_test_data/`.

### 8.3 Compare with the expected results

```bash
python3 tests/check_test_run.py
```

Check: every check matches `tests/expected/test_run.tsv` (no failed task, md5 of each sample's VCF records, vcfeval counts for each sample, region, type and mode, within-run comparison).
Notes: after an accepted change that alters calls, `python3 tests/check_test_run.py --write` updates the expected values in the same pull request.

### 8.4 CI

`.github/workflows/test.yml` runs 8.2 and 8.3 under Docker and under Apptainer on every pull request and push to main, with Nextflow 25.04.6 and an image built from the `Dockerfile`. Nothing to run by hand.
