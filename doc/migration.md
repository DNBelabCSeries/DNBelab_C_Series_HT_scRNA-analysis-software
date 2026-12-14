# 从 3.1 升级到 3.2

本文档总结了 DNBelab C Series™ HT 单细胞分析软件（`dnbc4tools`）从 3.1 升级至 3.2 的核心新特性、参考库与运行目录兼容性、算法升级以及需要适配的命令行和输出变更。顶部版本切换菜单可随时查阅 3.1 归档文档。

---

## 核心新特性：C6 多样本 RNA 与 CRISPR 扰动分析

3.2 版本新增 **C6 多样本 RNA 分析** 与可选的 **C6 CRISPR 扰动捕获**工作流，支持在单个物理文库中混合测序并按 Sample Barcode 自动拆分样本：

- **配置与读段顺序**：在 `multi run` 配置文件中使用 `[samples]` 区块声明样本名称与对应的 Sample Barcode 序列，软件会自动识别并启用 C6 多样本流程；C6 文库默认 `read_order,R2R1`（区别于传统 C4 流程）。
- **全局与逐样本交付**：
    - 针对总文库（`outs/rna/`）以及每个拆分样本（`outs/rna/per_sample_outs/<sample>/`）均交付完整基因表达矩阵，同时提供 MEX 目录、标准 `.h5` 与 `.h5ad` 格式；
    - 为各样本生成交互式 HTML 质控与聚类报告（`per_sample_outs/<sample>/<sample>_scRNA_report.html`）。
- **按样本拆分输出比对 BAM**：
    - `[rna] no_bam` 默认为 `false`，分别为各样本输出 `per_sample_outs/<sample>/<sample>_alignments.bam` 及其索引，未明确分样的 reads 归集为 `unassigned_alignments.bam`；设为 `no_bam,true` 时跳过所有 RNA/Oligo/未分配 BAM。
- **可选 C6 CRISPR 扰动捕获（`[crispr]`）**：
    - 在同一份 `multi` 配置中追加 `[crispr]` 分段与 `guides.csv`，即可联动完成 Protospacer calling（GMM 双高斯模型）与 sSeq 扰动差异表达分析，结果独立交付于 `outs/crispr/`；
    - `[crispr] no_bam` 默认同样为 `false`，输出未分配 BAM（`outs/crispr/unassigned_alignments.bam`）与逐样本 BAM（`outs/crispr/samples/<sample>/crispr.bam`）；已有归档的 C6 RNA 结果目录还可直接复用本地保留的 RNA ANCHOR 映射补跑 CRISPR。
- **双 UMI 独立校正**：针对 C6 双 UMI 文库结构，分别对两段 UMI 进行独立纠错与去重。

---

## 参考库与旧运行目录兼容性

- **参考库复用**：3.1 已构建的 RNA、ATAC 与 VDJ 参考目录可直接用于 3.2，无需全量重建。
- **参考完整性校验（新增）**：3.2 的 `rna mkref` 与 `atac mkref` 会在参考清单中记录 `genome_sha256` 与 `gtf_sha256` 摘要，并在每次运行比对前自动校验；若检测到参考文件被篡改或索引不完整，将直接给出 `REF-001` / `REF-002` / `REF-003` 明细错误码提示。
- **旧任务目录续跑边界**：**不建议**在 3.1 产出的任务目录上直接使用 3.2 的 `--resume` 断点续跑（3.2 启用了新的阶段指纹契约、输出目录命名与压缩断点格式）。升级后请为新任务指定新的 `--name` 或输出目录。

---

## 算法更新与指标说明

### 1. 单细胞 RNA (scRNA)
- **细胞内跨基因同 UMI 冲突过滤优化**：修复 3.1 边界判定缺陷，当同一细胞内同一个 UMI 比对到多个基因时，择优保留 read 数严格更高的主基因；若多基因 read 数相同，则剔除该歧义分子。
- **Cell Calling 自动预测增加上下限保护**：为自动细胞预测增加上下限约束，避免极端样本出现过低或过高估计；实际细胞识别仍需结合样本质控指标评估。
- **Oligo R2 过滤优化**：更新 Oligo Read 2 中条形码与结构序列的质控、纠错与过滤规则，减少不必要的数据丢弃。

### 2. 双物种区分算法升级 (Mixed-Species Classification)
- **双向背景预测带拟合模型**：以方向性连续背景预测带模型取代旧版固定硬阈值（如 1,000 UMI / 90% 纯度规则），并引入两阶段稳健 Huber 回归分别评估宿主与次级物种的背景泄露与方差；
- **ATAC 微珠感知建模**：联合考虑合并 bead 数（N1, N2...）与染色质开放深度，更准确区分跨物种多联体与高测序深度单细胞。

### 3. 单细胞 ATAC (scATAC)
- **Peak 与矩阵计数口径切换为 cutsite**：`cutsite` 模式统计经 9 bp 偏移修正后的 Tn5 实际插入切割位点端点（用于 Peak 召回与表达矩阵计数），而 FRIP、TSS 富集比例与 Cell Calling 仍严格基于去重后的唯一 fragment 统计。
- **MACS3 寻峰与新增指标**：Peak Calling 由 MACS2 迁移至 **MACS3**，新增 `--peak_signal`、`--peak_fragments` 与可选信噪比过滤 `--peak_snr_filter`；`singlecell.csv` 新增 `peak_region_cutsites` 列，报告同步展示 Chromap 可信比对率。

