# 快速开始指南

本指南提供 DNBelab C Series™ 单细胞分析套件（`dnbc4tools`）的端到端快速上手流程。

## 选择运行方式 <a id="choose-workflow"></a>

点击下方卡片直接跳转至对应组学流程：

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="#single-cell-rna-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">单细胞 RNA 分析</span>
<span class="qs-card-desc">3′ / 5′ 转录组定量、EmptyDrops 细胞识别与聚类分析</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="#single-cell-atac-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">单细胞 ATAC 分析</span>
<span class="qs-card-desc">染色质可及性比对、Cutsite Peak Calling 与质控</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="#single-cell-vdj-analysis">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">单细胞 V(D)J 分析</span>
<span class="qs-card-desc">TCR / BCR 全长序列从头组装、注释与克隆型识别</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="#integrated-multi-omics-analysis">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">多组学联合分析</span>
<span class="qs-card-desc">RNA + ATAC + VDJ 统一调度与跨组学交互报告</span>
<span class="qs-card-cmd">dnbc4tools multi run --csv multi.config.csv</span>
</a>
<a class="qs-card mod-c6" href="#c6-multi-sample-analysis">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 多样本 RNA（及 CRISPR）</span>
<span class="qs-card-desc">Sample Barcode 混样解复用、逐样本交付与可选扰动捕获</span>
<span class="qs-card-cmd">dnbc4tools multi run --csv sample.config.csv</span>
</a>
<a class="qs-card mod-tools" href="#batch-script-generation">
<span class="qs-card-top"><span class="doc-module-tag">Batch</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">批量分析脚本生成</span>
<span class="qs-card-desc">按样本清单在当前目录批量生成独立调度脚本</span>
<span class="qs-card-cmd">dnbc4tools &lt;rna/atac&gt; multi</span>
</a>
</div>

---

## 使用前准备 <a id="prerequisites"></a>

<div class="doc-callout doc-callout-info" markdown="block">
<strong>运行前请确认：</strong>
<ul style="margin-bottom: 0;">
  <li><strong>环境与路径</strong>：已完成软件安装（详见 <a href="./installation.html">安装指南</a>）；示例中的 <code>$dnbc4tools</code>、<code>/test/data/...</code> 与 <code>/database/...</code> 请替换为实际路径。</li>
  <li><strong>输出目录</strong>：流程默认在当前目录下生成以 <code>--name</code> 命名的任务目录（结果保存在 <code>./&lt;name&gt;/outs/</code>）；亦可通过 <code>--outdir</code> 显式指定自定义输出根目录。</li>
</ul>
</div>

<div class="qs-subhead" id="file-naming-conventions" markdown="block"><code>--fastqs</code> 目录自动识别命名规则</div>

当使用 `--fastqs <dir>` 目录输入方式时，流程会自动扫描目录下所有匹配文件并按命名模式自动配对双端测序数据：

| 测序端 | 识别模式（Pattern） | 匹配示例 |
| :--- | :--- | :--- |
| **Read 1 (R1)** | 包含 `_R1_`、`_R1`、`_1` 或 `_read1` | `sample_R1.fastq.gz`、`sample_1.fq.gz`、`sample_R1_001.fastq.gz` |
| **Read 2 (R2)** | 包含 `_R2_`、`_R2`、`_2` 或 `_read2` | `sample_R2.fastq.gz`、`sample_2.fq.gz`、`sample_R2_001.fastq.gz` |

* **支持扩展名**：`.fastq.gz`、`.fq.gz`、`.fastq`、`.fq`
* **逐项指定文件不受命名限制**：若通过独立参数（如 `--fastq1/--fastq2`，或 RNA 的 `--cDNAfastq1/2`、`--oligofastq1/2`）逐项显式指定，文件名不受上述规则限制，但双端文件列表顺序须严格一一对应。

---

## 单细胞 RNA 分析 <a id="single-cell-rna-analysis"></a>

适用于常规单样本 3′ 或 5′ 单细胞转录组基因表达定量与聚类分析。

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-prepare-reference" markdown="block">构建参考数据库</div>

