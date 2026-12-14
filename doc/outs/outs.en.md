# Outputs and Reports

> **Output scope**: Directory trees describe a typical completed run. Optional outputs depend on enabled modules and successful stages. Quality ranges below are interpretation guidance, not software pass/fail rules; use the configured thresholds and report status for this run.

Find output directories, file fields, and web report metrics by module. Independent pipeline runs write to `<outdir>/<name>/outs/`; Multi-omics (Multi) and C6 multiplexed workflows organize results hierarchically by modality and sample.

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scRNA Outputs Guide</span>
<span class="qs-card-desc">Gene expression matrices (MEX / H5 / H5AD), cell metadata, clustering, and HTML report</span>
<span class="qs-card-cmd">filtered_feature_bc_matrix.*</span>
</a>
<a class="qs-card mod-atac" href="scATAC.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scATAC Outputs Guide</span>
<span class="qs-card-desc">Chromatin accessibility peak matrices, Tabix-indexed fragments, cell QC, and HTML report</span>
<span class="qs-card-cmd">filtered_peak_bc_matrix.*</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scVDJ Outputs Guide</span>
<span class="qs-card-desc">TCR / BCR contig sequences, full-length annotations, clonotypes, and HTML report</span>
<span class="qs-card-cmd">filtered_contig_annotations.csv</span>
</a>
<a class="qs-card mod-multi" href="multi.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi Outputs Guide</span>
<span class="qs-card-desc">Cross-modality combined QC report and modularized directories (RNA / ATAC / VDJ)</span>
<span class="qs-card-cmd">&lt;name&gt;_multi_report.html</span>
</a>
<a class="qs-card mod-c6" href="c6.en.md">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Outputs Guide</span>
<span class="qs-card-desc">Pooled expression matrix, singlecell.csv.gz, per-sample outputs, and summary report</span>
<span class="qs-card-cmd">per_sample_outs/&lt;sample&gt;/</span>
</a>
</div>

---

## Universal Delivery Standards & Architecture

dnbc4tools follows unified data delivery standards and directory organization across all omics workflows:

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">1. Standard Output Hierarchy</span>
<span class="qs-guide-kicker">Rule 01 · Directory Layout</span>
<span class="qs-guide-body">
• <strong>Single-Modality</strong>: Writes to <code>&lt;outdir&gt;/&lt;name&gt;/outs/</code> with matrices, metrics, optional BAMs, and interactive HTML reports.<br>
• <strong>Multi-Omics (Multi)</strong>: Delivers <code>&lt;name&gt;_multi_report.html</code> in <code>outs/</code> and decouples modalities into <code>rna/</code>, <code>atac/</code>, <code>vdj-t/</code>, <code>vdj-b/</code>.<br>
• <strong>C6 Multiplexed</strong>: Combined report at <code>outs/&lt;name&gt;_multi_report.html</code>; pooled matrices in <code>outs/rna/</code> and per-sample outputs in <code>outs/rna/per_sample_outs/&lt;sample&gt;/</code>.
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">2. Matrix Format Standards</span>
<span class="qs-guide-kicker">Rule 02 · Matrices</span>
<span class="qs-guide-body">
• <strong>MEX</strong>: RNA uses <code>matrix.mtx.gz</code>, <code>barcodes.tsv.gz</code>, <code>features.tsv.gz</code>; ATAC uses <code>peaks.bed.gz</code> (see <a href="../io.en.md">loading guide</a>).<br>
• <strong>H5 (<code>*.h5</code>)</strong>: Single-file sparse matrix loaded rapidly via <code>Seurat::Read10X_h5()</code> or <code>scanpy.read_10x_h5()</code>.<br>
• <strong>H5AD (<code>*.h5ad</code>)</strong>: Count exports exclude clustering; read <code>analysis/QC_Cluster.h5ad</code> for downstream analysis. ATAC omits count H5AD.
</span>
</div>
<div class="qs-guide-card" id="3" markdown="0">
<span class="qs-guide-title">3. Cell Calling &amp; Filtering</span>
<span class="qs-guide-kicker">Rule 03 · Cell Calling</span>
<span class="qs-guide-body">
• <code>singlecell.csv</code> / <code>singlecell.csv.gz</code> logs all candidate droplets/beads including ambient noise and zero-UMI rows.<br>
• <strong>Universal Rule</strong>: Filter RNA/ATAC/C6 cells via <code>is_cell_barcode</code> (<code>1</code> or <code>True</code>); filter VDJ contigs via <code>is_cell</code> and deduplicate by barcode.
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">4. Metric Summary Format</span>
<span class="qs-guide-kicker">Rule 04 · Metrics</span>
<span class="qs-guide-body">
• <code>metrics_summary.xls</code> uses the <code>.xls</code> suffix for spreadsheet preview, but is actually <strong>tab-separated plain text (TSV)</strong>.<br>
• <strong>Loading</strong>: Use <code>read.delim("metrics_summary.xls", check.names = FALSE)</code> in R (never <code>readxl</code>) and <code>pd.read_csv("metrics_summary.xls", sep="\t")</code> in Python.
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">5. BAM &amp; Adaptive Indexing</span>
<span class="qs-guide-kicker">Rule 05 · BAM &amp; Index</span>
<span class="qs-guide-body">
• <strong>Delivery Flags</strong>: scRNA, scATAC, and C6 CRISPR all generate BAM by default (skip with <code>--no_bam</code> or <code>[crispr] no_bam,true</code>); C6 <code>[rna] no_bam</code> defaults to <code>false</code>.<br>
• <strong>Indexes &amp; Tags</strong>: Selects CSI when max contig exceeds <code>2^29</code> bases, else BAI; cDNA carries UMI tags like <code>UB</code> and merged-cell <code>CB</code>.
</span>
</div>
</div>

