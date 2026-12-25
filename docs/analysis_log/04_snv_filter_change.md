# 4. SNV filter change (report 02)

## 4.1 Plan before any candidate was run

Two candidates only: A keeps the SOR rule except for homozygous ALT calls; B removes the SOR rule from the SNP filter. The indel filter is not touched. The hypothesis came from the whole exome, so it is not independent of any test set; what the split keeps independent is the choice between candidates and the decision to accept. Development set: odd autosomes, NIST7035_run1 only, used once to choose. Test set: even autosomes, all runs, used once after the choice. Panel targets were removed from both, because the panel misses motivated the change. Selection rule: higher SNV F-measure, provided precision is no more than 0.005 below v1. The plan was merged before step 4.2.

## 4.2 Development set

| Candidate | SNV sensitivity | SNV precision | F |
|---|---|---|---|
| v1 | 0.8404 | 0.9820 | 0.9057 |
| A | 0.8959 | 0.9826 | 0.9373 |
| B | 0.9005 | 0.9809 | 0.9389 |

B has the higher F, and its precision is 0.0011 below v1, inside the 0.005 allowed. B was selected as the plan required. Indel results were the same for all three.

## 4.3 and 4.4 Pipeline v2

The SOR term was removed from the SNP_HARD expression and the pipeline rerun into `results_v2/`. Alignment, duplicate marking, calling and coverage came from the Nextflow cache; only filtering and later steps reran.

## 4.5 Test set

SNV sensitivity rose from 0.8471 to 0.9064 (NIST7035) and from 0.8515 to 0.9115 (NIST7086). SNV precision fell by 0.0014 to 0.0017, about 50 more false positives against about 1,250 more true positives per run. Indel figures were identical. NIST7035_run2 was identical to run1.

## 4.6 v2 against the criteria

Panel SNV sensitivity 53/53 in both libraries (95% CI 0.932 to 1.000), precision 1.000. Exome SNV sensitivity 0.903, precision 0.981. Between-library concordance rose to 0.927 exome and 0.982 panel. Exome indels and panel coverage unchanged. The panel SNV criteria now pass on the point estimate, but 53 variants still cannot show 0.99 on the lower bound.

## 4.7 Change-control rules

All four hold. No criterion that passed in v1 fails in v2 (ten checks). The largest drop on the test set is 0.0017. Within-run records are still identical. Rule 1 had to be read as "no criterion that passed in v1 fails in v2", because v1 itself failed several criteria; this reading was written into the plan in advance.

## 4.8 Review of the changed panel calls

19 rows over 7 positions, every one going from filtered in v1 to PASS in v2; no call lost and no genotype changed. Six agree with the truth genotype: the three original misses, two POLE calls and one BRCA2 call outside the capture design. The seventh, NF1 17:29553485 G>A 1/1 in NIST7035, is outside the high-confidence region. It is a confident call (QD 31, MQ 60, 40 ALT reads, no REF reads), and NIST7086 calls it 1/1 PASS in both versions, so there is no evidence of an error; on a live test it would go to the usual review of calls outside validated regions.

Decision: change 02 accepted and v2 becomes the default. This is not a claim that v2 meets the acceptance criteria; exome-wide sensitivity, indels, coverage and between-library concordance still fail.
