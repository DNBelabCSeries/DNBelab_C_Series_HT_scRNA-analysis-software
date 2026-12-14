# Upgrading from 3.1 to 3.2

This document summarizes the new features, reference and run-directory compatibility rules, algorithmic upgrades, and CLI/output changes in DNBelab C Series™ HT Single-Cell Analysis Software (`dnbc4tools`) when upgrading from 3.1 to 3.2. Use the version switcher in the header to view the archived 3.1 documentation.

---

## Major New Feature: C6 Multiplexed scRNA & CRISPR

Version 3.2 introduces native support for **C6 Multiplexed scRNA Analysis** and optional **C6 CRISPR Guide Capture**, enabling pooled sequencing and Sample Barcode demultiplexing within a single physical library:

- **Configuration and Read Order**: Declare sample names and Sample Barcodes in the `[samples]` section of the `multi run` configuration to automatically enable the C6 workflow; C6 libraries default to `read_order,R2R1` (unlike legacy C4 libraries).
- **Pooled and Per-Sample Deliverables**:
    - Complete gene expression matrices are generated for both the pooled library (`outs/rna/`) and each demultiplexed sample (`outs/rna/per_sample_outs/<sample>/`) in MEX, `.h5`, and `.h5ad` formats;
    - Each sample receives an interactive HTML QC and clustering report (`per_sample_outs/<sample>/<sample>_scRNA_report.html`).
- **Sample-Specific BAM Outputs**:
    - `[rna] no_bam` defaults to `false`, generating per-sample BAMs (`per_sample_outs/<sample>/<sample>_alignments.bam` with index) and `unassigned_alignments.bam` for reads not uniquely assigned to any sample barcode; set `no_bam,true` to omit all RNA/oligo/unassigned BAM outputs.
- **Optional C6 CRISPR Perturbation (`[crispr]`)**:
    - Add a `[crispr]` section with `guides.csv` in the same `multi` config to run GMM protospacer calling and sSeq perturbation DE, outputting standalone results under `outs/crispr/`;
    - `[crispr] no_bam` also defaults to `false`, producing `outs/crispr/unassigned_alignments.bam` and per-sample `outs/crispr/samples/<sample>/crispr.bam`; existing archived C6 RNA directories can reuse the retained local RNA ANCHOR mapping to add or rerun CRISPR without rerunning RNA.
- **Independent Dual-UMI Correction**: Independently corrects and deduplicates both UMI segments for C6 dual-UMI architectures.

---

## Reference & Legacy Directory Compatibility

- **Reference Reuse**: Existing RNA, ATAC, and VDJ reference directories built with 3.1 can be reused directly in 3.2 without rebuilding.
- **Reference Integrity Validation (New)**: `rna mkref` and `atac mkref` in 3.2 record `genome_sha256` and `gtf_sha256` digests in the reference manifest and validate them automatically before alignment; missing or corrupted files trigger detail error codes `REF-001` / `REF-002` / `REF-003`.
- **Legacy Run Directories**: **Do not** run 3.2 `--resume` on a 3.1 task directory (3.2 uses updated stage fingerprint contracts, output directory names, and compressed checkpoint formats). Use a fresh `--name` or output directory for 3.2 runs.

---

## Algorithmic Updates & Metric Interpretation

### 1. Single-Cell RNA (scRNA)
- **Optimized Intra-Cell Multi-Gene Duplicate UMI Resolution**: Fixes 3.1 boundary defects; when a UMI within a cell maps to multiple genes, it is assigned to the dominant gene with strictly higher read counts, and tied molecules are removed.
- **Bound Safeguards for Automatic Cell Calling**: Adds explicit upper and lower bound constraints for automatic cell number prediction; evaluate cell calls alongside sample QC metrics.
- **Oligo Read 2 Filtering Optimization**: Updates QC, barcode correction, and filtering rules for Oligo Read 2 to reduce unnecessary data discard.

### 2. Dual-Species Classification Upgrade
- **Bidirectional Background Prediction Bands**: Replaces legacy rigid cutoffs (such as fixed 1,000 UMI / 90% purity rules) with bidirectional continuous prediction band models and two-stage robust Huber regression to model cross-species background leakage and variance;
- **ATAC Bead-Aware Modeling**: Jointly models merged bead counts (N1, N2...) alongside chromatin accessibility depth to distinguish cross-species multiplets from deeply sequenced single cells.