已有兼容参考库时可跳过此步。`mkref --genomeDir /database/scRNA` 会自动追加物种子目录（如 `/database/scRNA/Homo_sapiens`），后续 `run --genomeDir` 应填写该物种子目录。

=== "人 (GRCh38)"

    ```bash
    # 1. 下载 GENCODE 注释文件与基因组 FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/GRCh38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/gencode.v32.primary_assembly.annotation.gtf.gz

    # 2. 解压文件
    gzip -d GRCh38.primary_assembly.genome.fa.gz
    gzip -d gencode.v32.primary_assembly.annotation.gtf.gz

    # 3. 过滤 GTF 并构建 STAR 参考库
    $dnbc4tools tools mkgtf --ingtf gencode.v32.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools rna mkref --genomeDir /database/scRNA --ingtf genes.filtered.gtf --fasta GRCh38.primary_assembly.genome.fa --threads 10 --species Homo_sapiens
    ```

=== "小鼠 (GRCm38)"

    ```bash
    # 1. 下载注释与基因组 FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/GRCm38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/gencode.vM23.primary_assembly.annotation.gtf.gz

    # 2. 解压文件
    gzip -d GRCm38.primary_assembly.genome.fa.gz
    gzip -d gencode.vM23.primary_assembly.annotation.gtf.gz

    # 3. 过滤 GTF 并构建 STAR 参考库
    $dnbc4tools tools mkgtf --ingtf gencode.vM23.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools rna mkref --genomeDir /database/scRNA --ingtf genes.filtered.gtf --fasta GRCm38.primary_assembly.genome.fa --threads 10 --species Mus_musculus
    ```

=== "人-鼠双物种"

    ```bash
    # 准备好两物种 FASTA 与过滤后的 GTF 后联合构建
    $dnbc4tools rna mkref --genomeDir /database/scRNA \
        --fasta GRCh38.primary_assembly.genome.fa,GRCm38.primary_assembly.genome.fa \
        --ingtf hg38/genes.filtered.gtf,mm10/genes.filtered.gtf \
        --species hg38,mm10 \
        --threads 10
    ```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-prepare-inputs" markdown="block">准备 RNA 测序数据</div>

推荐将同一文库的测序文件放入包含 `cDNA/` 与 `oligo/` 子目录的路径下（勿混入其他样本）；若不使用 `--fastqs` 目录输入（改用显式文件参数），可跳过此步：

