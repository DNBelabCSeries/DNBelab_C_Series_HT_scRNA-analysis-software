# 参数总览

按分析类型查找命令、参数规范与默认值配置说明。各模块详细参数页面提供完整的参数速查表、参数明细与命令行帮助。

<div class="qs-workflow-grid" markdown="0">
<a class="qs-card mod-rna" href="scRNA.html">
<span class="qs-card-top"><span class="doc-module-tag">scRNA</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">RNA 参数</span>
<span class="qs-card-desc">单细胞转录组（3' / 5'）分析、参考库构建与批量脚本生成</span>
<span class="qs-card-cmd">rna run / mkref / multi</span>
</a>
<a class="qs-card mod-atac" href="scATAC.html">
<span class="qs-card-top"><span class="doc-module-tag">scATAC</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">ATAC 参数</span>
<span class="qs-card-desc">染色质可及性分析、Chromap 索引与参考构建、批量处理</span>
<span class="qs-card-cmd">atac run / mkref / multi</span>
</a>
<a class="qs-card mod-vdj" href="scVDJ.html">
<span class="qs-card-top"><span class="doc-module-tag">scVDJ</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">VDJ 参数</span>
<span class="qs-card-desc">TCR/BCR 全长免疫组库组装与克隆型分析</span>
<span class="qs-card-cmd">vdj run</span>
</a>
<a class="qs-card mod-multi" href="multi.html">
<span class="qs-card-top"><span class="doc-module-tag">Multi</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">Multi 参数</span>
<span class="qs-card-desc">同一样本多模态（RNA + ATAC + VDJ）统一调度与整合报告</span>
<span class="qs-card-cmd">multi run (sectioned CSV)</span>
</a>
<a class="qs-card mod-c6" href="c6.html">
<span class="qs-card-top"><span class="doc-module-tag">C6</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">C6 参数</span>
<span class="qs-card-desc">Sample Barcode 混样拆分、逐样本分析及可选 [crispr] 扰动捕获</span>
<span class="qs-card-cmd">multi run ([samples])</span>
</a>
<a class="qs-card mod-tools" href="tools.html">
<span class="qs-card-top"><span class="doc-module-tag">Tools</span><span class="qs-card-arrow">→</span></span>
<span class="qs-card-title">工具参数</span>
<span class="qs-card-desc">GTF 处理、BAM 转 FASTQ、长染色体切分、FASTQ 裁剪校验与配对检查</span>
<span class="qs-card-cmd">mkgtf / bam2fastq / fqsubC4</span>
</a>
</div>

## 入口选择建议

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">入口 01 · 单样本</span>
<span class="qs-guide-title">独立单样本分析</span>
<span class="qs-guide-body">独立文库直接使用对应模块的 <code>run</code> 命令（如 <code>rna run</code>、<code>atac run</code>、<code>vdj run</code>）即可启动端到端分析。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">入口 02 · 批量脚本</span>
<span class="qs-guide-title">批量脚本生成</span>
<span class="qs-guide-body"><code>rna multi</code> 与 <code>atac multi</code> 依据制表符清单在当前目录批量生成独立 <code>.sh</code> 脚本，核对无误后再投递集群。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">入口 03 · 联合 / 混样</span>
<span class="qs-guide-title">多组学及多样本混合</span>
<span class="qs-guide-body">统一使用 <code>multi run</code>：多模态实验在 CSV 中声明 <code>[rna]</code>、<code>[atac]</code>、<code>[vdj-*]</code>；C6 混样实验追加 <code>[samples]</code>（及可选 <code>[crispr]</code>）。</span>
</div>
</div>

## 参数配置核心原则

<div class="qs-guide-grid" markdown="0">
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">原则 01 · 默认值</span>
<span class="qs-guide-title">默认值机制</span>
<span class="qs-guide-body">省略的可选参数均采用推荐默认值，但注意并非所有参数都接受显式传入字符串 <code>auto</code>。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">原则 02 · 类型规范</span>
<span class="qs-guide-title">参数类型规范</span>
<span class="qs-guide-body">CLI 命令行中的布尔开关（如 <code>--no_bam</code>、<code>--end5</code>）无需传值；而在 Multi CSV 配置中，布尔值须明确写作 <code>true</code> 或 <code>false</code>。</span>
</div>
<div class="qs-guide-card" markdown="0">
<span class="qs-guide-kicker">原则 03 · 覆盖规则</span>
<span class="qs-guide-title">优先级与覆盖</span>
<span class="qs-guide-body">在多样本或多组学流程中，样本级特定配置与全局设置冲突时，以具体参数页面的分段继承与覆盖规则为准。</span>
</div>
</div>
