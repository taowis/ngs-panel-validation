# 7. DeepVariant update (report 05)

## 7.0 Why this test

Laboratories increasingly run calling on platforms they did not write (SOPHiA DDM, Illumina DRAGEN) and receive new versions from the supplier. Those need a licence, so DeepVariant stood in for them: versioned images with a trained model inside that the laboratory cannot see or change. SOP-02 was written to verify such an update from the exported VCFs only.

HG003 was chosen because DeepVariant's WES models for 1.9 and 1.10 were trained on HG001, HG002, HG004, HG005, HG006 and HG007 but never on HG003, so scoring on HG002 would flatter both versions.

DeepVariant was first pulled with Docker on the laptop. The 1.9.0 image unpacked to 10.3 GB, leaving 1.8 GB free with 14 GB of swap in use, and the image is x86-64 only, so it would have run under emulation. It was removed without being run and the work moved to NCI Gadi. No result came from the laptop attempt.

## 7.1 and 7.2 Inputs

The v2 HG003 BAM from report 03 cut to the merged SureSelect capture (194,819 intervals, 70.6 Mb): 6,456,911,851 bytes, md5 `eb143f82979327c136c077015d537d96`, the same on both sides after transfer.

## 7.4 Images and reference on Gadi

Images pulled for 1.9.0 and 1.10.0; their digests are in `data/MANIFEST.tsv`. hs37d5 downloaded again on Gadi and checked against the manifest md5s.

## 7.5 Runs

Each version run twice, on different nodes, all jobs exit 0, 44.5 service units in all. The two runs of each version gave identical VCFs (same md5 of the whole file and of the records), so any difference between versions is real and not run-to-run noise.

## 7.6 Model files

The WES model weights (`variables` files) have the same md5 in both images; `saved_model.pb`, `fingerprint.pb` and the example-info file differ. The model was re-exported but not retrained, so for exome data 1.10.0 is the same model with different post-processing.

## 7.8 Evaluation

Accuracy is identical in every cell: panel SNV 72/72 with 1 false positive, panel indels 3/3 with none, exome SNV sensitivity 0.9897 and precision 0.9970, exome indel 0.9145 and 0.9649. The project's GATK v2 calls on the same BAM gave exactly report 03's HG003 figures, which confirms the evaluation is the same as before. No PASS call in the panel targets differs (82 PASS records in each).

The first evaluation showed one fewer PASS record in the exome region with every accuracy figure unchanged. vcfeval ignores records with a reference or missing genotype, so it could not show what had changed. A fifth rule was added to `12_external_update.py` to compare all records, PASS or not. Of 101,297 records in each file, positions, alleles, QUAL, genotype and every FORMAT value are identical; 595 differ only in FILTER:

- 581 records with genotype `./.` changed from RefCall to NoCall. The VCF headers of both versions describe NoCall as "Site has depth=0", yet these sites have depth 2 to 972 (median 53). A laboratory that counts NoCall sites as coverage failures would see 581 apparent zero-depth sites per exome after the update.
- 14 homozygous reference records changed from PASS to RefCall. A downstream step that takes FILTER = PASS as "variant present" without reading the genotype would have reported these sites with 1.9.0.

The 1.10.0 release notes say nothing about FILTER labels.

## 7.10 Decision and deviations

Accepted: every change-control rule passes and no call changed. The FILTER relabelling would be raised with the supplier and any QC rule that reads NoCall checked before release. Deviations from SOP-02, recorded in the report: SOP-02 was written during this work, so its change plan was not merged before the runs (the candidates were fixed in advance and no selection among them was made); the release notes were read after the first evaluation; rule 5 was added after the first evaluation.

Limits: one genome, one kit; three truth panel indels; a quiet update, so this shows the procedure working, not a hard case. Report 02 is the example of a change that alters calls.