### 3. Single-Cell ATAC (scATAC)
- **Cutsite-Based Quantification**: Peak calling and matrix counts default to `cutsite` mode (actual Tn5 insertion cleavage endpoints after 9-bp offset adjustment), whereas FRIP, TSS enrichment, and Cell Calling remain strictly evaluated on deduplicated unique fragments.
- **MACS3 Peak Caller & New Metrics**: Migrates peak calling from MACS2 to **MACS3** with `--peak_signal`, `--peak_fragments`, and optional `--peak_snr_filter`; adds `peak_region_cutsites` to `singlecell.csv` and Chromap confident mapping metrics to the report.

### 4. Single-Cell V(D)J (scVDJ)
- Updates chain pairing, full-length contig assembly logic, and deterministic multi-threaded sampling (keep inputs, parameters, and environment consistent when comparing runs).

---

## Infrastructure & CLI Preflight Changes

- **Strict Startup Preflight**: 3.2 validates CLI options and `multi.csv` sections before execution (e.g., rejecting managed STAR flags like `--limitBAM*` and conflicting `no_bam` / legacy `need_bam` settings) rather than silently ignoring invalid flags.
- **Run Locks & Diagnostics**: Adds task-level `logs/run.lock` to prevent concurrent directory corruption, fine-grained detail error codes `REF-001`–`SYS-001` (see [Troubleshooting](troubleshooting.en.md#error-classification)), and `dnbc4tools validate-artifacts` for deliverable validation.

---

## Changes Requiring Adaptation from 3.1

<a id="output-directory-file-format-changes"></a>

The table below summarizes output, parameter, and companion tool changes for existing 3.1 workflows:

### Output Directory, Parameter & Tool Changes

| Change Item | Version 3.1 | Version 3.2 | Migration Action |
| :--- | :--- | :--- | :--- |
| **RNA Matrix Directories** | `raw_matrix/`<br>`filter_matrix/` | `raw_feature_bc_matrix/`<br>`filtered_feature_bc_matrix/` | Aligned with 10X naming; companion `.h5` and count-only `.h5ad` added. |
| **ATAC Matrix Directories** | `raw_peak_matrix/`<br>`filter_peak_matrix/` | `raw_peak_bc_matrix/`<br>`filtered_peak_bc_matrix/` | Standardized naming; companion `.h5` files added. |
| **ATAC Text Matrix** | `matrix.mtx.gz` tab-separated | `matrix.mtx.gz` **single-space** separated | Update custom parsers to `line.split()` or standard MatrixMarket readers. |
| **ATAC BAM Flag & Peak Caller** | `--need_bam` (off by default)<br>MACS2 | **`--no_bam` (BAM on by default)**<br>**MACS3** / Python 3.14 | Use `--no_bam` to skip ATAC BAM output; use bundled MACS3 and Python 3.14 runtime. |
| **C6 CRISPR (New)** | N/A | `outs/crispr/` (optional) | Enabled via `[crispr]` with C6 `[samples]` RNA; `[crispr] no_bam` defaults to `false`, writing `unassigned_alignments.bam` and per-sample `samples/<sample>/crispr.bam`. |
| **Batch Analysis Scripts** | Written to output directory | Generated **only in the current working directory** | Run scripts from the working directory; `--outdir` sets analysis output; existing scripts are not overwritten. |
| **`bam2fastq` Utility** | `--library-type` / `--oligo-layout` | `--format` / `--read-order` | Supports `c4-rna`, `c6-rna`, `c4-oligo`, `c6-oligo`, `atac`, and `crispr`; see [Tools Reference](parameter/tools.en.md#bam-转-fastq-bam2fastq). |
| **`fqsubC4` / `chromsplit` / `library-pair-check`** | `fqsubC4` v1.x<br>`chromsplit` long flags | `fqsubC4` v2.0 (`-T` presets, paired-end, `fqvalidator`)<br>`chromsplit` short flags<br>New `library-pair-check` | Update wrapper scripts for new flags; use `library-pair-check` to verify C4 cDNA/oligo pairing. |

---

## 3.1 → 3.2 Quick Migration Checklist

1. **Update CLI flags**: Replace `--need_bam` with `--no_bam` in ATAC scripts if skipping BAM; remove any managed STAR flags such as `--limitBAM*` from `--star_parameters`.
2. **Update downstream paths**: Change `filter_matrix/` and `filter_peak_matrix/` to `filtered_feature_bc_matrix/` (or `.h5` / `.h5ad`) and `filtered_peak_bc_matrix/`.
3. **Verify ATAC downstream assumptions**: Account for `cutsite` matrix counts and single-space delimiters in `matrix.mtx.gz`.
4. **Use fresh output directories**: Do not run 3.2 `--resume` against 3.1 output directories; assign a new `--name`.
5. **Update `misc/` tool wrappers**: Check [Tools Reference](parameter/tools.en.md) if your pipelines invoke `bam2fastq`, `fqsubC4`, or `chromsplit`.
