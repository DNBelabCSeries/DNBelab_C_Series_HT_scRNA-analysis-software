# Quick Start Guide

This guide provides end-to-end operational walkthroughs for the DNBelab C Series™ single-cell analysis suite (`dnbc4tools`).

## Choose a Workflow <a id="choose-workflow"></a>

Click a card below to jump directly to the corresponding workflow:

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="#single-cell-rna-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Single-Cell RNA Analysis</span>
<span class="qs-card-desc">3′ / 5′ transcriptomic quantification, EmptyDrops cell calling, and clustering</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="#single-cell-atac-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Single-Cell ATAC Analysis</span>
<span class="qs-card-desc">Chromatin accessibility alignment, cutsite peak calling, and QC</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="#single-cell-vdj-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Single-Cell V(D)J Analysis</span>
<span class="qs-card-desc">Full-length TCR / BCR de novo assembly, annotation, and clonotypes</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="#integrated-multi-omics-analysis">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Integrated Multi-Omics</span>
<span class="qs-card-desc">Unified RNA + ATAC + VDJ orchestration and cross-modality reporting</span>
<span class="qs-card-cmd">dnbc4tools multi run --csv multi.config.csv</span>
</a>
<a class="qs-card mod-c6" href="#c6-multi-sample-analysis">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 Multiplexed RNA (&amp; CRISPR)</span>
<span class="qs-card-desc">Sample Barcode demultiplexing, per-sample delivery, and optional guide capture</span>
<span class="qs-card-cmd">dnbc4tools multi run --csv sample.config.csv</span>
</a>
<a class="qs-card mod-tools" href="#batch-script-generation">
<span class="qs-card-top"><span class="doc-module-tag">Batch</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Batch Script Generation</span>
<span class="qs-card-desc">Generate standalone per-sample shell scripts in the working directory</span>
<span class="qs-card-cmd">dnbc4tools &lt;rna/atac&gt; multi</span>
</a>
</div>

---

## Prerequisites {#prerequisites}

<div class="doc-callout doc-callout-info" markdown="block">
<strong>Before you begin:</strong>
<ul style="margin-bottom: 0;">
  <li><strong>Environment & Paths</strong>: Ensure software installation is verified (see <a href="./installation.html">Installation Guide</a>). Replace placeholder paths like <code>$dnbc4tools</code>, <code>/test/data/...</code>, and <code>/database/...</code> with actual paths on your system.</li>
  <li><strong>Output Directory</strong>: By default, a task directory named after <code>--name</code> is created under the current working directory (results saved in <code>./&lt;name&gt;/outs/</code>). You can also explicitly specify a custom output root via <code>--outdir</code>.</li>
</ul>
</div>

<div class="qs-subhead" id="file-naming-conventions" markdown="block"><code>--fastqs</code> Directory Auto-Detection Rules</div>

When using directory-based input via `--fastqs <dir>`, the pipeline automatically scans the folder and pairs paired-end reads matching the following patterns:

| Read End | Match Pattern | Example Filenames |
| :--- | :--- | :--- |
| **Read 1 (R1)** | Contains `_R1_`, `_R1`, `_1`, or `_read1` | `sample_R1.fastq.gz`, `sample_1.fq.gz`, `sample_R1_001.fastq.gz` |
| **Read 2 (R2)** | Contains `_R2_`, `_R2`, `_2`, or `_read2` | `sample_R2.fastq.gz`, `sample_2.fq.gz`, `sample_R2_001.fastq.gz` |

* **Supported Extensions**: `.fastq.gz`, `.fq.gz`, `.fastq`, `.fq`
* **Explicit File Arguments Bypass Naming Restrictions**: If files are provided via explicit flags (e.g., `--fastq1/--fastq2` or RNA `--cDNAfastq1/2`, `--oligofastq1/2`), file names do not need to follow these patterns, but the list ordering between paired reads must match strictly.

---

## Single-Cell RNA Analysis {#single-cell-rna-analysis}

Designed for standard single-sample 3′ or 5′ single-cell transcriptomic profiling and clustering.

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-prepare-reference" markdown="block">Build Reference Genome</div>

Skip this step if a compatible reference already exists. `mkref --genomeDir /database/scRNA` creates a species subdirectory (e.g., `/database/scRNA/Homo_sapiens`); pass that species directory to `run --genomeDir`.