---

## Modality Highlights & Caveats Quick Reference

Different modalities involve specific biological mechanisms and data structures. The table below summarizes key downstream considerations with links to dedicated sections:

| Modality / Workflow | Key Caveats & Best Practices | See Section |
| :--- | :--- | :--- |
| **scRNA** | • Matrices feature UMI deduplication and conflict resolution for multi-gene mapping UMIs.<br>• Multiple beads per droplet are merged into Cell IDs formatted as `CELL<ID>_N<count>`. | [scRNA Feature Matrices](scRNA.en.md#feature-matrix-files) |
| **scATAC** | • **Crucial**: Peak matrices count 9-bp shifted **cutsites**, whereas cell QC metrics (FRIP/TSS) are based on **unique fragments**; never use matrix column sums as fragment sequencing depth.<br>• BAM is generated by default (skip with `--no_bam`); `singlecell.csv` includes `peak_region_cutsites`; 3.2 `matrix.mtx.gz` uses single space delimiters. | [scATAC Fragments & Peaks](scATAC.en.md#atac-fragment-and-peak-files) |
| **scVDJ** | • Primary downstream entry point is `filtered_contig_annotations.csv` (excluding non-productive and ambient noise).<br>• AIRR standard file (`airr_annotations.tsv`) loads directly into `scRepertoire`/`immunarch`.<br>• `--beadstrans` maps cell identifiers for RNA association; contig tables remain one-to-many per cell. | [scVDJ Assembly & Annotation](scVDJ.en.md#vdj-assembly-and-annotation-files) |
| **C6 Multiplexed** | • The pooled matrix under `outs/rna/` retains raw counts and does not include joint clustering/UMAP.<br>• Demultiplexed outputs live in `outs/rna/per_sample_outs/<sample>/`; when `[crispr]` is enabled, separate guide matrices and perturbation DE outputs are written to `outs/crispr/`.<br>• Preserve barcode suffixes to prevent cross-sample collisions. | [C6 Deliverables Guide](c6.en.md#detailed-deliverables) |
| **Multi-Omics (Multi)** | • Modularized directories (`rna/`, `atac/`, `vdj-t/`, `vdj-b/`) enable standalone analysis and cross-modality studies.<br>• `logs/run_manifest.json` tracks execution and resume cache status. | [Multi-Omics Detailed Outputs](multi.en.md#detailed-file-description) |
