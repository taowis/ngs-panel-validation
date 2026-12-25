# 1. Data

## 1.1 Gene panel source

PanelApp Australia was chosen as the gene list because Australian diagnostic laboratories use it. The green (diagnostic grade) genes of three panels were taken: Breast Cancer (4375 v2.0), Ovarian Cancer (4374 v2.0) and Colorectal Cancer and Polyposis (4371 v2.1). The API responses are committed because the live API can change; the committed files are the record of the panel used.

## 1.2 Build and truth set

GRCh37 (hs37d5) was used, not GRCh38, because the Garvan HG001 capture BED is on GRCh37 and lifting a capture design over adds its own errors. Truth is NIST v4.2.1, the current GIAB small-variant benchmark for GRCh37.

## 1.3 Reference

The 1000 Genomes AWS copy of `hs37d5.fa.gz` is the original 2011 upload. EBI serves a 2017 recompression with a different `.gz` size and the same `.fai`, and was much slower. The 2011 file ends in an index block that gzip reports as trailing garbage (exit status 2), so the download script accepts exit 2 only when the decompressed FASTA has the size the `.fai` implies (3,189,750,467 bytes).

## 1.4 HG001 reads

Two Garvan exome libraries of HG001 (NIST7035, NIST7086), Nextera Rapid Capture Expanded Exome, HiSeq 2500, two lanes each, about 16 GB. Downloads from ftp-trace were slow from Sydney; GIAB's AWS mirror holds the same files at the same sizes and was about 50 times faster, so the FASTQ come from there.

## 1.5 Oslo exomes

To test the pipeline on another laboratory and capture kit, the Oslo University Hospital exomes of HG002 to HG005 were added (Agilent SureSelect V5, HiSeq 2500, one lane each). GIAB distributes only the laboratory's aligned, duplicate-marked BAMs, so the reads were taken back to FASTQ (name-collated, secondary and supplementary records dropped, unpaired reads set aside) and realigned by the pipeline from scratch. The reads are 2 x 126 bp, although the GIAB README says 150 bp. The plain target BED is not distributed with these data; the bait intervals with 50 bp added each side are, and were used as the capture. For HG002 to HG004 the `_noinconsistent` high-confidence BED was used, which leaves out sites inconsistent within the trio.

Running the four BAM to FASTQ conversions at the same time as a pipeline run exhausted the 16 GB of memory (entry 5.2).

## 1.6 Extra sources for report 03

ClinVar GRCh37 release 2026-10-19 for pathogenic sites; GIAB genome stratifications v3.6 for difficult regions; Oslo's own GATK calls (joint calls for the trio, single-sample for HG005) for the inter-laboratory comparison. Dated ClinVar releases move to `archive_2.0/<year>/` after a few weeks, so the download script tries the current folder first and then the archive.

## 1.7 dbSNP

dbSNP 138 from the GATK b37 resource bundle, because its contig names match hs37d5. NCBI's own GRCh37 VCFs are 25 GB with RefSeq contig names and downloaded at under 1 MB/s.

## 1.8 Manifest

Every downloaded file has a row in `data/MANIFEST.tsv` with URL, version, access date, md5 and size, and the download script checks them after every mode. All files matched.