=== "Human (GRCh38)"

    ```bash
    # 1. Download GENCODE annotation and genomic FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/GRCh38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/gencode.v32.primary_assembly.annotation.gtf.gz

    # 2. Decompress files
    gzip -d GRCh38.primary_assembly.genome.fa.gz
    gzip -d gencode.v32.primary_assembly.annotation.gtf.gz

    # 3. Filter GTF and generate STAR genome index
    $dnbc4tools tools mkgtf --ingtf gencode.v32.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools rna mkref --genomeDir /database/scRNA --ingtf genes.filtered.gtf --fasta GRCh38.primary_assembly.genome.fa --threads 10 --species Homo_sapiens
    ```

=== "Mouse (GRCm38)"

    ```bash
    # 1. Download annotation and FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/GRCm38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/gencode.vM23.primary_assembly.annotation.gtf.gz

    # 2. Decompress files
    gzip -d GRCm38.primary_assembly.genome.fa.gz
    gzip -d gencode.vM23.primary_assembly.annotation.gtf.gz

    # 3. Filter GTF and generate STAR genome index
    $dnbc4tools tools mkgtf --ingtf gencode.vM23.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools rna mkref --genomeDir /database/scRNA --ingtf genes.filtered.gtf --fasta GRCm38.primary_assembly.genome.fa --threads 10 --species Mus_musculus
    ```

=== "Human-Mouse Mixed"

    ```bash
    # Combine FASTA and filtered GTF after preparing both species
    $dnbc4tools rna mkref --genomeDir /database/scRNA \
        --fasta GRCh38.primary_assembly.genome.fa,GRCm38.primary_assembly.genome.fa \
        --ingtf hg38/genes.filtered.gtf,mm10/genes.filtered.gtf \
        --species hg38,mm10 \
        --threads 10
    ```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-prepare-inputs" markdown="block">Prepare RNA Sequencing Data</div>

Organize paired FASTQs for a single sample under `cDNA/` and `oligo/` subdirectories (skip this step if you do not use `--fastqs` directory input and pass explicit file flags instead):

