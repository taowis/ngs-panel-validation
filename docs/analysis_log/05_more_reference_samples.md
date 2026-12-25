# 5. More reference samples (report 03)

## 5.1 Plan

Report 02 left two questions: 53 panel SNVs are too few to show 0.99, and report 01's explanation of the exome-wide failures (depth and capture) was an explanation, not a test. Four GIAB genomes from a second laboratory with a different kit and higher depth answer both, and also check change 02 on data that played no part in choosing it. Analyses 1 to 3 were fixed first; analyses 4 to 8 (ClinVar sites, depth series, difficult regions and PMS2, identity, the laboratory's own calls) were added while the BAMs were still downloading, before any sample had been run. Copy number and low allele fraction variants were left out: GIAB has no exome-scale copy number truth, and a germline panel does not report low allele fractions.

The only code changes were a read-group sample name taken from a parameter and one parameter file per genome; with default parameters the HG001 commands are unchanged.

## 5.2 Runs and the two interruptions

The first attempt ran HG003 through the pipeline while the other three BAMs were being converted to FASTQ. The laptop ran out of memory and every job stopped: HG003 at BWA_MEM, three conversions partial. Partial FASTQ and temporary files were deleted and the work restarted with one heavy job at a time: each genome's conversion started only after the previous genome had finished BWA_MEM, with a memory monitor running throughout.

Later the HG005 BWA_MEM task, Nextflow and the queue were terminated (SIGTERM, exit 143) during a period of memory pressure. HG005's FASTQ were intact; the queue was restarted for HG005 then HG004, detached from the login session. The run queue was also paused once so the project folder could be renamed, with HG002 left running; the rename happened after HG002's outputs had been written.

All four runs finished with no failed task (HG002 178 tasks including the depth levels, the others 37). In both interruptions the stopped tasks were rerun from their inputs and no partial file was used, so no effect on the results is expected.

Mean depth over the capture: 140x (HG002), 120x (HG003), 132x (HG004), 114x (HG005).

## 5.3 Analysis 1: each genome against the criteria

Panel SNV sensitivity passes in every genome (63/63, 72/72, 59/59, 69/69), but no single genome's lower bound reaches 0.99. Panel SNV precision fails in HG002 (0.969) and HG003 (0.973). Exome SNV sensitivity 0.979 to 0.982 and indel sensitivity 0.894 to 0.938 fail, although the data are two to three times deeper than HG001. Panel bases at >= 20x 0.974 to 0.976, just below 0.98. Reproducibility is not assessable: one library and one run per genome.

The panel false calls: an adjacent SNV pair in PMS2 (7:6026707 and 7:6026708, about 19% ALT reads, QD 5.4, MQ 57) in HG002 and HG003 is the only reason panel SNV precision fails. Low allele fraction, two changes side by side and reduced mapping quality are what PMS2CL reads look like on PMS2. The pair is in the father and son but not the mother, so it may be a sequence difference carried by the family; only a PMS2-specific method could settle it. The panel indel false calls are all at homopolymers of 14 bp or more at low depth, and at two of three positions the truth has an indel there too.

## 5.4 Diagnosis

Of HG002's 1,005 missed SNVs, 426 were called and filtered, mostly by MQ < 40, and 579 were not called. 459 misses are below 20x despite a mean of 140x, so the low depth is local. 221 of 372 false indels are 1 bp deletions next to homopolymers of 8 bp or more, the pattern seen in report 01. The other genomes look the same.

## 5.5 Analyses 2 and 5: pooled panel accuracy and depth

Over five genomes no panel SNV is missed: 316/316 (95% CI 0.988 to 1.000), precision 0.988, all four false positives being the PMS2 pair. The 316 are only 116 distinct variants because the trio shares alleles, so the interval is optimistic. Panel indels: 7 of 11 found, 7 false; five distinct truth indels are too few to say anything.

`06_pooled.py` failed on the first attempt because `bcftools query` has no variant-type option. It was fixed and rerun before any of its output was used.

Depth series on HG002: panel SNVs are all found from 30x (62/63 at 20x). Exome SNV sensitivity is 0.920 at 20x, 0.952 at 30x, 0.972 at 50x, 0.978 at 75x and 0.981 at 140x, so it stops rising at about 75x and the remaining misses are not a matter of depth. Even at 140x, 2.4% of panel bases are below 20x: the coverage criterion depends on how evenly the kit covers the panel as much as on depth. The criterion was not changed, as the plan required.

