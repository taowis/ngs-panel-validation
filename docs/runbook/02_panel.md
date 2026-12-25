# 2. Panel

Reconstructed from `scripts/01_build_panel.py` and `data/panels/`.

### 2.1 Panel targets and the HG001 evaluable region

Env: ngs-panel-validation.

```bash
cd "$REPO"
python3 scripts/01_build_panel.py
```

Inputs (defaults of the script): the PanelApp responses from 1.1, the Ensembl GRCh37.87 GTF, the Nextera capture BED and the HG001 truth set from 1.2.
Output in `data/panels/`:

- `panel_genes.tsv`: the 31 green genes of the three panels, with Ensembl IDs;
- `panel_targets.bed` and `panel_targets_by_gene.bed`: the CDS blocks of every protein-coding transcript of those genes, 20 bp added each side (`--pad 20`), merged;
- `panel_evaluable.bed`: panel targets intersected with the capture and the HG001 high-confidence regions;
- `panel_summary.tsv`: per gene, target, captured, high-confidence and evaluable bp, and truth SNVs and indels in the evaluable region.

Check: `panel_summary.tsv` has 31 gene rows and a TOTAL row: 126,839 target bp, 100,666 evaluable bp, 53 truth SNVs, 0 truth indels.
Notes: these files are committed.

### 2.2 Evaluable regions for HG002 to HG005

Done inside `scripts/run_genomes.sh` before each genome's run (stage 5); the equivalent command for one genome is:

```bash
g=HG002
python3 scripts/01_build_panel.py --tag $g \
  --capture data/raw/oslo/sureselect_v5_b37.baits.slop50.bed.gz \
  --truth-bed data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark_noinconsistent.bed \
  --truth-vcf data/truth/${g}_GRCh37_1_22_v4.2.1_benchmark.vcf.gz
```

For HG005 the truth BED is `data/truth/HG005_GRCh37_1_22_v4.2.1_benchmark.bed`. The values come from `config/params/<genome>.yaml`.

Output: `data/panels/panel_evaluable.<genome>.bed` and `panel_summary.<genome>.tsv`. The panel targets do not change.
