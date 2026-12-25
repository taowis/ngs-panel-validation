# 2. Panel

## 2.1 Panel targets and evaluable region

The three PanelApp panels give 31 green genes, including BRCA1, BRCA2, PALB2, MLH1, MSH2, MSH6, PMS2, APC and TP53. Targets are the CDS blocks of the protein-coding transcripts with 20 bp each side, 126,839 bp in all.

Accuracy can only be measured where the capture covers the target and GIAB is confident, so the panel evaluable region is targets & capture & high-confidence: 100,666 bp for HG001. Two findings came out of this step:

- 19% of the panel's padded coding sequence (24,477 of 126,839 bp) is not in the Nextera capture design. This later limits panel coverage in report 01.
- The HG001 evaluable region holds 53 truth SNVs and no truth indels. Even 53/53 gives a lower 95% Wilson bound of about 0.93, so HG001 alone cannot show the 0.99 sensitivity target and cannot test panel indels at all. This is the main reason more genomes were added in report 03.

## 2.2 Evaluable regions for HG002 to HG005

Built per genome with that genome's capture and truth BED. The panel targets are the same for every genome. The SureSelect bait intervals with 50 bp added are wider than the Nextera targeted regions, so more target flank is included, where depth falls off.
