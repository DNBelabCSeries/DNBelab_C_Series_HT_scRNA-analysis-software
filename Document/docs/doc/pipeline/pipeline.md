# 分析流程

从输入准备、参考库构建到结果交付，按实验类型选择流程。

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.html">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA 流程</span>
<span class="qs-card-desc">cDNA/oligo 质控 → 比对与计数 → 细胞识别 → 聚类与报告</span>
<span class="qs-card-cmd">dnbc4tools rna run</span>
</a>
<a class="qs-card mod-atac" href="scATAC.html">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC 流程</span>
<span class="qs-card-desc">片段处理 → 微珠合并 → 峰检测与矩阵 → 细胞质控与聚类</span>
<span class="qs-card-cmd">dnbc4tools atac run</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.html">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">V(D)J 流程</span>
<span class="qs-card-desc">质控 → 从头组装 → 注释与过滤 → 克隆型与报告</span>
<span class="qs-card-cmd">dnbc4tools vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.html">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">多组学 (Multi) 流程</span>
<span class="qs-card-desc">CSV 配置 → 模态调度 → 结果归档 → 组合报告</span>
<span class="qs-card-cmd">dnbc4tools multi run</span>
</a>
<a class="qs-card mod-c6" href="c6.html">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 多样本流程</span>
<span class="qs-card-desc">共享文库 → Sample Barcode 解复用 → 逐样本独立交付（可选联合 CRISPR）</span>
<span class="qs-card-cmd">multi run + [samples]</span>
</a>
</div>

## 流程选择建议

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">场景 01 · 单组学</span>
<span class="qs-guide-title">独立单组学</span>
<span class="qs-guide-body">独立测序的文库直接进入对应流程（<code>scRNA</code>、<code>scATAC</code> 或 <code>scVDJ</code>）。VDJ 可选通过 <code>--beadstrans</code> 关联 RNA <code>singlecell.csv</code>；省略时自动启用 <code>keep_all_cells</code>。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">场景 02 · 多模态</span>
<span class="qs-guide-title">普通多组学 (Multi)</span>
<span class="qs-guide-body">同一样本同时测序了 RNA、ATAC 或 VDJ 时，使用单份分段式 CSV 配置文件通过 <code>multi run</code> 统一调度各模块并生成跨组学组合报告。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">场景 03 · 混样 / 扰动</span>
<span class="qs-guide-title">C6 多样本 RNA（及 CRISPR）</span>
<span class="qs-guide-body">使用 Sample Barcode 混合建库的数据，在配置中加入 <code>[samples]</code>（默认 <code>read_order,R2R1</code>）即可自动拆分与逐样本交付；搭配 CRISPR 文库时追加 <code>[crispr]</code> 分段即可联动完成 calling 与敲低分析。</span>
</div>
</div>