```text
/test/data/rna_fastqs/          # Root directory passed to --fastqs
├── cDNA/                       # Transcriptomic cDNA sequencing reads
│   ├── sample_cDNA_R1.fastq.gz
│   └── sample_cDNA_R2.fastq.gz
└── oligo/                      # Bead/barcode Oligo sequencing reads
    ├── sample_oligo_R1.fastq.gz
    └── sample_oligo_R2.fastq.gz
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-run" markdown="block">Run RNA Analysis</div>

=== "Directory Input (Recommended)"

    ```bash
    $dnbc4tools rna run \
        --fastqs /test/data/rna_fastqs \
        --genomeDir /database/scRNA/Homo_sapiens \
        --name test_rna \
        --threads 30
    ```

=== "Explicit FASTQ Files"

    ```bash
    $dnbc4tools rna run \
        --cDNAfastq1 /test/data/rna_fastqs/cDNA/sample_cDNA_R1.fastq.gz \
        --cDNAfastq2 /test/data/rna_fastqs/cDNA/sample_cDNA_R2.fastq.gz \
        --oligofastq1 /test/data/rna_fastqs/oligo/sample_oligo_R1.fastq.gz \
        --oligofastq2 /test/data/rna_fastqs/oligo/sample_oligo_R2.fastq.gz \
        --genomeDir /database/scRNA/Homo_sapiens \
        --name test_rna \
        --threads 30
    ```

* Add `--end5` for 5′ RNA; BAM output is enabled by default (add `--no_bam` to save disk space and runtime). See [RNA parameters](parameter/scRNA.md).

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-check-outputs" markdown="block">Inspect RNA Outputs</div>

Upon completion, results are stored in `./test_rna/outs/`:

* **Interactive Report**: Open `test_rna_scRNA_report.html` in a web browser to review cell counts, QC, and clustering;
* **Quantification Matrices**: MEX directory, `.h5`, and AnnData `.h5ad` (including `analysis/QC_Cluster.h5ad`);
* **QC & Single-Cell Metadata**: `singlecell.csv` (filter cells via `is_cell_barcode == 1`) and `metrics_summary.xls`.

See [scRNA Output Details](outs/scRNA.md) and [Reading Results in R / Python](io.md#scrna-analysis).

</div>
</div>

---

## Single-Cell ATAC Analysis {#single-cell-atac-analysis}

Designed for single-cell chromatin accessibility analysis, peak calling, and quality control.

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-prepare-reference" markdown="block">Build ATAC Reference</div>

Skip if a compatible ATAC reference already exists. Must be built with `atac mkref` (an RNA STAR reference cannot be used).

=== "Human (GRCh38)"

    ```bash
    # 1. Download GENCODE annotation and genomic FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/GRCh38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/gencode.v32.primary_assembly.annotation.gtf.gz

    # 2. Decompress files
    gzip -d GRCh38.primary_assembly.genome.fa.gz
    gzip -d gencode.v32.primary_assembly.annotation.gtf.gz

    # 3. Filter GTF and build Chromap reference index
    $dnbc4tools tools mkgtf --ingtf gencode.v32.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools atac mkref --genomeDir /database/scATAC --fasta GRCh38.primary_assembly.genome.fa --ingtf genes.filtered.gtf --species Homo_sapiens --prefix chr
    ```

=== "Mouse (GRCm38)"

    ```bash
    # 1. Download annotation and FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/GRCm38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/gencode.vM23.primary_assembly.annotation.gtf.gz

    # 2. Decompress files
    gzip -d GRCm38.primary_assembly.genome.fa.gz
    gzip -d gencode.vM23.primary_assembly.annotation.gtf.gz

    # 3. Filter GTF and build Chromap reference index
    $dnbc4tools tools mkgtf --ingtf gencode.vM23.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools atac mkref --genomeDir /database/scATAC --fasta GRCm38.primary_assembly.genome.fa --ingtf genes.filtered.gtf --species Mus_musculus --prefix chr
    ```

=== "Human-Mouse Mixed"

    ```bash
    # Combine FASTA and filtered GTF after preparing both species (--prefix is not supported for mixed-species)
    $dnbc4tools atac mkref --genomeDir /database/scATAC \
        --fasta GRCh38.primary_assembly.genome.fa,GRCm38.primary_assembly.genome.fa \
        --ingtf hg38/genes.filtered.gtf,mm10/genes.filtered.gtf \
        --species hg38,mm10
    ```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-prepare-inputs" markdown="block">Prepare ATAC Sequencing Data</div>

`--fastqs` points directly to the flat directory containing paired ATAC FASTQs (no `cDNA/` or `oligo/` subfolders needed; skip directory organization if you pass explicit `--fastq1/--fastq2` flags instead):

```text
/test/data/atac_fastqs/          # Root directory passed to --fastqs
├── sample_R1.fastq.gz
└── sample_R2.fastq.gz
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-run" markdown="block">Run ATAC Analysis</div>

=== "Directory Input (Recommended)"

    ```bash
    $dnbc4tools atac run \
        --fastqs /test/data/atac_fastqs \
        --genomeDir /database/scATAC/Homo_sapiens \
        --name test_atac \
        --threads 10
    ```

=== "Explicit FASTQ Files"

    ```bash
    $dnbc4tools atac run \
        --fastq1 /test/data/atac_fastqs/sample_R1.fastq.gz \
        --fastq2 /test/data/atac_fastqs/sample_R2.fastq.gz \
        --genomeDir /database/scATAC/Homo_sapiens \
        --name test_atac \
        --threads 10
    ```

* BAM output is enabled by default; add `--no_bam` to skip BAM generation and save disk space and runtime. See [ATAC parameters](parameter/scATAC.md).

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-check-outputs" markdown="block">Inspect ATAC Outputs</div>

Upon completion, results are stored in `./test_atac/outs/`:

* **Interactive Report**: Open `test_atac_scATAC_report.html` in a web browser to inspect cell counts, TSS enrichment, and FRIP metrics;
* **Peak Count Matrices**: `filtered_peak_bc_matrix/` (MEX) and `filtered_peak_bc_matrix.h5` (9-bp shifted cutsite counts);
* **Fragment Files**: `fragments.tsv.gz` and `filtered.fragments.tsv.gz` (`.tbi`-indexed for ArchR / Signac / SnapATAC2).

