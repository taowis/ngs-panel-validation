# Analysis log

What was done, found, went wrong and was decided at each stage, in the order of the work. Entries carry the numbers of the matching steps in `docs/runbook/`, so the two can be read side by side. The reports in `docs/reports/` give the full figures and tables; this log keeps the reasoning and the problems met along the way.

Reconstructed from the reports, plans, run records and the notes kept during the work.

| File | Stage |
|---|---|
| [`01_data.md`](01_data.md) | Data |
| [`02_panel.md`](02_panel.md) | Panel |
| [`03_initial_validation.md`](03_initial_validation.md) | Initial validation (report 01) |
| [`04_snv_filter_change.md`](04_snv_filter_change.md) | SNV filter change (report 02) |
| [`05_more_reference_samples.md`](05_more_reference_samples.md) | More reference samples (report 03) |
| [`06_run_qc.md`](06_run_qc.md) | Run QC (report 04) |
| [`07_deepvariant_update.md`](07_deepvariant_update.md) | DeepVariant update (report 05) |
| [`08_test_data_ci.md`](08_test_data_ci.md) | Test data and CI |
| [`09_quality_documents.md`](09_quality_documents.md) | SOPs, mappings, risk register, nonconformities |

## Open items

- Two changes proposed at the end of report 03 have not been made: judging exome-wide accuracy outside the GIAB difficult regions, and flagging indels next to homopolymers of 8 bp or more (entry 5.12).
- Nonconformities NC-02 and NC-04 are open (entry 9.4).
- Panel indel calling is untested in practice: five distinct truth indels over five genomes (entry 5.5).
- Copy number, structural variants and low allele fraction variants are out of scope (entry 5.1).
