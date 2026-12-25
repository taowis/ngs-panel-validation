# 3. Initial validation (report 01)

## 3.1 Acceptance criteria

The criteria in `config/acceptance.yaml` were written and merged before the first run, so the bar could not be moved after seeing results: SNV and indel sensitivity and precision of 0.99 in the panel and exome-wide (0.95 for exome indels), genotype concordance 0.99, panel bases at >= 20x of 0.98, identical records when the same data are run twice, between-library concordance 0.99, and change-control rules for later changes (no criterion that passed may fail, no drop above 0.005).

## 3.2 Pipeline v1 run

BWA-MEM 0.7.19, GATK 4.6.2.0 HaplotypeCaller, GATK's generic hard filters, run on the laptop. The run stopped once and was resumed with `-resume`. No task failed. NIST7035 was processed twice as separate samples to test within-run reproducibility.

## 3.3 Result: v1 fails

- Panel SNV sensitivity 50/53 (NIST7035) and 51/53 (NIST7086), below 0.99. Panel SNV precision 1.000 and genotype concordance 1.000 pass.
- Exome SNV sensitivity 0.844 and 0.849, precision 0.983. Exome indel sensitivity 0.754 to 0.768, precision 0.768 to 0.771.
- Panel bases at >= 20x 0.845 and 0.861.
- Within-run: 102,862 records each, identical md5. Pass.
- Between-library concordance 0.896 exome, 0.944 panel. Fail.

## 3.4 Diagnosis

The failures have three separate causes, and only the first is a fault of the pipeline.

1. The SNP hard filter removes true calls. All three panel SNVs missed in NIST7035 (5:80168937 in MSH3, 17:41245237 in BRCA1, 17:59763465 in BRIP1) were called with the right genotype and then filtered, each on SOR > 3 alone. Exome-wide, 3,354 of the 7,003 missed SNVs were called and filtered, 2,796 failed only the SOR rule, and 2,551 of those were homozygous ALT. At a homozygous site there are no reference reads, so SOR measures only the strand balance of the ALT reads, which in this capture is often one-sided.
2. The data are shallow. Mean depth over the capture is 47x and 51x, far below a diagnostic panel. 3,426 missed SNVs and 811 of 881 missed indels were not called at all and sit below 20x. 19% of the panel is not in the capture design; MSH2, EPCAM, CHEK2, TP53 and AXIN2 have the lowest fraction at 20x (0.59 to 0.74).
3. Indel false positives are mostly homopolymer errors: 566 of 793 in NIST7035 are 1 bp insertions or deletions next to a homopolymer of 8 bp or more, a known error of PCR-amplified libraries.

## 3.5 Decision

v1 is not validated. The SOR rule is a pipeline fault and can be changed under change control (stage 4). Depth and capture cannot be fixed in the pipeline. The explanation that the remaining exome-wide failures come from the data was later found to be incomplete (entry 5.12).