```text
/test/data/rna_fastqs/          # --fastqs 所指定的根目录
├── cDNA/                       # 存放转录组 cDNA 测序数据
│   ├── sample_cDNA_R1.fastq.gz
│   └── sample_cDNA_R2.fastq.gz
└── oligo/                      # 存放微珠/条形码 Oligo 测序数据
    ├── sample_oligo_R1.fastq.gz
    └── sample_oligo_R2.fastq.gz
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-run" markdown="block">执行 RNA 分析</div>

=== "目录输入（推荐）"

    ```bash
    $dnbc4tools rna run \
        --fastqs /test/data/rna_fastqs \
        --genomeDir /database/scRNA/Homo_sapiens \
        --name test_rna \
        --threads 30
    ```

=== "显式指定 FASTQ 文件"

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

* 5′ RNA 请添加 `--end5`；RNA 默认输出 BAM，节省存储与运行时间可添加 `--no_bam`。更多参数见 [RNA 参数说明](parameter/scRNA.md)。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="rna-check-outputs" markdown="block">查看 RNA 结果</div>

分析完成后，结果归档于 `./test_rna/outs/`：

* **交互式报告**：浏览器打开 `test_rna_scRNA_report.html` 查看细胞数、测序质控与聚类图；
* **定量表达矩阵**：MEX 目录、`.h5` 与 AnnData `.h5ad`（含 `analysis/QC_Cluster.h5ad`）；
* **质控与单细胞表**：`singlecell.csv`（筛选有效细胞使用 `is_cell_barcode == 1`）与 `metrics_summary.xls`。

详见 [RNA 输出详解](outs/scRNA.md) 与 [在 R / Python 中读取结果](io.md#scrna-analysis)。

</div>
</div>

---

## 单细胞 ATAC 分析 <a id="single-cell-atac-analysis"></a>

适用于单细胞染色质开放区分析、峰检测（Peak Calling）与质控评估。

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-prepare-reference" markdown="block">构建 ATAC 参考库</div>

已有兼容参考库时可跳过此步。参考库须由 `atac mkref` 构建（不能用 RNA 参考目录替代）。

=== "人 (GRCh38)"

    ```bash
    # 1. 下载 GENCODE 注释文件与基因组 FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/GRCh38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_32/gencode.v32.primary_assembly.annotation.gtf.gz

    # 2. 解压文件
    gzip -d GRCh38.primary_assembly.genome.fa.gz
    gzip -d gencode.v32.primary_assembly.annotation.gtf.gz

    # 3. 过滤 GTF 并构建 Chromap 参考库
    $dnbc4tools tools mkgtf --ingtf gencode.v32.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools atac mkref --genomeDir /database/scATAC --fasta GRCh38.primary_assembly.genome.fa --ingtf genes.filtered.gtf --species Homo_sapiens --prefix chr
    ```

=== "小鼠 (GRCm38)"

    ```bash
    # 1. 下载注释与基因组 FASTA
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/GRCm38.primary_assembly.genome.fa.gz
    wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M23/gencode.vM23.primary_assembly.annotation.gtf.gz

    # 2. 解压文件
    gzip -d GRCm38.primary_assembly.genome.fa.gz
    gzip -d gencode.vM23.primary_assembly.annotation.gtf.gz

    # 3. 过滤 GTF 并构建 Chromap 参考库
    $dnbc4tools tools mkgtf --ingtf gencode.vM23.primary_assembly.annotation.gtf --output genes.filtered.gtf
    $dnbc4tools atac mkref --genomeDir /database/scATAC --fasta GRCm38.primary_assembly.genome.fa --ingtf genes.filtered.gtf --species Mus_musculus --prefix chr
    ```

=== "人-鼠双物种"

    ```bash
    # 准备好两物种 FASTA 与过滤后的 GTF 后联合构建（双物种不支持 --prefix 参数）
    $dnbc4tools atac mkref --genomeDir /database/scATAC \
        --fasta GRCh38.primary_assembly.genome.fa,GRCm38.primary_assembly.genome.fa \
        --ingtf hg38/genes.filtered.gtf,mm10/genes.filtered.gtf \
        --species hg38,mm10
    ```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-prepare-inputs" markdown="block">准备 ATAC 测序数据</div>

ATAC 的 `--fastqs` 直接指向存放配对 FASTQ 的平级目录（无需 `cDNA/` 或 `oligo/` 子目录）；若不使用 `--fastqs` 目录输入（改用 `--fastq1/--fastq2` 显式指定文件），可跳过目录整理：

```text
/test/data/atac_fastqs/          # --fastqs 所指定的根目录
├── sample_R1.fastq.gz
└── sample_R2.fastq.gz
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-run" markdown="block">执行 ATAC 分析</div>

=== "目录输入（推荐）"

    ```bash
    $dnbc4tools atac run \
        --fastqs /test/data/atac_fastqs \
        --genomeDir /database/scATAC/Homo_sapiens \
        --name test_atac \
        --threads 10
    ```

=== "显式指定 FASTQ 文件"

    ```bash
    $dnbc4tools atac run \
        --fastq1 /test/data/atac_fastqs/sample_R1.fastq.gz \
        --fastq2 /test/data/atac_fastqs/sample_R2.fastq.gz \
        --genomeDir /database/scATAC/Homo_sapiens \
        --name test_atac \
        --threads 10
    ```

* ATAC 默认输出 BAM；节省存储与运行时间时可添加 `--no_bam` 跳过。更多设置见 [ATAC 参数说明](parameter/scATAC.md)。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="atac-check-outputs" markdown="block">查看 ATAC 结果</div>

