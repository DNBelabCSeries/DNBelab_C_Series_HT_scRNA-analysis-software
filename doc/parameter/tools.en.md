# Tools Parameters

DNBelab C Series HT Auxiliary Tools Parameter Reference

The public subcommand of `dnbc4tools tools` is `mkgtf` (see [Running & Troubleshooting](../troubleshooting.en.md#artifact-validation) for `dnbc4tools validate-artifacts`). The following `bam2fastq`, `chromsplit`, `fqsubC4` (with `fqvalidator`), and `library-pair-check` are standalone auxiliary tools located in the software `misc` directory, not subcommands of `dnbc4tools tools`.

## GTF Processing (mkgtf) <a id="gtf-文件操作-mkgtf"></a>

> **Core Function**
>
> GTF annotation processing tool supporting gene type statistics, rule-based filtering, format validation, and automated repair for single-cell transcriptomic reference pipelines.

### Usage <a id="usage-mkgtf"></a>

```bash
dnbc4tools tools mkgtf --ingtf genes.gtf --output genes.filtered.gtf
```

<details markdown="block">
<summary>Show full CLI help (<code>dnbc4tools tools mkgtf --help</code>)</summary>

```shell
$ dnbc4tools tools mkgtf --help
dnbc4tools 3.2

Filter and process GTF annotation files.

Usage: dnbc4tools tools mkgtf [OPTIONS]

options:
  --help           show this help message and exit

Basic Settings:
  --action <STR>   Operation type: 'mkgtf' (filter by gene types), 'stats' (count statistics), 'check' (validate
                   format) [default: mkgtf] (e.g., `stats`).
  --ingtf <FILE>   Path to input GTF annotation file (required) (e.g., `genes.gtf`).
  --output <FILE>  Path to output file (required for --action mkgtf; optional for --action check and --action stats). If
                   omitted for "check", validates without writing; if omitted for "stats", prints to stdout.

Analysis Settings:
  --fasta <FILE>   Optional reference FASTA (plain or .gz) for --action check to verify contig names and coordinate
                   bounds.
  --include <STR>  Comma-separated list of gene types to include. Supports wildcards (e.g., 'IG_*' will match
                   'IG_V_gene', 'IG_C_gene'). [default: protein_coding,lncRNA,lincRNA,antisense,IG_*,TR_*].
  --type <STR>     Attribute name for gene type classification (e.g., gene_biotype, gene_type).
  --feature <STR>  Feature type to process from GTF. Use 'transcript' if no 'gene' entries exist [default: gene].

Usage Examples:
  Statistics:   dnbc4tools tools mkgtf --action stats --ingtf genes.gtf
  Filtering:    dnbc4tools tools mkgtf --ingtf genes.gtf --output filtered.gtf --include 'protein_coding,lncRNA'
  Check only:   dnbc4tools tools mkgtf --action check --ingtf genes.gtf [--fasta genome.fa]
  Repair:       dnbc4tools tools mkgtf --action check --ingtf genes.gtf --output corrected.gtf
```

</details>

### Parameter Reference Tables

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--ingtf` | File path | **Required** | Path to the input standard GTF annotation file (GFF/GFF3 not supported) |
| `--output` | File path | Conditional | Path to output file (required for `mkgtf`; optional for `check` and `stats` — omitting `--output` runs `check` in validate-only mode or prints `stats` to stdout) |
| `--action` | Choice | `mkgtf` | Operation mode: `mkgtf` (filter by type), `stats` (count distribution), `check` (validate & optional repair) |
| `--fasta` | File path | None | Supported only with `--action check`; optional reference FASTA (plain or `.gz`) to verify contig names and coordinate bounds |
| `--include` | String | Default set | Comma-separated gene biotypes to retain (supports wildcards `*`, e.g., `IG_*`) |
| `--type` | String | `auto` | Attribute key in GTF defining gene type classification (e.g., `gene_biotype`, `gene_type`) |
| `--feature` | String | `gene` | Target feature level in GTF (usually `gene`; fallback to `transcript` if absent) |

---

### Operating Modes Deep Dive

#### 1. Filtering Mode (`--action mkgtf`)

Extracts trusted biotypes from full annotations containing pseudogenes or non-coding fragments, reducing non-unique mapping:

```bash
dnbc4tools tools mkgtf \
  --action mkgtf \
  --ingtf Homo_sapiens.GRCh38.108.gtf \
  --output Homo_sapiens.filtered.gtf \
  --include "protein_coding,lncRNA,IG_*,TR_*"
```

- **Wildcard Matching**: Pattern `IG_*` matches `IG_V_gene`, `IG_C_gene`, `IG_J_gene`, etc.
- **Default Inclusion Set**: `protein_coding,lncRNA,lincRNA,antisense,IG_*,TR_*`.

#### 2. Summary Mode (`--action stats`)

Tallies gene counts across all biotypes to evaluate source annotation structure and determine correct attribute tags:

```bash
dnbc4tools tools mkgtf --action stats --ingtf genes.gtf
```

#### 3. Validation & Repair Mode (`--action check`)

Validates GTF integrity; omitting `--output` runs **check-only validation** (optionally with `--fasta` to check contig names and coordinate bounds without writing a file), while specifying `--output` automatically reconstructs missing parent features (e.g., inferring missing `gene` rows from existing `transcript` entries):

```bash
# Check-only validation (with optional FASTA consistency check)
dnbc4tools tools mkgtf --action check --ingtf raw_genes.gtf --fasta genome.fa

# Validate and write repaired GTF
dnbc4tools tools mkgtf --action check --ingtf raw_genes.gtf --output corrected.gtf
```

---

## BAM to FASTQ (bam2fastq) <a id="bam-转-fastq-bam2fastq"></a>

> **Conversion Utility (Located in Software `misc` Directory)**
>
> Converts **C4/C6 RNA (`cDNA` & `oligo`), ATAC, and CRISPR** BAM files back into FASTQ format. Features coordinate/name-sorted input handling, automatic format and paired-end detection, automatic mate ordering (`R1R2` / `R2R1`), multi-threaded parallel compression, and genomic locus extraction.

### Usage <a id="usage-bam2fastq"></a>

<details markdown="block">
<summary>Show full CLI help (<code>bam2fastq --help</code>)</summary>

```shell
$ bam2fastq --help
BAM to FASTQ Converter for C4/C6 RNA, oligo, ATAC, and CRISPR data

Usage: bam2fastq [OPTIONS] <BAM> <OUTPUT>

Arguments:
  <BAM>     Path to the input BAM file
  <OUTPUT>  Directory where FASTQ files will be written

Options:
  -h, --help     Print help
  -V, --version  Print version

Format:
      --format <FORMAT>          BAM format preset; auto checks @PG/@RG headers and BAM tags [default: auto] [possible values: auto, c4-rna, c6-rna, c4-oligo, c6-oligo, atac, crispr]
      --read-order <READ_ORDER>  Output FASTQ mate order (auto -> R2R1 for C6 RNA/oligo and CRISPR, R1R2 for C4/ATAC) [default: auto] [possible values: auto, R1R2, R2R1]

Filtering & Output:
  -r, --locus <REGION>           Process a zero-based, half-open genomic region (format: chr1:1000-2000)
      --bx-list <BX_LIST>        BX list; requires a BX-sorted BAM and .bam.bxi index
  -n, --reads-per-fastq <READS>  Maximum number of reads per FASTQ file. All reads go to a single file if not specified.
      --no-compress              Disable gzip compression for output FASTQ files

Performance & Reliability:
  -t, --threads <THREADS>  Number of CPU threads for parallel processing (default: all available cores) [default: 8]
      --strict             Error on unmatched/duplicate mate records instead of skipping them
```

</details>

### Parameter Reference Tables

| Argument / Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `<BAM>` | File path | **Required (Positional)** | Path to input BAM (coordinate-sorted or name-sorted C4/C6 RNA, Oligo, ATAC, or CRISPR BAM) |
| `<OUTPUT>` | Directory path | **Required (Positional)** | Directory where output FASTQ files will be written |
| `--format` | Choice (`auto`, `c4-rna`, `c6-rna`, `c4-oligo`, `c6-oligo`, `atac`, `crispr`) | `auto` | BAM format preset; `auto` checks `@PG`/`@RG` headers and BAM tags |
| `--read-order` | Choice (`auto`, `R1R2`, `R2R1`) | `auto` | Output FASTQ mate order; `auto` outputs `R2R1` for `c6-rna`/`c6-oligo`/`crispr` and `R1R2` for `c4-rna`/`c4-oligo`/`atac` |
| `-r, --locus` | String | None | Process a zero-based, half-open genomic region (format: `chr1:1000-2000`; requires `.bai` index; cannot be combined with `--bx-list`) |
| `--bx-list` | File path | None | Filter cDNA/ATAC by a barcode whitelist (requires BX-sorted BAM and `.bam.bxi` index; cannot be combined with `-r/--locus`) |
| `-n, --reads-per-fastq` | Integer | None (single file) | Maximum number of reads per FASTQ file; all reads go to a single file if not specified |
| `--no-compress` | Flag | Disabled | Disable gzip compression for output FASTQ files (outputs uncompressed `.fastq`) |
| `-t, --threads` | Integer | All available cores | Number of CPU threads for parallel processing |
| `--strict` | Flag | Disabled | Error on unmatched or duplicate mate records instead of skipping them |
| `-h, --help` | Flag | - | Print help message and exit |
| `-V, --version` | Flag | - | Print version and exit |

### Practical Examples

```shell
# Basic conversion (auto-detects C4/C6 RNA, Oligo, ATAC, or CRISPR format and mate order)
bam2fastq -t 16 sample.bam ./output/

# Explicit C6 RNA or CRISPR BAM conversion
bam2fastq -t 16 --format c6-rna Sample_01_alignments.bam ./output_c6/
bam2fastq -t 16 --format crispr crispr.bam ./output_crispr/

# Convert ATAC BAM
bam2fastq -t 16 --format atac alignment.fragments.sorted.tagged.bam ./output_atac/

# Extract specific genomic region (requires .bai index)
bam2fastq -t 8 -r chr1:1000000-2000000 sample.bam ./output_chr1/

# Uncompressed output or split into 50M-read chunks
bam2fastq -t 8 --no-compress sample.bam ./output/
bam2fastq -t 20 -n 50000000 sample.bam ./output/
```

---

## Chromosome Splitting (chromsplit) <a id="染色体分割-chromsplit"></a>

> **Core Function**
>
> Splits large scaffold/chromosome sequences at N-stretches or intergenic regions based on optional GTF annotations to prevent fragment length from exceeding tool limits (e.g., $2^{29}-1$ bp).

### Usage

<details markdown="block">
<summary>Show full CLI help (<code>chromsplit --help</code>)</summary>

```shell
$ chromsplit --help
Split large genome sequences into smaller fragments at N-stretches or intergenic regions

Usage: chromsplit [OPTIONS] --fasta <FA> --prefix <PREFIX>

Options:
  -f, --fasta <FA>               Input genome sequence file in FASTA format
  -g, --gtf <GTF>                Optional GTF/GFF annotation file for the genome
  -o, --prefix <PREFIX>          Prefix for output files (.fa and .cutsite.tsv will be appended)
      --min_length <MIN_LENGTH>  Minimum length of output scaffold fragments (in base pairs) [default: 300000000]
      --max_length <MAX_LENGTH>  Maximum length of output scaffold fragments (in base pairs) [default: 500000000]
      --cut_site <CUT_SITE>      Optional cut site file containing predefined split positions
  -h, --help                     Print help
  -V, --version                  Print version
```

</details>

### Parameter Reference Tables

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `-f, --fasta` | File path | **Required** | Input genome FASTA sequence file |
| `-o, --prefix` | String | **Required** | Prefix for output files (generates `<prefix>.fa` and `<prefix>.cutsite.tsv`) |
| `-g, --gtf` | File path | None | Optional GTF annotation to guide splitting across intergenic intervals |
| `--min_length` | Integer (bp) | `300000000` | Minimum fragment length in base pairs |
| `--max_length` | Integer (bp) | `500000000` | Maximum fragment length in base pairs |
| `--cut_site` | File path | None | File containing custom pre-defined coordinate break points (`chr \t start \t end`) |

### Practical Examples

```shell
# Split genome using GTF to protect gene structure
chromsplit -f large_genome.fasta -g genes.gtf -o genome_split

# Custom fragment bounds (200Mb to 400Mb)
chromsplit -f large_genome.fasta -o custom_split --min_length 200000000 --max_length 400000000
```

---

## FASTQ Substring Slicing & Validation (fqsubC4 / fqvalidator) <a id="fastq-切割-fqsubc4"></a>

> **Core Function**
>
> High-performance FASTQ substring slicer and validator toolkit (v2.0). Supports single-end and paired-end slicing, C4/C6 library presets (`-T/--type`) with automatic dark-reaction detection, stdout streaming (`-o -`), open-ended tail slicing (`START:`), and the companion `fqvalidator` utility.

### Usage

<details markdown="block">
<summary>Show full CLI help (<code>fqsubC4 --help</code>)</summary>

```shell
$ fqsubC4 --help
Extracts regions from FASTQ sequences

Usage: fqsubC4 [OPTIONS]

Options:
  -i, --input <FILE>                Path to input FASTQ file (single-end mode; supports .fq, .fastq, .gz)
  -o, --output <FILE>               Path to output FASTQ file (single-end mode; use '-' for uncompressed stdout, or '.gz' for gzip)
  -1, --input1 <FILE>               Path to R1 input FASTQ file (paired-end mode)
  -2, --input2 <FILE>               Path to R2 input FASTQ file (paired-end mode)
      --out1 <FILE>                 Path to R1 output FASTQ file (paired-end mode)
      --out2 <FILE>                 Path to R2 output FASTQ file (paired-end mode)
  -T, --type <LIB_TYPE>             Preset library type (mutually exclusive with --regions) [possible values: cdna, oligo, atac, vdj, c6-cdna, c6-oligo]
      --read <READ>                 Read end for single-end preset mode (r1 or r2) [default: r1] [possible values: r1, r2]
  -r, --regions <REGIONS>           Comma-separated 1-based regions: START:END or START: (e.g., 7:16,23:32,38:47)
      --regions2 <REGIONS>          Comma-separated 1-based regions for R2 in paired-end custom mode
  -t, --threads <THREADS>           Number of threads to use for parallel processing [default: 8]
  -l, --compression-level <LEVEL>   GZIP compression level (1-9, default: 1 for fastest compression) [default: 1]
      --force                       Force cutting even if automatic detection indicates the input is already dark-reaction
      --detect-reads <N>            Number of reads to sample for automatic dark-reaction detection and default pair validation [default: 10000]
      --check-all-pairs             Validate read IDs and record counts across all paired-end records instead of only the first --detect-reads pairs
  -h, --help                        Print help
  -V, --version                     Print version
```

</details>

### Preset Library Modes (`-T/--type`)

Preset mode automatically samples reads to detect dark-reaction inputs and prevent accidental re-cutting (use `--force` to override):

| Preset (`-T/--type`) | R1 Regions (1-based) | R2 Regions (1-based) |
| :--- | :--- | :--- |
| `cdna` | `7:16,23:32,38:47` (30 bp) | passthrough (no cut) |
| `oligo` | `7:16,23:32` (20 bp) | `1:10,17:26,33:42` (30 bp) |
| `atac` | `7:16,23:32,66:115` (70 bp) | `20:69` (50 bp) |
| `vdj` | `7:16,23:32,38:47,61:` (30 bp + tail) | passthrough (no cut) |
| `c6-cdna` | `1:10,14:23,27:36,43:52,85:94` (50 bp) | passthrough (no cut) |
| `c6-oligo` | `1:10,14:23,27:36,43:52` (40 bp) | `1:10,17:26,30:39,43:52` (40 bp) |

### Parameter Reference Tables

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `-i, --input` / `-o, --output` | File path | Single-end req. | Single-end input/output FASTQ path (`-o -` streams uncompressed FASTQ to stdout) |
| `-1, --input1` / `-2, --input2` | File path | Paired-end req. | Paired-end R1 / R2 input FASTQ paths |
| `--out1` / `--out2` | File path | Paired-end req. | Paired-end R1 / R2 output FASTQ paths (auto-gzipped if ending in `.gz`) |
| `-T, --type` | Preset enum | None | Preset library type (mutually exclusive with `-r/--regions`): `cdna`, `oligo`, `atac`, `vdj`, `c6-cdna`, `c6-oligo` |
| `--read` | `r1` \| `r2` | `r1` | Read end for single-end preset mode |
| `-r, --regions` / `--regions2` | String | None | Custom 1-based intervals (`START:END` or `START:`); `--regions2` specifies R2 intervals in paired-end mode |
| `-t, --threads` | Integer | `8` (or all CPUs) | Number of worker threads for parallel I/O and processing |
| `-l, --compression-level` | Integer (`1`–`9`) | `1` | GZIP compression level (`1` for fastest compression) |
| `--force` | Flag | Disabled | Force cutting even if automatic detection indicates dark-reaction input |
| `--detect-reads` | Integer | `10000` | Reads sampled for dark-reaction detection and default pair validation |
| `--check-all-pairs` | Flag | Disabled | Validate read IDs and record counts across all paired-end records |

### Practical Examples

```shell
# 1. Preset mode: single-end cDNA R1 (auto-detects dark reaction)
fqsubC4 -i R1.fq.gz -o R1.cut.fq.gz -T cdna

# 2. Preset mode: paired-end C6 Oligo
fqsubC4 -1 R1.fq.gz -2 R2.fq.gz --out1 R1.cut.fq.gz --out2 R2.cut.fq.gz -T c6-oligo

# 3. Custom paired-end intervals
fqsubC4 -1 R1.fq.gz -2 R2.fq.gz --out1 R1.cut.fq.gz --out2 R2.cut.fq.gz -r 7:16,23:32 --regions2 1:10,17:26,33:42

# 4. Stream uncompressed FASTQ to stdout
fqsubC4 -i R1.fq.gz -o - -T cdna | head -n 40
```

### Companion Utility: FASTQ Validator (`fqvalidator`)

High-speed FASTQ integrity checker and quality statistics reporter (supports comma-separated inputs):

```shell
fqvalidator input1.fq.gz,input2.fq.gz --expected-length 150 -t 8
```

Options: `-m, --max-records <N>` (validate first N records), `-e, --expected-length <LEN>` (fail if any record differs), `-t, --threads <THREADS>` (default: `8`).

---

## C4 Library Pairing Check (library-pair-check) <a id="library-pair-check"></a>

> **QC Utility (Located in Software `misc` Directory)**
>
> Cross-compares barcode fingerprints from **DNBelab C4 `cDNA/` and `oligo/` raw R1 FASTQ** directories across samples before full pipeline execution, flagging suspected cross-sample swaps or mismatches.
>
> **Scope & Limitations**: Supports **C4 standard and dark-reaction layouts only** (1536×1536 two-segment whitelist); **does not support `scRNAv1HT` non-dark, C6 multiplexed RNA, or custom structures**. Rankings use uncalibrated raw `count_cosine` abundance similarity and do not independently prove biological sample identity.

### Usage

<details markdown="block">
<summary>Show full CLI help (<code>library-pair-check --help</code>)</summary>

```shell
$ library-pair-check --help
Check DNBelab C4 cDNA/oligo pairing across sample directories (R1 only). Rankings do not prove sample identity.

Usage: library-pair-check [OPTIONS] --input <DIR> --output <OUTPUT>

Options:
      --input <DIR>                  Root of sample directories, or one sample directory; repeat for multiple roots. Each sample directory follows dnbc4tools_py: cDNA/ and oligo/ subfolders of FASTQ files
      --cdna-layout <CDNA_LAYOUT>    [default: auto] [possible values: auto, standard, dark]
      --oligo-layout <OLIGO_LAYOUT>  [default: auto] [possible values: auto, standard, dark]
      --reads <N>                    Analyse all R1 reads (default), or only the first N reads of each FASTQ file; 0 = all [default: 0]
      --threads <N>                  FASTQ files scanned concurrently; default = min(CPU cores, files, 8). Higher values multiply memory used by per-file count tables
      --min-support <MIN_SUPPORT>    Minimum reads supporting a full barcode within each library [default: 3]
      --output <OUTPUT>              JSON output; an existing file is overwritten atomically
      --tsv <PATH>                   Optional TSV file for the full N x N pair metrics matrix (overwritten atomically)
  -h, --help                         Print help
  -V, --version                      Print version
```

</details>

### Parameter Reference Tables

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--input <DIR>` | Directory path | **Required (repeatable)** | Sample root directory or single sample directory containing `cDNA/` and `oligo/` subfolders |
| `--output <OUTPUT>` | File path | **Required** | Atomic JSON diagnostic report output path (schema v10) |
| `--tsv <PATH>` | File path | None | Optional TSV file path for the full $N \times N$ pair metrics matrix |
| `--reads <N>` | Integer | `0` (all) | Read only the first N R1 records per FASTQ (e.g., `--reads 1000000` for fast preview; truncated runs are marked unconfirmed) |
| `--threads <N>` | Integer | `min(cores, files, 8)` | Maximum FASTQ files scanned concurrently (`1` for serial execution) |
| `--min-support <N>` | Integer | `3` | Minimum supporting reads required for a full barcode to enter comparison |
| `--cdna-layout` / `--oligo-layout` | `auto` \| `standard` \| `dark` | `auto` | R1 barcode extraction coordinates (`standard`: 7–16, 23–32; `dark`: 1–10, 11–20) |

### Practical Examples & Assessment States

```shell
# Full R1 scan across all samples under a project root
library-pair-check --input /data/project --output pairing-report.json

# Fast preview (first 1M R1 reads per file) with optional N x N TSV matrix
library-pair-check --input /data/project --reads 1000000 --output preview.json --tsv matrix.tsv
```

Standard output prints a per-sample summary table. Key `results[].assessment` states:
* `expected_pair_supported`: The same-sample oligo is the unique `count_cosine` leader, supporting the expected directory pairing;
* `suspected_cross_sample_pairing`: Another sample's oligo leads in `count_cosine`, flagging a potential swap/mismatch (`SUSPECTED_MISMATCH`);
* `unresolved`: Single-pair input (`single_candidate_unresolved`), tie, `< 100` shared barcodes, or truncated scan (`--reads > 0`); includes a hypergeometric `random_baseline` reference for single-sample QC;
* `expected_candidate_missing`: No `oligo/` library was found for that sample.