## 5.6 Analysis 4: ClinVar pathogenic sites

38,833 pathogenic or likely pathogenic sites up to 50 bp in the panel targets (820 longer records left out). At >= 20x: 0.871 and 0.886 for the HG001 libraries, 0.981 to 0.983 for HG002 to HG005. Lowest genes on the Oslo data: PMS2 (0.77 to 0.81 of 884 sites), CHEK2 (0.88 to 0.89 of 1,005), NF1 (0.93 to 0.94 of 5,488). This is coverage at the positions that matter most, not accuracy; the variants are not present in these genomes.

## 5.7 Analysis 6: difficult regions and PMS2

This step found where report 01 went wrong. Outside GIAB's difficult regions (about 78% of the evaluable exome) SNV sensitivity is 0.996 to 0.998 and indel sensitivity 0.991 to 0.994, passing the exome criteria in every genome. In segmental duplications (3.5%) SNV sensitivity is 0.743 to 0.760; in homopolymers indel sensitivity is 0.796 to 0.912. For HG001 the same split gives 0.926 outside difficult regions, so for the Garvan data shallow depth is real and adds to the difficult-region losses.

PMS2: 0.77 to 0.79 of the coding sequence at >= 20x and 13 to 14% of reads at MAPQ < 20 (17% in HG001), against 0.995 to 0.996 and 0% for MLH1. This is a limit of short reads, not something a filter can fix.

The read counts over PMS2 and MLH1 scan each whole BAM, which made this the slowest step.

## 5.8 Analysis 7: identity

Each sample agrees best with its own truth set (0.987 to 0.993 for the Oslo samples, 0.94 for HG001) and at 0.33 to 0.42 with unrelated genomes; HG002 agrees at 0.55 to 0.60 with each parent. Inferred sex matches for all six samples. In the trio, at positions >= 20x in all three, 0.66% of SNV sites and 7.9% of indel sites are Mendelian inconsistent; the indel figure reflects the homopolymer errors.

## 5.9 Analysis 8: the sequencing laboratory's calls

Oslo's GATK calls with VQSR, scored over the same region, have lower SNV sensitivity (0.954 to 0.956 against 0.979 to 0.982 here) and higher SNV precision (0.998 to 0.999 against 0.993 to 0.994). This pipeline finds 1,360 to 1,550 more true SNVs per genome and makes 250 to 310 more false SNV calls. Indels are close. The two agree on 0.966 to 0.969 of SNV sites. No gap points to a fault in this pipeline, and the laboratory's own calls also fail the exome criteria. The Oslo calls were made in 2015 with the tools of that time.

## 5.10 Analysis 3: change 02 on independent data

Exome SNV sensitivity rose by 4 to 5 points in every genome (for example HG002 0.9385 to 0.9814), precision fell by at most 0.0003, and v2 recovered four panel SNVs that v1 would have missed: 17:33433487 (RAD51D), 7:6038722 (PMS2), 2:47693959 (MSH2) and 17:59763114 (BRIP1). Each is homozygous ALT with no reference reads, QD 28 to 34, MQ 60, and failed only SOR > 3, the same pattern as the HG001 misses. Change 02 is confirmed.

## 5.11 Output checks

The exit codes in the queue log were not reliable, because they were taken after another command had run, so every output was checked by content: no errors in the logs apart from the first `06_pooled.py` attempt; expected row counts (60 strata rows); diagnosis classes summing to each genome's allele-mode false negatives; the v2 rows of analysis 3 equal to the pipeline's own vcfeval; pooled inputs equal to the panel rows of `accuracy.tsv` here and in report 02. All matched.

## 5.12 Conclusion

Report 01's statement that the remaining exome-wide failures need data at diagnostic depth was incomplete: at diagnostic-like depth the failures remain and sit in segmental duplications, low-mappability regions and homopolymers. Report 01 was left as written and corrected here (nonconformity NC-02). Report 03 changes nothing in the pipeline or criteria. Three possible changes, each needing its own plan:

1. Judge exome-wide accuracy outside the difficult regions and report the difficult strata separately, with a written reason, without presenting it as the pipeline improving.
2. Exclude or flag the PMS2 region covered by PMS2CL. Done later as a reporting limit in SOP-01 (entry 9.3).
3. Flag indels next to homopolymers of 8 bp or more for confirmation. Not done.