### 4. 单细胞 V(D)J (scVDJ)
- 更新链配对算法与全长重叠群（Full-length Contigs）拼接逻辑，并改进多线程抽样的确定性处理（跨运行对比需保持输入、参数与环境一致）。

---

## 工程行为与 CLI 预检变化

- **严格启动预检（Preflight）**：3.2 在启动计算前会校验 CLI 参数与 `multi.csv` 配置（例如禁止透传 `--limitBAM*` 等托管 STAR 参数、禁止同时配置互斥的 `no_bam` 与旧 `need_bam`），3.1 中曾被静默忽略的无效参数在 3.2 会直接报错拦截。
- **运行锁与诊断支持**：引入任务级运行锁（`logs/run.lock`）防止并发写坏目录；新增结构化错误码与 `REF-001`–`SYS-001` 明细提示（见[运行与排错](troubleshooting.md#错误代码分类)），并提供 `dnbc4tools validate-artifacts` 产物结构校验命令。

---

## 3.1 用户需要适配的变更

<a id="输出目录与格式变更"></a>

下表汇总了 3.1 已有流程在 3.2 中的输出、参数及配套工具变更：

### 输出目录、参数与工具变更对照

| 变更项 | 3.1 旧版 | 3.2 新版 | 适配说明 |
| :--- | :--- | :--- | :--- |
| **RNA 矩阵目录** | `raw_matrix/`<br>`filter_matrix/` | `raw_feature_bc_matrix/`<br>`filtered_feature_bc_matrix/` | 命名与 10X 标准对齐；同级新增压缩 `.h5` 矩阵与 `.h5ad`（纯计数）。 |
| **ATAC 矩阵目录** | `raw_peak_matrix/`<br>`filter_peak_matrix/` | `raw_peak_bc_matrix/`<br>`filtered_peak_bc_matrix/` | 命名规范化；同级新增压缩 `.h5` 矩阵。 |
| **ATAC 文本矩阵** | `matrix.mtx.gz` 用 `\t` 分隔 | `matrix.mtx.gz` 用**单空格**分隔 | 自定义解析脚本改用 `line.split()`（匹配任意空白字符）或标准 MatrixMarket 库。 |
| **ATAC BAM 开关与寻峰** | `--need_bam`（默认不输出）<br>MACS2 | **`--no_bam`（默认输出 BAM）**<br>**MACS3** / Python 3.14 | 跳过 ATAC BAM 请改用 `--no_bam`；运行环境需配套 MACS3 与 Python 3.14（安装包内置）。 |
| **C6 CRISPR 扰动（新增）** | 无 | `outs/crispr/`（可选） | 搭配 C6 `[samples]` RNA 启用 `[crispr]` 时生成；`[crispr] no_bam` 默认 `false`，输出 `unassigned_alignments.bam` 与逐样本 `samples/<sample>/crispr.bam`。 |
| **批量分析脚本** | 写入分析输出目录 | **仅在当前终端工作目录**生成 `.sh` | 在当前目录执行生成的脚本；`--outdir` 仅指定结果交付目录；同名脚本不覆盖。 |
| **`bam2fastq` 工具** | `--library-type` / `--oligo-layout` | `--format` / `--read-order` | 支持 `c4-rna`、`c6-rna`、`c4-oligo`、`c6-oligo`、`atac`、`crispr`；详见[工具参数](parameter/tools.md#bam-转-fastq-bam2fastq)。 |
| **`fqsubC4` / `chromsplit` / `library-pair-check`** | `fqsubC4` v1.x<br>`chromsplit` 长参数 | `fqsubC4` v2.0（`-T` 预设、双端、`fqvalidator`）<br>`chromsplit` 短参数<br>新增 `library-pair-check` | 更新自定义调用脚本的参数名；C4 建库可用 `library-pair-check` 预检 cDNA/Oligo 配对指纹。 |

---

## 3.1 → 3.2 快速升级自查清单

1. **检查运行脚本参数**：将 ATAC 脚本中的 `--need_bam` 替换为 `--no_bam`（若无需 BAM）；确认未向 `--star_parameters` 透传 `--limitBAM*` 等受管参数。
2. **检查下游读取路径**：将旧脚本中的 `filter_matrix/`、`filter_peak_matrix/` 分别更新为 `filtered_feature_bc_matrix/`（或直接改读 `.h5` / `.h5ad`）与 `filtered_peak_bc_matrix/`。
3. **核对 ATAC 统计口径**：确认下游知晓 Peak 矩阵已切换为 `cutsite` 计数，且 `matrix.mtx.gz` 改为单空格分隔。
4. **新建输出目录**：勿在 3.1 旧结果目录上直接运行 3.2 `--resume`，建议为 3.2 任务使用新的 `--name`。
5. **同步辅助工具参数**：若流水线中调用了 `misc/` 下的 `bam2fastq`、`fqsubC4` 或 `chromsplit`，请对照[工具参数说明](parameter/tools.md)更新参数。
