# 8. Test data and CI

## 8.1 Test data

A small data set was built so the whole pipeline can run end to end on a laptop or a CI runner, for CI and for checking an installation. The pipeline calls every chromosome 1 to 22, X and Y, so the test reference keeps those 24 contig names, each holding one window of hs37d5 (1.4 Mb in all): a panel gene with 5 kb either side where the chromosome has one, else 30 kb around a capture interval. Reads are the Garvan pairs with both mates in a window, about 60,000 pairs per library, duplicates kept so MarkDuplicates has work to do. It tests that the pipeline runs and gives the same calls; it is not a validation.

A fault was found while building it. VCFEVAL writes its working copy of the truth set to `truth.vcf.gz` in the task directory; when the input truth file had that same name, the copy was written through the staged link and overwrote the input. The real truth files have other names, so no earlier run was affected. The test truth files are named `HG001_test_truth.*` for this reason.

## 8.2 and 8.3 Local runs

The test data were run in the conda environment and in a locally built linux/amd64 image under Docker (emulated on the arm64 laptop). Every check matched `tests/expected/test_run.tsv` in both, so the container gives the same calls as the environment used for reports 01 to 04. Paths with spaces caused no problem.

## 8.4 CI

GitHub Actions runs the test data under Docker and under Apptainer on every pull request. Both pass. A change that is meant to alter calls will fail the test; under SOP-01 section 9 it gets its own plan and report, and the expected values are updated in the same pull request with the reason.
