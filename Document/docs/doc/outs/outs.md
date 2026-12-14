# 输出与报告

> **输出范围**：目录树描述常规完成运行的结果；可选文件取决于启用模块与阶段完成状态。下文质量参考区间是判读建议，不是软件内置的通过/失败规则，应以本次配置阈值和报告状态为准。

按模块查找输出目录、文件字段与网页报告指标。独立流程的分析结果位于 `<outdir>/<name>/outs/`；多组学 (Multi) 与 C6 多样本流程在输出目录下按模态与样本分层归档。

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.html">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scRNA 输出详解</span>
<span class="qs-card-desc">基因表达矩阵 (MEX / H5 / H5AD)、细胞表、聚类分析与 HTML 报告</span>
<span class="qs-card-cmd">filtered_feature_bc_matrix.*</span>
</a>
<a class="qs-card mod-atac" href="scATAC.html">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scATAC 输出详解</span>
<span class="qs-card-desc">染色质开放 Peak 矩阵、Tabix 片段文件、细胞质控与 HTML 报告</span>
<span class="qs-card-cmd">filtered_peak_bc_matrix.*</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.html">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">scVDJ 输出详解</span>
<span class="qs-card-desc">TCR / BCR 重叠群序列、全长功能注释、克隆型统计与 HTML 报告</span>
<span class="qs-card-cmd">filtered_contig_annotations.csv</span>
</a>
<a class="qs-card mod-multi" href="multi.html">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">多组学输出详解</span>
<span class="qs-card-desc">跨组学联合汇总报告、解耦归档各模态结果目录（RNA / ATAC / VDJ）</span>
<span class="qs-card-cmd">&lt;name&gt;_multi_report.html</span>
</a>
<a class="qs-card mod-c6" href="c6.html">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 多样本输出详解</span>
<span class="qs-card-desc">全局合并表达矩阵、singlecell.csv.gz、各样本独立目录与汇总报告</span>
<span class="qs-card-cmd">per_sample_outs/&lt;sample&gt;/</span>
</a>
</div>

---

## 通用输出规范与交付架构

dnbc4tools 在所有组学流程中遵循统一的数据交付规范与目录组织标准：

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">1. 标准输出目录层级</span>
<span class="qs-guide-kicker">规范 01 · 目录结构</span>
<span class="qs-guide-body">
• <strong>独立单组学</strong>：统一写入 <code>&lt;outdir&gt;/&lt;name&gt;/outs/</code>，含表达矩阵、质控表、BAM（若启用）与 HTML 报告。<br>
• <strong>多组学 (Multi)</strong>：根目录交付 <code>&lt;name&gt;_multi_report.html</code>，各组学解耦归档于 <code>rna/</code>、<code>atac/</code>、<code>vdj-t/</code>、<code>vdj-b/</code>。<br>
• <strong>C6 多样本</strong>：组合报告为 <code>outs/&lt;name&gt;_multi_report.html</code>；全局矩阵位于 <code>outs/rna/</code>，逐样本位于 <code>outs/rna/per_sample_outs/&lt;sample&gt;/</code>。
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">2. 特征与表达矩阵格式规范</span>
<span class="qs-guide-kicker">规范 02 · 定量矩阵</span>
<span class="qs-guide-body">
• <strong>MEX 矩阵</strong>：RNA 含 <code>matrix.mtx.gz</code>、<code>barcodes.tsv.gz</code>、<code>features.tsv.gz</code>；ATAC 使用 <code>peaks.bed.gz</code>，读取示例见 <a href="../io.html">结果读取指南</a>。<br>
• <strong>H5 格式 (<code>*.h5</code>)</strong>：单文件封装，R 用 <code>Seurat::Read10X_h5()</code>、Python 用 <code>scanpy.read_10x_h5()</code> 极速加载。<br>
• <strong>H5AD 格式 (<code>*.h5ad</code>)</strong>：计数导出不含聚类，下游分析对象请读取 <code>analysis/QC_Cluster.h5ad</code>；ATAC 不交付计数 H5AD。
</span>
</div>
<div class="qs-guide-card" id="3" markdown="0">
<span class="qs-guide-title">3. 细胞识别与元数据过滤法则</span>
<span class="qs-guide-kicker">规范 03 · 细胞筛选</span>
<span class="qs-guide-body">
• <code>singlecell.csv</code> / <code>singlecell.csv.gz</code> 记录全量候选微珠/液滴（含背景与零分子行）。<br>
• <strong>统一筛选</strong>：RNA/ATAC/C6 使用 <code>is_cell_barcode</code>（<code>1</code> 或 <code>True</code>）；VDJ Contig 表使用 <code>is_cell</code> 并按条形码去重统计细胞数。
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">4. 质控指标汇总表格式</span>
<span class="qs-guide-kicker">规范 04 · 指标汇总</span>
<span class="qs-guide-body">
• <code>metrics_summary.xls</code> 虽采用 <code>.xls</code> 后缀便于表格软件预览，<strong>底层实质为制表符分隔纯文本（TSV）</strong>。<br>
• <strong>读取规范</strong>：R 用 <code>read.delim("metrics_summary.xls", check.names = FALSE)</code>（勿用 <code>readxl</code>）；Python 用 <code>pd.read_csv("metrics_summary.xls", sep="\t")</code>。
</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-title">5. 比对 BAM 与索引自适应规则</span>
<span class="qs-guide-kicker">规范 05 · BAM 与索引</span>
<span class="qs-guide-body">
• <strong>交付开关</strong>：scRNA、scATAC 与 C6 CRISPR 默认均输出 BAM（RNA/ATAC 可用 <code>--no_bam</code> 跳过；CRISPR 可在 <code>[crispr]</code> 设 <code>no_bam,true</code>）；C6 RNA <code>[rna] no_bam</code> 默认 <code>false</code>。<br>
• <strong>索引与标签</strong>：参考最长序列超 <code>2^29</code> bp 时自动选 CSI，否则选 BAI；cDNA 记录含 <code>UB</code> 等 UMI 标签，<code>CB</code> 标识合并细胞。
</span>
</div>
</div>