分析完成后，结果归档于 `./test_atac/outs/`：

* **交互式报告**：浏览器打开 `test_atac_scATAC_report.html` 查看细胞召回数、TSS 富集曲线及 FRIP 质控指标；
* **Peak 计数矩阵**：`filtered_peak_bc_matrix/`（MEX）与 `filtered_peak_bc_matrix.h5`（经 9-bp 偏移 cutsite 计数）；
* **片段文件**：`fragments.tsv.gz` 与 `filtered.fragments.tsv.gz`（附 `.tbi` 索引，直通 ArchR / Signac / SnapATAC2）。

详见 [ATAC 输出详解](outs/scATAC.md) 与 [在 R / Python 中读取结果](io.md#scatac-analysis)。

</div>
</div>

---

## 单细胞 V(D)J 分析 <a id="single-cell-vdj-analysis"></a>

适用于 TCR / BCR 免疫受体全长序列从头组装、注释与克隆型识别。

<div class="doc-callout doc-callout-warn" markdown="block">
<strong>VDJ 运行模式：</strong> 提供 `--beadstrans` 时使用 RNA 细胞表进行微珠映射及细胞过滤；省略时进入无 RNA 模式（自动启用 `keep_all_cells`），组装条形码未按 RNA 细胞过滤。
</div>

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-prepare-inputs" markdown="block">准备 VDJ 数据与参考库</div>

单次分析一个文库（TCR 或 BCR，下以 TCR 为例）；若同时测序了 TCR 和 BCR，须分别放在独立目录中并分开运行。若不使用 `--fastqs` 目录输入（改用 `--fastq1/--fastq2` 显式指定文件），可跳过目录整理：

```text
/test/data/tcr_fastqs/          # 单个 VDJ 文库目录（TCR 或 BCR，勿混放）
├── sample_TCR_R1.fastq.gz
└── sample_TCR_R2.fastq.gz
```

| 参数 | 说明 |
| :--- | :--- |
| `--ref` | 人填 `human`，小鼠填 `mouse`；自建参考填含 `reference.json` 的 VDJ 参考目录。 |
| `--chain` | TCR 填 `TR`，BCR 填 `IG`。 |
| `--beadstrans` | RNA 关联模式填对应 5′ RNA 的 `outs/singlecell.csv`；无 RNA 模式省略。 |

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="vdj-prepare-rna" markdown="block">准备 RNA 细胞表（仅 RNA 关联模式）</div>

已有对应 5′ RNA 的 `singlecell.csv` 时可直接复用并跳过此步；无 RNA 模式亦可跳过。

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

<div class="qs-step-title" id="vdj-run" markdown="block">执行 VDJ 分析<a id="vdj-without-rna"></a></div>

=== "人 TCR（目录）"

    ```bash
    $dnbc4tools vdj run \
        --fastqs /test/data/tcr_fastqs \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_tcr \
        --threads 20 \
        --chain TR
    ```

=== "人 BCR（目录）"

    ```bash
    $dnbc4tools vdj run \
        --fastqs /test/data/bcr_fastqs \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_bcr \
        --threads 20 \
        --chain IG
    ```

=== "显式指定 FASTQ"

    ```bash
    # 人 TCR
    $dnbc4tools vdj run \
        --fastq1 /test/data/tcr_fastqs/sample_TCR_R1.fastq.gz \
        --fastq2 /test/data/tcr_fastqs/sample_TCR_R2.fastq.gz \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_tcr \
        --threads 20 \
        --chain TR

    # 人 BCR
    $dnbc4tools vdj run \
        --fastq1 /test/data/bcr_fastqs/sample_BCR_R1.fastq.gz \
        --fastq2 /test/data/bcr_fastqs/sample_BCR_R2.fastq.gz \
        --beadstrans ./test_rna_5p/outs/singlecell.csv \
        --ref human \
        --name test_human_bcr \
        --threads 20 \
        --chain IG
    ```

=== "小鼠 TCR / BCR"

    ```bash
    # 小鼠 TCR（假设已有 ./test_mouse_rna_5p/outs/singlecell.csv）
    $dnbc4tools vdj run \
        --fastqs /test/data/mouse_tcr_fastqs \
        --beadstrans ./test_mouse_rna_5p/outs/singlecell.csv \
        --ref mouse \
        --name test_mouse_tcr \
        --threads 20 \
        --chain TR

    # 小鼠 BCR
    $dnbc4tools vdj run \
        --fastqs /test/data/mouse_bcr_fastqs \
        --beadstrans ./test_mouse_rna_5p/outs/singlecell.csv \
        --ref mouse \
        --name test_mouse_bcr \
        --threads 20 \
        --chain IG
    ```

=== "无 RNA 模式（独立）"

    省略 `--beadstrans` 即可直接运行（自动启用 `keep_all_cells`）；统计细胞数前请结合 `is_cell`、`high_confidence`、`productive` 等标记筛选。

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

<div class="qs-step-title" id="vdj-check-outputs" markdown="block">查看 VDJ 结果</div>

分析完成后，结果归档于 `./<name>/outs/`（如 `./test_human_tcr/outs/`）：

* **交互式报告**：浏览器打开 `<name>_scVDJ_TR_report.html` / `<name>_scVDJ_IG_report.html`（TCR / BCR）查看组装率、生产性（Productive）重叠群比例与克隆型分布；
* **组装与注释**：`filtered_contig_annotations.csv` 与 `filtered_contig.fasta`；
* **免疫生态兼容**：标准 `clonotypes.csv` 与 `airr_annotations.tsv`（直通 `scRepertoire` / `immunarch`）。

详见 [VDJ 输出详解](outs/scVDJ.md) 与 [在 R / Python 中读取结果](io.md#scvdj-analysis)。

</div>
</div>

---

## 多组学联合分析 <a id="integrated-multi-omics-analysis"></a>

通过一份配置文件调度同一样本的 RNA、ATAC、TCR 和 BCR 文库，并生成组合报告（多个独立样本应分别运行；C6 混样请见下方 [C6 多样本分析](#c6-multi-sample-analysis)）。

!!! note "联合分析范围"
    RNA 与 V(D)J 可关联细胞信息；ATAC 独立分析后汇总至组合报告，不执行 RNA + ATAC 联合降维或聚类。

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-prepare-inputs" markdown="block">准备测序数据与参考库</div>

每种组学仅支持一个 FASTQ 根目录：

```text
/test/data/
├── rna/                        # 含 cDNA/ 与 oligo/ 子目录
│   ├── cDNA/
│   └── oligo/
├── atac/                       # 直接放配对 R1/R2
├── vdj-t/                      # TCR 配对 R1/R2
└── vdj-b/                      # BCR 配对 R1/R2
```

* RNA / ATAC 填入由 `mkref` 构建完成的参考目录；VDJ 填 `human`、`mouse` 或自建目录。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-prepare-config" markdown="block">编写多组学配置文件</div>

保存为 `multi.config.csv`（按实际文库增删对应分段）：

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

* 3′ RNA 请删除 `end5,true`。更多配置项见 [Multi 参数说明](parameter/multi.md)。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-run" markdown="block">执行多组学分析</div>

```bash
$dnbc4tools multi run \
    --name test_multi \
    --csv ./multi.config.csv \
    --threads 20
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="multi-check-outputs" markdown="block">查看运行结果</div>

结果归档于 `./test_multi/outs/`：

* **组合交互式报告**：打开 `test_multi_multi_report.html` 集中查看各模态质控；
* **独立模态目录**：`rna/`、`atac/`、`vdj-t/`、`vdj-b/` 完全兼容单组学规范；
* **执行清单审计**：`./test_multi/logs/run_manifest.json`（位于任务根目录，与 `outs/` 同级）记录各模态耗时与状态。

详见 [多组学输出详解](outs/multi.md)。

</div>
</div>

---

## C6 多样本单细胞 RNA 分析 <a id="c6-multi-sample-analysis"></a>

适用于基于 Sample Barcode 混合建库的 C6 RNA 数据：多个生物学样本共用一套 cDNA 与 Oligo 测序数据，按 `[samples]` 自动拆分并逐样本交付。

<div class="qs-stepper" markdown="block">
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-prepare-inputs" markdown="block">准备共享测序数据、参考库与样本对应表</div>

```text
/test/data/c6_pooled_data/
├── cDNA/
│   ├── pooled_cDNA_R1.fastq.gz
│   └── pooled_cDNA_R2.fastq.gz
└── oligo/
    ├── pooled_oligo_R1.fastq.gz
    └── pooled_oligo_R2.fastq.gz
```

* `[libraries] fastqs` 填 `/test/data/c6_pooled_data`，所有样本共用这一行输入；样本与 Sample Barcode 对应关系须按实验记录填写。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-prepare-config" markdown="block">编写 C6 配置文件</div>

保存为 `sample.config.csv`：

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

* 声明 `[samples]` 后会自动启用 C6 流程（`darkreaction` 默认 `auto`），`no_bam` 默认为 `false`（此处设为 `true` 以跳过 BAM 输出、节省存储与运行时间）；同一样本合并多个条形码用分号 `;` 分隔，可按需在 `[samples]` 增加 `expectcells`、`forcecells`、`minumi` 列覆盖。详见 [C6 参数说明](parameter/c6.md)。

**可选扩展：联合分析 CRISPR 扰动文库**

如需同时分析 C6 CRISPR 扰动捕获文库，在 `sample.config.csv` 的 `[libraries]` 中追加 `crispr` 文库路径，并添加 `[crispr]` 分段指定 guide 参考表（`guides.csv`）：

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

* `guides.csv` 的列字段、pattern 写法与靶基因（`target_gene_id` / `Non-Targeting`）填写规则请参阅 [Guide 参考表 (guides.csv) 格式规范](parameter/c6.md#guide-csv-schema)，更多选项见 [CRISPR 参数说明](parameter/c6.md#crispr-settings)。

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-run" markdown="block">执行 C6 分析</div>

```bash
$dnbc4tools multi run \
    --name test_c6 \
    --csv ./sample.config.csv \
    --threads 40
```

</div>
<div class="qs-step" markdown="block">

<div class="qs-step-title" id="c6-check-outputs" markdown="block">查看全局与各样本结果</div>

分析完成后，结果归档于 `./test_c6/outs/`：

* **批次汇总报告**：打开 `test_c6_multi_report.html` 查看 Sample Barcode 拆分率与各样本对比；
* **逐样本独立交付**：`rna/per_sample_outs/<sample>/` 包含独立 HTML 报告、矩阵（MEX / `.h5` / `.h5ad`）与可选 BAM（默认生成；示例设 `no_bam,true` 时跳过）；
* **物理文库总矩阵**：`rna/filtered_feature_bc_matrix/`（及 `.h5` / `.h5ad`）保留合并原始计数。

详见 [C6 输出详解](outs/c6.md) 与 [在 R / Python 中读取结果](io.md#c6-analysis)。

</div>
</div>

---

## 批量分析脚本生成 <a id="batch-script-generation"></a>

适用于批量处理大量独立单样本：根据 TSV 样本清单在**当前工作目录**为每个样本生成独立的 `.sh` 执行脚本（不自动启动计算；以 `#` 开头的注释行默认不读取），便于提交 Slurm / SGE 等集群队列。

=== "RNA 批量脚本"

    准备制表符分隔的 `rna_samples.tsv`（`样本名 \t cDNA_R1;cDNA_R2 \t oligo_R1;oligo_R2`）：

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

=== "ATAC 批量脚本"

    准备制表符分隔的 `atac_samples.tsv`（`样本名 \t FASTQ_R1;FASTQ_R2`）：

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

快速入门完成后，可按需查阅更深入的文档：

* 查阅各模块完整运行机制：[分析流程总览](./pipeline/pipeline.md)
* 探索高级参数与资源调优：[参数配置总览](./parameter/parameter.md)
* 查看各模块详细交付物结构：[输出结果总览](./outs/outs.md)
