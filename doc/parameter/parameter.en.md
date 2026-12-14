# Parameter Overview

Find commands, configuration specifications, and default parameter settings by module. Each module documentation page provides complete parameter quick references, detailed options, and full CLI help.

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA Parameters</span>
<span class="qs-card-desc">Single-cell RNA (3' / 5') profiling, reference building, and batch scripts</span>
<span class="qs-card-cmd">rna run / mkref / multi</span>
</a>
<a class="qs-card mod-atac" href="scATAC.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC Parameters</span>
<span class="qs-card-desc">Chromatin accessibility analysis, Chromap index building, and batch scripts</span>
<span class="qs-card-cmd">atac run / mkref / multi</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.en.md">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">VDJ Parameters</span>
<span class="qs-card-desc">Full-length TCR/BCR immune repertoire assembly and clonotype profiling</span>
<span class="qs-card-cmd">vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi Parameters</span>
<span class="qs-card-desc">Simultaneous multi-modal analysis (RNA + ATAC + VDJ) and combined report</span>
<span class="qs-card-cmd">multi run (sectioned CSV)</span>
</a>
<a class="qs-card mod-c6" href="c6.en.md">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Parameters</span>
<span class="qs-card-desc">Sample Barcode demultiplexing, per-sample calling, and optional [crispr]</span>
<span class="qs-card-cmd">multi run ([samples])</span>
</a>
<a class="qs-card mod-tools" href="tools.en.md">
<span class="qs-card-top"><span class="doc-module-tag">Tools</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Tools</span>
<span class="qs-card-desc">GTF processing, BAM-to-FASTQ, chromosome splitting, FASTQ slicing, and pairing check</span>
<span class="qs-card-cmd">mkgtf / bam2fastq / fqsubC4</span>
</a>
</div>

## Entry Point Recommendations

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Entry 01 · Single</span>
<span class="qs-guide-title">Individual Sample Analysis</span>
<span class="qs-guide-body">For an independent library, run the corresponding module command directly (e.g., <code>rna run</code>, <code>atac run</code>, <code>vdj run</code>).</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Entry 02 · Batch</span>
<span class="qs-guide-title">Batch Script Generation</span>
<span class="qs-guide-body"><code>rna multi</code> and <code>atac multi</code> generate standalone per-sample shell scripts in the working directory from a TSV list; verify before launching.</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Entry 03 · Multi / C6</span>
<span class="qs-guide-title">Multi-Omics &amp; Multiplexing</span>
<span class="qs-guide-body">Use <code>multi run</code> with a sectioned CSV: declare <code>[rna]</code>, <code>[atac]</code>, <code>[vdj-*]</code> for multi-modal assays, and add <code>[samples]</code> (plus optional <code>[crispr]</code>) for C6.</span>
</div>
</div>

## Key Configuration Principles

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Rule 01 · Defaults</span>
<span class="qs-guide-title">Default Values</span>
<span class="qs-guide-body">Omitted options adopt recommended pipeline defaults. Note that not all options accept the explicit literal string <code>auto</code>.</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Rule 02 · Types</span>
<span class="qs-guide-title">Parameter Types</span>
<span class="qs-guide-body">CLI boolean switches are flags that take no values (e.g., <code>--no_bam</code>, <code>--end5</code>), whereas Multi CSV booleans must be explicitly written as <code>true</code> or <code>false</code>.</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">Rule 03 · Precedence</span>
<span class="qs-guide-title">Precedence &amp; Overrides</span>
<span class="qs-guide-body">In multi-sample and multi-omics runs, when sample-level overrides conflict with global settings, the inheritance rules defined in each module's parameter page apply.</span>
</div>
</div>
