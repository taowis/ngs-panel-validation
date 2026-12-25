# 1. Data

Reconstructed from `scripts/00_download.sh`, `data/README.md` and `data/MANIFEST.tsv`.

Each mode of `scripts/00_download.sh` downloads one group of files, skips files already present, and ends by running `scripts/check_manifest.py`, which checks every file present against the md5 and size in `data/MANIFEST.tsv`. URLs are pinned to fixed releases inside the script.

### 1.1 PanelApp Australia panels

Env: system python3 (stdlib only).

```bash
cd "$REPO"
scripts/00_download.sh panelapp
```

Output: `data/panels/panelapp/panel_4375_v2.0.json` (Breast Cancer), `panel_4374_v2.0.json` (Ovarian Cancer), `panel_4371_v2.1.json` (Colorectal Cancer and Polyposis).
Notes: the responses are committed and are the record; the API can change, so rerun only to update the panel. Source: `https://panelapp-aus.org/api/v1/panels/<id>/?version=<version>`.

### 1.2 Annotation, HG001 capture BED and HG001 truth set

```bash
scripts/00_download.sh panel
```

Downloads:

- `data/reference/Homo_sapiens.GRCh37.87.gtf.gz` from `https://ftp.ensembl.org/pub/grch37/release-87/gtf/homo_sapiens/`
- `data/raw/nexterarapidcapture_expandedexome_targetedregions.bed.gz` from `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/NA12878/Garvan_NA12878_HG001_HiSeq_Exome/`
- `data/truth/HG001_GRCh37_1_22_v4.2.1_benchmark.vcf.gz`, `.vcf.gz.tbi` and `.bed` from `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/NA12878_HG001/NISTv4.2.1/GRCh37/`

Check: `check_manifest.py` reports every file OK.

### 1.3 Reference genome and indexes

```bash
scripts/00_download.sh reference
```

Downloads `hs37d5.fa.gz` from the 1000 Genomes AWS mirror (`https://1000genomes.s3.amazonaws.com/technical/reference/phase2_reference_assembly_sequence/`), then builds, in `data/reference/`:

```bash
gzip -dc data/reference/hs37d5.fa.gz > data/reference/hs37d5.fa || [ $? -eq 2 ]
[ "$(wc -c < data/reference/hs37d5.fa | tr -d ' ')" = 3189750467 ]
samtools faidx data/reference/hs37d5.fa
gatk CreateSequenceDictionary -R data/reference/hs37d5.fa
bwa index data/reference/hs37d5.fa
rtg format -o data/reference/hs37d5.sdf data/reference/hs37d5.fa
```

Check: the decompressed FASTA is 3,189,750,467 bytes; md5 of `hs37d5.fa.gz` is `a07c7647c4f2e78977068e9a4a31af15` and of `hs37d5.fa` is `12a0bed94078e2d9e8c00da793bbc84e`.
Notes: gzip exits with status 2 on this file (trailing index block); the size check is what decides that the output is complete.

### 1.4 HG001 exome reads

```bash
scripts/00_download.sh reads
```

Downloads 8 FASTQ files (about 16 GB) to `data/raw/`: libraries `NIST7035_TAAGGCGA` and `NIST7086_CGTACTAG`, lanes `L001` and `L002`, `R1` and `R2`, from `https://giab.s3.amazonaws.com/data/NA12878/Garvan_NA12878_HG001_HiSeq_Exome/`.
Notes: the same files are on ftp-trace; the AWS mirror was used because it was about 50 times faster from Sydney.

### 1.5 HG002 to HG005 exomes from Oslo, and their truth sets

```bash
scripts/00_download.sh oslo
```

Downloads to `data/raw/oslo/`, from `https://giab.s3.amazonaws.com/data/<trio>/<genome>/OsloUniversityHospital_Exome/`:

- the four duplicate-marked BAMs, `151002_7001448_0359_AC7F6GANXX_Sample_<genome>-EEogPU_v02-KIT-Av5_<index>_L008.posiSrt.markDup.bam` (about 38 GB);
- the SureSelect V5 bait list with 50 bp added, `wex_Agilent_SureSelect_v05_b37.baits.slop50.merged.list`.

Truth sets to `data/truth/`: `<genome>_GRCh37_1_22_v4.2.1_benchmark.vcf.gz` and `.tbi`, and the high-confidence BED (`_noinconsistent.bed` for HG002 to HG004, the plain `.bed` for HG005).

Two files are derived inside the same mode:

```bash
d=data/raw/oslo
grep -v '^@' $d/wex_Agilent_SureSelect_v05_b37.baits.slop50.merged.list \
  | awk 'BEGIN { OFS = "\t" } { print $1, $2 - 1, $3 }' | gzip -n > $d/sureselect_v5_b37.baits.slop50.bed.gz

for bam in $d/*_L008.posiSrt.markDup.bam; do
  g=$(basename $bam | sed -E 's/.*Sample_(HG00[0-9]).*/\1/')
  samtools collate -@ 4 -u -O -T $d/tmp_$g $bam \
    | samtools fastq -@ 4 -n -F 0x900 -1 $d/${g}_R1.part.fastq.gz -2 $d/${g}_R2.part.fastq.gz \
        -0 /dev/null -s $d/${g}_singletons.fastq.gz -
  mv $d/${g}_R1.part.fastq.gz $d/${g}_R1.fastq.gz
  mv $d/${g}_R2.part.fastq.gz $d/${g}_R2.fastq.gz
done
```

Output: `data/raw/oslo/sureselect_v5_b37.baits.slop50.bed.gz` and `<genome>_R1.fastq.gz`, `<genome>_R2.fastq.gz` for each genome. Singletons are written aside and not used.
Notes: on a 16 GB machine run the four conversions one at a time and not while the pipeline is aligning (analysis log 5.2). The derived FASTQ are not in the manifest; the BAMs are.

### 1.6 ClinVar, GIAB stratifications and Oslo's own calls

```bash
scripts/00_download.sh extra
```

Downloads:

- `data/reference/clinvar_20261019.vcf.gz` and `.tbi` from `https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh37/` (the script falls back to `archive_2.0/2026/` once the release has been moved there);
- six GIAB v3.6 GRCh37 stratification BEDs to `data/reference/stratifications/`: all difficult regions and its complement, low mappability with segmental duplications, homopolymers (>= 7 bp or imperfect >= 11 bp, slop 5), segmental duplications, GC below 25% or above 65% (slop 50);
- Oslo's GATK calls, `HG002-HG003-HG004.jointVC.filter.vcf` and `HG005.singleSampleVC.filter.vcf`, to `data/raw/oslo/`.

### 1.7 dbSNP 138

```bash
scripts/00_download.sh dbsnp
```

Downloads `dbsnp_138.b37.vcf.gz` and `.tbi` (about 1.5 GB) from the GATK b37 resource bundle, `https://storage.googleapis.com/gcp-public-data--broad-references/hg19/v0/`, to `data/reference/`.
Notes: used only for run QC (stage 6).

### 1.8 Check everything

```bash
python3 scripts/check_manifest.py
```

Check: every file listed in `data/MANIFEST.tsv` that is present matches its md5 and size.