See [scATAC Output Details](outs/scATAC.md) and [Reading Results in R / Python](io.md#scatac-analysis).

</div>
</div>

---

## Single-Cell V(D)J Analysis {#single-cell-vdj-analysis}

Designed for de novo assembly of full-length TCR / BCR immune receptor sequences, annotation, and clonotype identification.

<div class="doc-callout doc-callout-warn" markdown="block">
<strong>VDJ modes:</strong> Provide `--beadstrans` to use an RNA cell table for bead mapping and RNA-based filtering; omit it to run standalone (automatically enables `keep_all_cells`, without RNA cell filtering).
</div>

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-prepare-inputs" markdown="block">Prepare VDJ Data and Reference</div>

Analyze one library per run (TCR or BCR; TCR shown below). If both TCR and BCR were sequenced, keep them in separate directories and run them separately. Skip directory organization if you pass explicit `--fastq1/--fastq2` flags instead of `--fastqs`:

```text
/test/data/tcr_fastqs/          # Single VDJ library directory (TCR or BCR; do not mix)
├── sample_TCR_R1.fastq.gz
└── sample_TCR_R2.fastq.gz
```

| Option | Description |
| :--- | :--- |
| `--ref` | Use `human` or `mouse`, or a custom VDJ reference directory containing `reference.json`. |
| `--chain` | Use `TR` for TCR or `IG` for BCR. |
| `--beadstrans` | Supply the matching 5′ RNA `outs/singlecell.csv` (omit for standalone mode). |

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-prepare-rna" markdown="block">Prepare an RNA Cell Table (RNA-Associated Mode Only)</div>

Reuse an existing 5′ RNA `singlecell.csv` if available, or skip this step in standalone mode.

```bash
$dnbc4tools rna run \
    --fastqs /test/data/rna_5p_fastqs \
    --genomeDir /database/scRNA/Homo_sapiens \
    --name test_rna_5p \
    --threads 30 \
    --end5
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-run" markdown="block">Run VDJ Analysis<a id="vdj-without-rna"></a></div>

=== "Human TCR (Directory)"

    ```bash
    $dnbc4tools vdj run \
        --fastqs /test/data/tcr_fastqs \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_tcr \
        --threads 20 \
        --chain TR
    ```

=== "Human BCR (Directory)"

    ```bash
    $dnbc4tools vdj run \
        --fastqs /test/data/bcr_fastqs \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_bcr \
        --threads 20 \
        --chain IG
    ```

=== "Explicit FASTQ Files"

    ```bash
    # Human TCR
    $dnbc4tools vdj run \
        --fastq1 /test/data/tcr_fastqs/sample_TCR_R1.fastq.gz \
        --fastq2 /test/data/tcr_fastqs/sample_TCR_R2.fastq.gz \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_tcr \
        --threads 20 \
        --chain TR

    # Human BCR
    $dnbc4tools vdj run \
        --fastq1 /test/data/bcr_fastqs/sample_BCR_R1.fastq.gz \
        --fastq2 /test/data/bcr_fastqs/sample_BCR_R2.fastq.gz \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_bcr \
        --threads 20 \
        --chain IG
    ```

=== "Mouse TCR / BCR"

    ```bash
    # Mouse TCR (assumes ./test_mouse_rna_5p/outs/singlecell.csv exists)
    $dnbc4tools vdj run \
        --fastqs /test/data/mouse_tcr_fastqs \
        --beadstrans ./test_mouse_rna_5p/outs/singlecell.csv \
        --ref mouse \
        --name test_mouse_tcr \
        --threads 20 \
        --chain TR

    # Mouse BCR
    $dnbc4tools vdj run \
        --fastqs /test/data/mouse_bcr_fastqs \
        --beadstrans ./test_mouse_rna_5p/outs/singlecell.csv \
        --ref mouse \
        --name test_mouse_bcr \
        --threads 20 \
        --chain IG
    ```

=== "Standalone (No RNA)"

    Omit `--beadstrans` to run standalone (automatically enables `keep_all_cells`). Review `is_cell`, `high_confidence`, and `productive` flags before downstream cell counting.

    ```bash
    $dnbc4tools vdj run \
        --fastqs /test/data/tcr_fastqs \
        --ref human \
        --name test_vdj_without_rna \
        --threads 20 \
        --chain TR
    ```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-check-outputs" markdown="block">Inspect VDJ Outputs</div>

Upon completion, results are stored in `./<name>/outs/` (e.g., `./test_human_tcr/outs/`):

* **Interactive Report**: Open `<name>_scVDJ_TR_report.html` / `<name>_scVDJ_IG_report.html` (TCR / BCR) to review assembly rates, productive contig proportions, and clonotypes;
* **Assembly & Annotations**: `filtered_contig_annotations.csv` and `filtered_contig.fasta`;
* **Immune Repertoire Standards**: `clonotypes.csv` and `airr_annotations.tsv` (compatible with `scRepertoire` / `immunarch`).

See [scVDJ Output Details](outs/scVDJ.md) and [Reading Results in R / Python](io.md#scvdj-analysis).

</div>
</div>

---

## Integrated Multi-Omics Analysis {#integrated-multi-omics-analysis}

Coordinate RNA, ATAC, TCR, and BCR libraries for **one biological sample** from a single CSV configuration (for pooled C6 RNA, see [C6 Multiplexed Analysis](#c6-multi-sample-analysis)).

!!! note "Scope of integration"
    RNA and V(D)J can share cell information. ATAC is analyzed independently and summarized in the combined report (no joint RNA + ATAC clustering).

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-prepare-inputs" markdown="block">Prepare Sequencing Data and References</div>

Each modality accepts one FASTQ root directory:

```text
/test/data/
├── rna/                        # Contains cDNA/ and oligo/ subdirectories
│   ├── cDNA/
│   └── oligo/
├── atac/                       # Paired R1/R2 FASTQs directly
├── vdj-t/                      # Paired TCR R1/R2 FASTQs
└── vdj-b/                      # Paired BCR R1/R2 FASTQs
```

* Supply pre-built `mkref` directories for RNA and ATAC; use `human`, `mouse`, or a custom directory for VDJ.

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-prepare-config" markdown="block">Write the Multi-Omics Configuration</div>

Save as `multi.config.csv` (remove sections for modalities not present in your assay):

```csv
[libraries]
fastqs,feature_types
/test/data/rna,rna
/test/data/atac,atac
/test/data/vdj-t,vdj-t
/test/data/vdj-b,vdj-b

[rna]
genomeDir,/database/scRNA/Homo_sapiens
end5,true

[atac]
genomeDir,/database/scATAC/Homo_sapiens

[vdj-t]
ref,human

[vdj-b]
ref,human
```

* Remove `end5,true` for 3′ RNA. See [Multi parameters](parameter/multi.md) for full options.

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-run" markdown="block">Run the Multi-Omics Analysis</div>

```bash
$dnbc4tools multi run \
    --name test_multi \
    --csv ./multi.config.csv \
    --threads 20
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-check-outputs" markdown="block">Inspect Multi-Omics Outputs</div>

Upon completion, results are consolidated in `./test_multi/outs/`:

* **Combined Interactive Report**: Open `test_multi_multi_report.html` to review cross-modality QC;
* **Decoupled Modality Subdirectories**: `rna/`, `atac/`, `vdj-t/`, and `vdj-b/` match standard single-modality outputs;
* **Execution Audit Manifest**: `./test_multi/logs/run_manifest.json` (in the task root alongside `outs/`) tracks per-modality execution status and runtimes.

See [Multi-Omics Output Details](outs/multi.md).

</div>
</div>

---

## C6 Multiplexed Single-Cell RNA Analysis <a id="c6-multi-sample-analysis"></a>

For C6 pooled RNA libraries labeled with Sample Barcodes: multiple samples share one cDNA/Oligo dataset and are demultiplexed via `[samples]`.

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-prepare-inputs" markdown="block">Prepare Shared Data, Reference, and Sample Assignments</div>

```text
/test/data/c6_pooled_data/
├── cDNA/
│   ├── pooled_cDNA_R1.fastq.gz
│   └── pooled_cDNA_R2.fastq.gz
└── oligo/
    ├── pooled_oligo_R1.fastq.gz
    └── pooled_oligo_R2.fastq.gz
```

* Set `[libraries] fastqs` to `/test/data/c6_pooled_data` (shared across all samples); assign Sample Barcodes according to experimental records.

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-prepare-config" markdown="block">Write the C6 Configuration</div>

Save as `sample.config.csv`:

```csv
[rna]
genomeDir,/database/scRNA/Homo_sapiens
no_bam,true

[libraries]
fastqs,feature_types
/test/data/c6_pooled_data,rna

[samples]
sample_id,probe_barcode_ids
Sample_01,BC01
Sample_02,BC02;BC03
```

* Declaring `[samples]` automatically enables the C6 pipeline (`darkreaction` defaults to `auto`), and `no_bam` defaults to `false` (set to `true` here to skip BAM output and save disk space and runtime). Separate multiple barcodes for one sample with `;`; optional `expectcells`, `forcecells`, and `minumi` columns can override per-sample calling. See [C6 parameters](parameter/c6.md).

**Optional Extension: Joint C6 CRISPR Guide Capture Analysis**

To jointly analyze a C6 CRISPR guide capture library, add a `crispr` library row under `[libraries]` and a `[crispr]` section pointing to your `guides.csv` reference in `sample.config.csv`:

```csv
[libraries]
fastqs,feature_types
/test/data/c6_pooled_data,rna
/test/data/c6_crispr_data,crispr

[crispr]
ref,/test/data/guides.csv
min_crispr_umi,3
no_bam,false
```

* See [Guide Reference CSV (`guides.csv`) Schema](parameter/c6.md#guide-csv-schema) for column rules, custom `pattern` syntax, and target gene (`target_gene_id` / `Non-Targeting`) formatting, and [CRISPR Parameters](parameter/c6.md#crispr-settings) for all `[crispr]` options.

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-run" markdown="block">Run the C6 Analysis</div>

```bash
$dnbc4tools multi run \
    --name test_c6 \
    --csv ./sample.config.csv \
    --threads 40
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-check-outputs" markdown="block">Inspect Global and Per-Sample Outputs</div>

Upon completion, results are stored in `./test_c6/outs/`:

* **Batch Summary Report**: Open `test_c6_multi_report.html` to inspect demultiplexing yield and per-sample comparisons;
* **Per-Sample Deliverables**: `rna/per_sample_outs/<sample>/` contains sample-specific HTML reports, matrices (MEX / `.h5` / `.h5ad`), and optional BAMs (enabled by default; skipped when `no_bam,true` is set);
* **Physical Library Pooled Matrix**: `rna/filtered_feature_bc_matrix/` (and `.h5` / `.h5ad`) retains global raw counts.

See [C6 Output Details](outs/c6.md) and [Reading Results in R / Python](io.md#c6-analysis).

</div>
</div>

---

## Batch Script Generation {#batch-script-generation}

Generate standalone `.sh` execution scripts for each sample in the **current working directory** from a tab-delimited manifest (for Slurm / SGE scheduling; does not launch jobs automatically; comment lines starting with `#` are ignored by default).

=== "RNA Batch Scripts"

    Prepare tab-delimited `rna_samples.tsv` (`sample_id \t cDNA_R1;cDNA_R2 \t oligo_R1;oligo_R2`):

    ```text
    Sample1	sample1_cDNA_R1.fq.gz;sample1_cDNA_R2.fq.gz	sample1_oligo_R1.fq.gz;sample1_oligo_R2.fq.gz
    Sample2	sample2_cDNA_R1.fq.gz;sample2_cDNA_R2.fq.gz	sample2_oligo_R1.fq.gz;sample2_oligo_R2.fq.gz
    ```

    ```bash
    $dnbc4tools rna multi \
        --list ./rna_samples.tsv \
        --genomeDir /database/scRNA/Homo_sapiens \
        --threads 20
    ```

=== "ATAC Batch Scripts"

    Prepare tab-delimited `atac_samples.tsv` (`sample_id \t FASTQ_R1;FASTQ_R2`):

    ```text
    Sample1	sample1_R1.fq.gz;sample1_R2.fq.gz
    Sample2	sample2_R1.fq.gz;sample2_R2.fq.gz
    ```

    ```bash
    $dnbc4tools atac multi \
        --list ./atac_samples.tsv \
        --genomeDir /database/scATAC/Homo_sapiens \
        --threads 20
    ```

---

After completing the quick start walkthroughs, consult detailed documentation for advanced options:

* Explore underlying pipeline workflows: [Pipeline Overview](./pipeline/pipeline.md)
* Learn comprehensive parameters and CLI options: [Parameters Overview](./parameter/parameter.md)
* Understand structured deliverable files: [Output Deliverables Overview](./outs/outs.md)
