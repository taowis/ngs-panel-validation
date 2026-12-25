# 6. Run QC (report 04)

## 6.1 Why and what

The NPAAC requirements ask for run QC metrics with acceptable ranges and an action when a run falls outside them (S6.6, S6.7). SOP-01 section 7 had identity, sex, duplicate rate and coverage checks but no ranges. Metrics were measured on six samples: NIST7035_run1, NIST7086_run1 and HG002 to HG005. NIST7035_run2 was left out because it is the same FASTQ as run1 and its BAM was not kept.

Results: mapped 99.72 to 99.88%; duplicates 11.3% for the Nextera libraries and 4.2 to 5.7% for SureSelect; Ti/Tv 2.40 to 2.44; SNVs in dbSNP 97.9 to 98.5%. The SureSelect data give about 30% more SNVs from a larger capture (70.6 Mb with 50 bp added, against 62.1 Mb) and more depth at its edges. HG005 has a lower het/hom ratio (1.34 against 1.56 to 1.65), consistent with Han Chinese ancestry.

## 6.2 Cross-checks

SNV and indel counts and Ti/Tv agree with `bcftools stats` for HG002 and NIST7035_run1. For HG005 all 60,874 SNVs matched to dbSNP have the called allele among the record's alleles.

## 6.3 Ranges

One set of ranges per assay, since depth, duplicates and variant counts depend on the kit and laboratory. These are reference ranges and so come from the data, unlike the acceptance criteria, which were fixed beforehand. Each limit is the observed value widened by a stated rule, on the side that matters.

## 6.4 Check

All six samples are within range, as they must be by construction. Altered values in a copy of the table were flagged, which tests the check itself.

Limits: two to four samples per assay, and the two Nextera samples are one person. The ranges are provisional and should be reset from routine runs, for example after 20 per assay. Samples of African ancestry carry more variants and heterozygous sites and could fall outside the variant count and het/hom ranges while being correct. dbSNP contains variants from earlier studies of these cell lines, so the dbSNP share may be higher than for patients.

## 6.5 SOP

SOP-01 section 7 now requires the check and states the action when a metric is out of range.
