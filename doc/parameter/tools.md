# 工具命令参数

DNBelab C Series HT 工具命令参数说明

当前 `dnbc4tools tools` 的公开子命令为 `mkgtf`（产物校验命令 `dnbc4tools validate-artifacts` 见[运行与排错](../troubleshooting.md#产物检查与高级诊断)）。下文的 `bam2fastq`、`chromsplit`、`fqsubC4`（含 `fqvalidator`）与 `library-pair-check` 为独立辅助工具，位于软件 `misc` 目录，不是 `dnbc4tools tools` 的子命令。

## GTF 文件操作 (mkgtf) <a id="gtf-文件操作-mkgtf"></a>

> **核心功能**
>
> GTF 文件操作工具，支持基因类型统计、按规则过滤和文件格式校验与修复。为单细胞转录组分析提供标准化的基因注释数据。

### 用法 <a id="usage-mkgtf"></a>

```bash
dnbc4tools tools mkgtf --ingtf genes.gtf --output genes.filtered.gtf
```

<details markdown="block">
<summary>展开查看完整命令行帮助（<code>dnbc4tools tools mkgtf --help</code>）</summary>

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

### 参数速查表

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `--ingtf` | 文件路径 | **必需** | 输入的标准 GTF 注释文件路径（不支持 GFF/GFF3 格式） |
| `--output` | 文件路径 | 条件必需 | 处理结果输出文件路径（`--action mkgtf` 必需；`check` 与 `stats` 可省略：`check` 省略时执行仅校验模式，`stats` 省略时输出至标准输出） |
| `--action` | 选项 | `mkgtf` | 操作模式：`mkgtf`（按基因类型过滤）、`stats`（类型分布统计）、`check`（格式自检与可选修复） |
| `--fasta` | 文件路径 | 无 | 仅在 `--action check` 模式下可用；提供参考 FASTA（明文或 `.gz`）以核验染色体/contig 名称及坐标越界 |
| `--include` | 字符串 | 预设类型集 | 仅在 `mkgtf` 模式下生效。要保留的基因生物学类型列表（逗号分隔，支持通配符 `*`） |
| `--type` | 字符串 | `auto` | GTF 属性中用于标识基因类型的键名（如 `gene_biotype`、`gene_type`） |
| `--feature` | 字符串 | `gene` | 从 GTF 中提取的目标层级（通常为 `gene`；若无 gene 行可设为 `transcript`） |

---

### 操作模式深度解析

#### 1. 过滤模式 (`--action mkgtf`)

从包含多种非编码或假基因注释的完整 GTF 中提取感兴趣的高信度基因集合，有效减少跨基因的多重比对，提高比对唯一性：

```bash
dnbc4tools tools mkgtf \
  --action mkgtf \
  --ingtf Homo_sapiens.GRCh38.108.gtf \
  --output Homo_sapiens.filtered.gtf \
  --include "protein_coding,lncRNA,IG_*,TR_*"
```

- **通配符支持**：如 `IG_*` 匹配 `IG_V_gene`、`IG_C_gene`、`IG_J_gene` 等所有免疫球蛋白基因类型。
- **默认保留集**：`protein_coding,lncRNA,lincRNA,antisense,IG_*,TR_*`。

#### 2. 统计模式 (`--action stats`)

统计 GTF 中各类基因生物学类型的数量分布，帮助评估注释源文件的组成与分类标签名称：

```bash
dnbc4tools tools mkgtf --action stats --ingtf genes.gtf
```

#### 3. 校验与修复模式 (`--action check`)

检查 GTF 文件规范性；省略 `--output` 时进入**仅校验模式**（支持搭配 `--fasta` 检查 contig 名称与坐标越界，不写出文件），指定 `--output` 时则自动修复缺失的父级特征（如缺少 `gene` 行但有 `transcript` 行时自动推导补齐）：

```bash
# 仅校验 GTF（可选附带 FASTA 一致性检查）
dnbc4tools tools mkgtf --action check --ingtf raw_genes.gtf --fasta genome.fa

# 校验并写出修复后的 GTF
dnbc4tools tools mkgtf --action check --ingtf raw_genes.gtf --output corrected.gtf
```

---

## BAM 转 FASTQ (bam2fastq) <a id="bam-转-fastq-bam2fastq"></a>

> **转换工具（位于软件 `misc` 目录）**
>
> 专用于将 **C4/C6 RNA（`cDNA` 与 `oligo`）、ATAC 及 CRISPR** 比对 BAM 文件无损反向转换提取为 FASTQ 文件。支持坐标排序与序列名排序输入、自动格式与单双端检测、自动 Mate 顺序（`R1R2` / `R2R1`）、多线程并行压缩与指定基因组区间提取。

### 用法 <a id="usage-bam2fastq"></a>

<details markdown="block">
<summary>展开查看完整命令行帮助（<code>bam2fastq --help</code>）</summary>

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

### 参数速查表

| 参数 / 选项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `<BAM>` | 文件路径 | **必需 (位置参数)** | 输入的 BAM 文件路径（支持坐标排序或名称排序的 C4/C6 RNA、Oligo、ATAC 及 CRISPR BAM） |
| `<OUTPUT>` | 目录路径 | **必需 (位置参数)** | FASTQ 文件输出目录路径 |
| `--format` | 选项 (`auto`, `c4-rna`, `c6-rna`, `c4-oligo`, `c6-oligo`, `atac`, `crispr`) | `auto` | BAM 格式预设；`auto` 自动检查 `@PG`/`@RG` 头信息及 BAM 标签推断文库类型 |
| `--read-order` | 选项 (`auto`, `R1R2`, `R2R1`) | `auto` | 输出 FASTQ 的双端顺序；`auto` 对 `c6-rna`/`c6-oligo`/`crispr` 默认输出 `R2R1`，对 `c4-rna`/`c4-oligo`/`atac` 默认输出 `R1R2` |
| `-r, --locus` | 字符串 | 无 | 处理指定的基因组区域（0-based 半开区间，格式为 `chr1:1000-2000`；需 BAM `.bai` 索引，不可与 `--bx-list` 联用） |
| `--bx-list` | 文件路径 | 无 | 按条形码白名单列表过滤 cDNA/ATAC 记录；要求 BAM 经 BX 排序且具有 `.bam.bxi` 索引，不可与 `-r/--locus` 联用 |
| `-n, --reads-per-fastq` | 整数 | 无 (全部单文件) | 单个输出 FASTQ 文件的最大读段数；未指定时全部输出到单个文件，超过则自动分卷 |
| `--no-compress` | 标志开关 | 关闭 | 禁用 gzip 压缩（直接输出未压缩的 `.fastq` 文件以获得最高写出吞吐） |
| `-t, --threads` | 整数 | 全部可用核心 | 用于并行处理的 CPU 线程数 |
| `--strict` | 标志开关 | 关闭 | 严格模式：遇到未配对或重复 mate 记录时报错退出，而非默认跳过 |
| `-h, --help` | 标志开关 | - | 显示帮助信息并退出 |
| `-V, --version` | 标志开关 | - | 显示版本号并退出 |

### 常用示例

```shell
# 基础转换（自动检测 C4/C6 RNA、Oligo、ATAC 或 CRISPR 格式与双端顺序）
bam2fastq -t 16 sample.bam ./output/

# 显式指定 C6 RNA 或 CRISPR 格式并输出FASTQ
bam2fastq -t 16 --format c6-rna Sample_01_alignments.bam ./output_c6/
bam2fastq -t 16 --format crispr crispr.bam ./output_crispr/

# 转换 ATAC BAM（支持坐标排序或名称排序）
bam2fastq -t 16 --format atac alignment.fragments.sorted.tagged.bam ./output_atac/

# 提取指定染色体区域（需要 .bai 索引）
bam2fastq -t 8 -r chr1:1000000-2000000 sample.bam ./output_chr1/

# 禁用压缩或按每五千万条 reads 分卷输出
bam2fastq -t 8 --no-compress sample.bam ./output/
bam2fastq -t 20 -n 50000000 sample.bam ./output/
```

---

## 染色体分割 (chromsplit) <a id="染色体分割-chromsplit"></a>

> **核心功能**
>
> 基因组长染色体序列切分工具。结合 GTF 注释在非编码或基因间区（N-stretch / intergenic）寻找安全断点，主要用于处理超过 Chromap 或下游软件上限（如 $2^{29}-1$ bp）的超长染色体。

### 用法

<details markdown="block">
<summary>展开查看完整命令行帮助（<code>chromsplit --help</code>）</summary>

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

### 参数速查表

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `-f, --fasta` | 文件路径 | **必需** | 输入的大基因组 FASTA 序列文件 |
| `-o, --prefix` | 字符串 | **必需** | 输出文件前缀（自动生成 `<prefix>.fa` 与 `<prefix>.cutsite.tsv`） |
| `-g, --gtf` | 文件路径 | 无 | 可选的基因注释文件（确保分割点避开外显子并同步输出位移后的新注释） |
| `--min_length` | 整数 (bp) | `300000000` | 切分后输出 scaffold 片段的最小长度限制 |
| `--max_length` | 整数 (bp) | `500000000` | 切分后输出 scaffold 片段的最大长度限制 |
| `--cut_site` | 文件路径 | 无 | 包含预先指定切点坐标的文本文件（`chr \t start \t end`） |

### 常用示例

```shell
# 结合 GTF 注释进行安全切分，保护基因结构完整性
chromsplit -f large_genome.fasta -g genes.gtf -o genome_split

# 指定自定义切分长度区间 (200Mb - 400Mb)
chromsplit -f large_genome.fasta -o custom_split --min_length 200000000 --max_length 400000000
```

---

## FASTQ 切割与校验 (fqsubC4 / fqvalidator) <a id="fastq-切割-fqsubc4"></a>

> **核心功能**
>
> 高性能 FASTQ 序列区间提取、文库预设切分与完整性校验工具包（v2.0）。支持单端与双端模式、C4/C6 各文库预设（`-T/--type`）及自动暗反应检测、标准输出管道（`-o -`）、开放式尾部截取（`START:`）以及配套的高速校验工具 `fqvalidator`。

### 用法

<details markdown="block">
<summary>展开查看完整命令行帮助（<code>fqsubC4 --help</code>）</summary>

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

### 预设文库模式 (`-T/--type`) 切割规则

使用预设模式时会自动抽样检测暗反应状态，避免对已经过暗反应处理的 FASTQ 重复裁剪（如需强制裁剪可添加 `--force`）：

| 预设值 (`-T/--type`) | R1 截取区间（1-based） | R2 截取区间（1-based） |
| :--- | :--- | :--- |
| `cdna` | `7:16,23:32,38:47` (30 bp) | 透传（不裁剪） |
| `oligo` | `7:16,23:32` (20 bp) | `1:10,17:26,33:42` (30 bp) |
| `atac` | `7:16,23:32,66:115` (70 bp) | `20:69` (50 bp) |
| `vdj` | `7:16,23:32,38:47,61:` (30 bp + 尾部全长) | 透传（不裁剪） |
| `c6-cdna` | `1:10,14:23,27:36,43:52,85:94` (50 bp) | 透传（不裁剪） |
| `c6-oligo` | `1:10,14:23,27:36,43:52` (40 bp) | `1:10,17:26,30:39,43:52` (40 bp) |

### 参数速查表

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `-i, --input` / `-o, --output` | 文件路径 | 单端必需 | 单端模式输入/输出 FASTQ 路径（`-o -` 表示向标准输出流输出未压缩 FASTQ） |
| `-1, --input1` / `-2, --input2` | 文件路径 | 双端必需 | 双端模式输入的 R1 / R2 FASTQ 路径 |
| `--out1` / `--out2` | 文件路径 | 双端必需 | 双端模式输出的 R1 / R2 FASTQ 路径（若以 `.gz` 结尾自动并行压缩） |
| `-T, --type` | 预设枚举 | 无 | 文库类型预设（与 `-r/--regions` 互斥），支持 `cdna`、`oligo`、`atac`、`vdj`、`c6-cdna`、`c6-oligo` |
| `--read` | `r1` \| `r2` | `r1` | 单端预设模式下指定当前文件属于 R1 还是 R2 |
| `-r, --regions` / `--regions2` | 字符串 | 无 | 自定义 1-based 截取区间（格式 `START:END` 或 `START:`，多段逗号分隔）；`--regions2` 用于双端模式 R2 |
| `-t, --threads` | 整数 | `8`（或全部核心） | 并行读取、裁剪与压缩写出的 CPU 线程数 |
| `-l, --compression-level` | 整数 (`1`–`9`) | `1` | GZIP 压缩级别（默认 `1` 追求最高写出速度） |
| `--force` | 标志开关 | 关闭 | 即使自动检测判定输入已为暗反应结构，仍强制执行裁剪 |
| `--detect-reads` | 整数 | `10000` | 自动暗反应检测及默认双端 ID 配对校验的抽样 reads 数 |
| `--check-all-pairs` | 标志开关 | 关闭 | 对双端模式全部记录执行 read ID 与条数一致性校验 |

### 常用示例

```shell
# 1. 预设模式：单端 cDNA R1 裁剪（自动检测暗反应）
fqsubC4 -i R1.fq.gz -o R1.cut.fq.gz -T cdna

# 2. 预设模式：双端同步裁剪 C6 Oligo
fqsubC4 -1 R1.fq.gz -2 R2.fq.gz --out1 R1.cut.fq.gz --out2 R2.cut.fq.gz -T c6-oligo

# 3. 自定义模式：双端自定义区间（支持开放式尾部截取 START:）
fqsubC4 -1 R1.fq.gz -2 R2.fq.gz --out1 R1.cut.fq.gz --out2 R2.cut.fq.gz -r 7:16,23:32 --regions2 1:10,17:26,33:42

# 4. 通过管道流式输出未压缩 FASTQ
fqsubC4 -i R1.fq.gz -o - -T cdna | head -n 40
```

### 配套工具：FASTQ 完整性校验 (`fqvalidator`)

高速校验 FASTQ 完整性并统计碱基质量分布，支持以逗号分隔同时校验多个文件：

```shell
fqvalidator input1.fq.gz,input2.fq.gz --expected-length 150 -t 8
```

常用选项：`-m, --max-records <N>`（仅校验前 N 条）、`-e, --expected-length <LEN>`（校验读长一致，不符则报错）、`-t, --threads <THREADS>`（线程数，默认 `8`）。

---

## C4 文库配对指纹检查 (library-pair-check) <a id="文库配对检查-library-pair-check"></a>

> **质控辅助工具（位于软件 `misc` 目录）**
>
> 在正式运行全量比对分析前，基于 **DNBelab C4 多样本 `cDNA/` 与 `oligo/` 原始 R1 FASTQ** 的 Barcode 指纹交叉比对，快速排查文库目录配对是否正确、是否存在跨样本错配或样本交换风险。
>
> **适用边界**：仅支持 **C4 标准及暗反应结构**（基于 1536×1536 双段白名单）；**不支持 `scRNAv1HT` 非暗反应、C6 混样或其他自定义结构**。输出结果仅提供 Barcode 丰度相似性证据（默认采用未校准的原始 `count_cosine`），不能单独证明生物学供体身份。

### 用法

<details markdown="block">
<summary>展开查看完整命令行帮助（<code>library-pair-check --help</code>）</summary>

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

### 参数速查表

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `--input <DIR>` | 目录路径 | **必需（可重复）** | 样本根目录（含多个样本子目录）或单个样本目录；每个样本目录须含 `cDNA/` 与 `oligo/` 子目录 |
| `--output <OUTPUT>` | 文件路径 | **必需** | JSON 诊断报告输出路径（原子覆盖写入，兼容 schema v10） |
| `--tsv <PATH>` | 文件路径 | 无 | 可选：将全量 $N \times N$ 交叉配对指标矩阵导出为 TSV 文件 |
| `--reads <N>` | 整数 | `0`（全部） | 每个 R1 FASTQ 仅读取前 N 条（快速预览常用 `--reads 1000000`；截断时排名标记为未完全扫描确认） |
| `--threads <N>` | 整数 | `min(核心数, 文件数, 8)` | 并行扫描的 FASTQ 文件数上限（`1` 为串行） |
| `--min-support <N>` | 整数 | `3` | 每个文库内完整 barcode 参与比较的最少支持 reads 数 |
| `--cdna-layout` / `--oligo-layout` | `auto` \| `standard` \| `dark` | `auto` | R1 Barcode 提取结构；`auto` 抽样检测标准无暗反应（7–16, 23–32）或暗反应（1–10, 11–20） |

### 常用示例与结果判读

```shell
# 全量检查项目目录下所有样本的 cDNA / oligo 配对关系
library-pair-check --input /data/project --output pairing-report.json

# 快速预览（每个 R1 仅读取前 100 万条 reads）并同时导出 N×N 指标矩阵 TSV
library-pair-check --input /data/project --reads 1000000 --output preview.json --tsv matrix.tsv
```

终端标准输出会展示逐样本汇总表，常见判定状态（`results[].assessment`）含义如下：
* `expected_pair_supported`：同名目录下的 oligo 为 `count_cosine` 唯一领先候选，支持当前目录配对；
* `suspected_cross_sample_pairing`：领先候选属于其他样本的 oligo，提示目录或样本可能存在错配/交换（终端标注 `SUSPECTED_MISMATCH`）；
* `unresolved`：仅单对输入（`single_candidate_unresolved`）、候选并列、共有 barcode 不足 100 或未完整扫描；单样本场景同时提供基于 1536² 白名单的超几何随机背景基准（`random_baseline`）作为质控参考；
* `expected_candidate_missing`：该样本目录缺失对应的 `oligo/` 文库。
