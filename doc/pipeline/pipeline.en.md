# Pipeline Overview

Choose a workflow based on your assay and sequencing design.

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA Pipeline</span>
<span class="qs-card-desc">cDNA/oligo QC → Alignment & UMI counting → Cell calling → Clustering & report</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="scATAC.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC Pipeline</span>
<span class="qs-card-desc">Fragment processing → Bead merging → Peak calling & matrix → Cell QC & clustering</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">V(D)J Pipeline</span>
<span class="qs-card-desc">QC → De novo assembly → Annotation & filtering → Clonotypes & report</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi-omics Pipeline</span>
<span class="qs-card-desc">CSV configuration → Modality dispatch → Result archiving → Combined report</span>
<span class="qs-card-cmd">dnbc4tools multi run</span>
</a>
<a class="qs-card mod-c6" href="c6.en.md">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Multiplexed Pipeline</span>
<span class="qs-card-desc">Shared library → Sample Barcode demultiplexing → Per-sample delivery (optional CRISPR)</span>
<span class="qs-card-cmd">multi run + [samples]</span>
</a>
</div>

## Workflow Selection

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Case 01 · Single-Omics</span>
<span class="qs-guide-title">Independent Single-Omics</span>
<span class="qs-guide-body">Run the respective pipeline directly (<code>scRNA</code>, <code>scATAC</code>, or <code>scVDJ</code>). VDJ accepts an optional RNA <code>singlecell.csv</code> via <code>--beadstrans</code>; omitting it automatically enables <code>keep_all_cells</code>.</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Case 02 · Multi-Modal</span>
<span class="qs-guide-title">Multi-omics (Multi)</span>
<span class="qs-guide-body">When RNA, ATAC, or VDJ data are generated for the same sample, use a single sectioned CSV file with <code>multi run</code> to orchestrate modules and generate a combined report.</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Case 03 · Multiplexed</span>
<span class="qs-guide-title">C6 Multiplexed RNA (&amp; CRISPR)</span>
<span class="qs-guide-body">For pooled Sample Barcode libraries, configure <code>[samples]</code> (default <code>read_order,R2R1</code>) to automate demultiplexing and per-sample delivery; add <code>[crispr]</code> for joint protospacer calling and sSeq perturbation DE.</span>
</div>
</div>