---

## 各组学核心特性与避坑速查

不同组学在数据结构与生物学机制上存在特有考量，下表汇总了各模态最关键的注意事项，点击可直达对应文档的详细说明：

| 模态 / 流程 | 核心注意事项与避坑要点 | 详见章节 |
| :--- | :--- | :--- |
| **scRNA** | • 表达矩阵采用 UMI 去重与跨基因同 UMI 冲突裁决，交付纯净表达谱。<br>• 多微珠共包裹液滴自动合并，细胞 ID 格式为 `CELL<ID>_N<count>`。 | [scRNA 特征矩阵与比对文件](scRNA.md#特征矩阵文件) |
| **scATAC** | • **重点**：Peak 矩阵统计经 9-bp 偏移修正的 **cutsite 计数**，质控指标（FRIP/TSS）基于 **unique fragment**，严禁将矩阵列和当做 fragment 测序深度。<br>• 默认生成 BAM（可通过 `--no_bam` 跳过）；`singlecell.csv` 附带 `peak_region_cutsites` 列；3.2 矩阵 `matrix.mtx.gz` 采用单空格分隔。 | [scATAC 片段与峰文件](scATAC.md#atac片段和峰文件) |
| **scVDJ** | • 下游分析核心入口为 `filtered_contig_annotations.csv`（过滤非生产性与背景噪音）。<br>• AIRR 标准文件（`airr_annotations.tsv`）直通 `scRepertoire`/`immunarch`。<br>• `--beadstrans` 用于关联 RNA 细胞标识；Contig 表仍可一细胞多行。 | [scVDJ 组装与注释文件](scVDJ.md#vdj组装和注释文件) |
| **C6 多样本** | • 根目录合并矩阵仅保留原始计数，**不提供跨样本联合降维和聚类**，需在下游按需进行去批次校正。<br>• 各样本结果位于 `per_sample_outs/<sample>/`；启用 `[crispr]` 时在 `outs/crispr/` 交付独立 guide 矩阵与扰动分析。<br>• 跨样本分析保留完整 Barcode 后缀防止命名碰撞。 | [C6 核心交付文件详解](c6.md#核心交付文件详解) |
| **多组学 (Multi)** | • 各组学目录独立解耦（`rna/`、`atac/`、`vdj-t/`、`vdj-b/`），支持单组学独立复用与跨模态分析。<br>• `logs/run_manifest.json` 记录各模态运行与断点复用状态。 | [多组学详细文件说明](multi.md#详细文件说明) |
