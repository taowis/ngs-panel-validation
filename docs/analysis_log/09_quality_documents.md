# 9. Quality documents

No runbook stage: these are documents, not analyses. They are logged here because they record decisions taken from the results above.

## 9.1 SOPs

SOP-01 covers running the pipeline, the checks before results are used, validation and change control; it was written alongside reports 01 and 02 and extended by reports 04 (run QC ranges, section 7) and 03 (reporting limits, section 2). SOP-02 covers verifying an update to an externally supplied pipeline and was first used in report 05. The second-person review the SOPs ask for was done by the author alone; this is a stated limit, not a laboratory procedure.

## 9.2 Mappings to NPAAC and ISO 15189

Each requirement of the NPAAC MPS requirements and each relevant clause of ISO 15189:2022 is marked covered, partly covered or not covered, with the evidence. Clauses that need a laboratory (personnel competence, internal audit, management review, external quality assessment) are marked not covered. Clause 8.4 (records) was later lowered from covered to partly: the raw data are not retained (they can be downloaded again from `data/MANIFEST.tsv`) and no retention period has been set.

## 9.3 Risk register

18 failure modes of the bioinformatics steps, each scored for severity, occurrence and detection, with the control in place. Actions are required when the score is 40 or more, or severity is 5 with detection 4 or more. R06 (reads from PMS2CL placed on PMS2) met that rule at 5 x 3 x 4 = 60. Its action was to write the PMS2 and segmental duplication limits into SOP-01 section 2 as reporting limits and require a pseudogene-aware method such as long-range PCR for any PMS2 result; SOP-01 v1.4 adds this and a check in section 7.5 that marks every PMS2 call. R06 was rescored to 5 x 3 x 2 = 30 and the action closed. Detection was scored 2 rather than 1 because the check is manual and the confirming method needs a laboratory. Still open: R05 (flag homopolymer indels) and R16 (validate HGVS descriptions). R01 needs an independent genotype at sample receipt, which only a laboratory can provide.

## 9.4 Nonconformities

Four faults found during the work, each with cause, corrective action and a check of effectiveness:

- NC-01: the SOR rule of the SNP hard filter removed true variants (entry 3.4). Corrected by change 02 and confirmed on independent genomes (entry 5.10). Closed.
- NC-02: report 01 gave an incomplete cause for the exome-wide failures (entry 5.12). Report 03 measures accuracy by difficult region. Open: stratified accuracy is not yet a required step of a validation in SOP-01 section 8, and effectiveness can only be shown at the next validation.
- NC-03: pipeline runs lost to memory exhaustion (entry 5.2). One heavy job at a time, process memory set close to real peaks, executor limited to 9 GB, memory monitor during long jobs. Every later run completed. Closed.
- NC-04: VCFEVAL can overwrite its truth input (entry 8.1). No result affected. The fix renames the working copies; it edits workflow logic, so it needs change control. Open.
