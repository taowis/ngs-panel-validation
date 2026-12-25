# 7. DeepVariant update on NCI Gadi (report 05)

Reconstructed from `docs/reports/05-deepvariant-update/run_record.md`, `scripts/gadi/` and the report README. Procedure: SOP-02. DeepVariant images are x86-64 only, so the runs were on NCI Gadi; everything else was on the laptop. Project and user on Gadi are masked as `xx12` and `yyy123`.

### 7.1 Make the capture BED

Env: ngs-panel-validation. Local.

```bash
cd "$REPO"
mkdir -p work_dv
gzip -dc data/raw/oslo/sureselect_v5_b37.baits.slop50.bed.gz | cut -f1-3 | sort -k1,1 -k2,2n | bedtools merge > work_dv/capture.HG003.bed
```

Check: 194,819 intervals (70.6 Mb); md5 `0b098edf5a2cf50728a38f058b6a65fc`.

### 7.2 Cut the HG003 BAM to the capture

```bash
samtools view -M -L work_dv/capture.HG003.bed -b -o work_dv/HG003.capture.bam results_v2_HG003/bam/HG003.md.bam
samtools index work_dv/HG003.capture.bam
md5 work_dv/HG003.capture.bam        # md5sum on Linux
```

Input: the v2 HG003 BAM from 5.2.
Check: 6,456,911,851 bytes, md5 `eb143f82979327c136c077015d537d96`.

### 7.3 Copy scripts and inputs to Gadi

```bash
scripts/gadi/sync.sh push
```

Copies `scripts/gadi/`, the capture BED, the BAM and its index, and `hs37d5.fa.fai` to `$BASE`.
Check: on Gadi, `md5sum $BASE/inputs/HG003.capture.bam` gives the md5 in 7.2.

### 7.4 Fetch the images and the reference on Gadi

On Gadi, in `$BASE`:

```bash
qsub scripts/gadi/fetch.pbs
```

copyq job: pulls `docker://google/deepvariant:1.9.0` and `:1.10.0` to `images/deepvariant_<version>.sif` and downloads hs37d5.
Check: the job checks `hs37d5.fa.gz` and `hs37d5.fa` against the md5s in 1.3; image md5s go to `logs/images.md5`. Image digests are in `data/MANIFEST.tsv`.

### 7.5 Run each version twice

On Gadi, in `$BASE`:

```bash
for v in 1.9.0 1.10.0; do
  for r in run1 run2; do
    qsub -v VERSION=$v,RUN=$r,REGIONS=inputs/capture.HG003.bed scripts/gadi/deepvariant.pbs
  done
done
```

Each job: normal queue, 16 CPUs, 64 GB, `run_deepvariant --model_type=WES --num_shards=16`, output `results/deepvariant_<version>_<run>/HG003.vcf.gz`.
Check: every job exits 0 (`qstat -xf <job>` or the `dv.o<job>` file); job IDs and service units are in `run_record.md`.

### 7.6 Compare the WES model files in the two images

On a Gadi login node, in `$BASE`. Reconstructed; the output format matches `gadi/wes_model_md5.txt`.

```bash
module load singularity
for v in 1.9.0 1.10.0; do
  echo "== $v"
  singularity exec images/deepvariant_$v.sif sh -c 'cd /opt/models/wes && find . -type f | sort | xargs md5sum'
done > logs/wes_model_md5.txt
```

### 7.7 Bring the results back

Local:

```bash
scripts/gadi/sync.sh pull
```

Output: VCFs, logs, run information and PBS output in `work_dv/gadi/`.
Check: within a version the two `HG003.vcf.gz` have the same md5 (values in `run_record.md`).

### 7.8 Evaluate the update

Env: ngs-panel-validation. Local.

```bash
R=work_dv/gadi/results
python scripts/12_external_update.py --genome HG003 \
    --before 1.9.0=$R/deepvariant_1.9.0_run1/HG003.vcf.gz,$R/deepvariant_1.9.0_run2/HG003.vcf.gz \
    --after 1.10.0=$R/deepvariant_1.10.0_run1/HG003.vcf.gz,$R/deepvariant_1.10.0_run2/HG003.vcf.gz \
    --context gatk_v2=results_v2_HG003/vcf/HG003.vcf.gz \
    --out docs/reports/05-deepvariant-update
```

Output in `docs/reports/05-deepvariant-update/`: `accuracy.tsv`, `repeatability.tsv`, `change_control.tsv`, `panel_discordant_calls.tsv`, `record_differences.tsv`.
Check: the `gatk_v2` rows equal report 03's HG003 rows.

### 7.9 Copy the run records into the report

```bash
mkdir -p docs/reports/05-deepvariant-update/gadi
cp work_dv/gadi/dv*.o* docs/reports/05-deepvariant-update/gadi/
for d in work_dv/gadi/results/deepvariant_*; do
  n=${d##*/deepvariant_}
  cp $d/run_info.txt docs/reports/05-deepvariant-update/gadi/run_info.$n.txt
  gzip -c $d/run_deepvariant.log > docs/reports/05-deepvariant-update/gadi/run_deepvariant.$n.log.gz
done
cp work_dv/gadi/logs/images.md5 work_dv/gadi/logs/wes_model_md5.txt docs/reports/05-deepvariant-update/gadi/
```

Reconstructed from the file names in `docs/reports/05-deepvariant-update/gadi/`. Mask the project and user names in the PBS output before committing.

### 7.10 Read the release notes and write up

Manual step. Read `https://github.com/google/deepvariant/releases/tag/v1.10.0` and the DeepVariant WES training data page (linked in `data/README.md`), then write the report and `run_record.md`.
