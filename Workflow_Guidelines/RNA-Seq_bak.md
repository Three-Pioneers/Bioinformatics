# RNA-Seq

~~~bash
exprData - diff	# 只在 rule 的名称里用
~~~

==解决下动物比对率较低的问题==



==还是使用 pvalue 但是使用 STAR 进行人、大小鼠，一般物种使用 hisat2 比对，使用 STAR 的意义是能减少多重比对率，能比原始比对和计数大概增加 10% 的计数率，但是对于增加差异基因于事无补，还会减少。同时使用双端计数==



==GO_KEGG 富集肯定要有注释的基因对吗，没有注释怎么直到他的功能呢==

~~~bash
# 只查看规则的关系，而不是样本间的关系
snakemake --rulegraph | dot -Tsvg > rulegraph.svg

snakemake -p --cores 64 --allowed-rules $(snakemake --cores 64 --list-rules | grep -vx hisat2)
~~~



==新增加 SigPadj 文件名称，使得 padj < 0..05 的作为正确差异显著的基因或者富集==

---

## Step1.QC.sh

1. md5sum 命令简化
2. multiqc --force 重跑强制覆盖原有报告和文件夹
3. fastp_stat 脚本简化，统计时对样本进行排序

## Step2.Mapping.sh

1. 下载最新的基因组（primary assembly）、GTF（all）、GFF3、Pep（all） 序列，重新建立 hisat2 索引，建立索引时加上了 splice_site、exon 两个文件
   人修改后比对率上升5%，不确定：111→116、toplevel - primary assembly、GTF 以及 hisat2-build 时的 ss、exon 谁的原因
   gzip 要统一版本，
2. 比对仍使用 hisat2。bowtie2 不含有剪切位点检测模式，无法判断一个 reads 横跨两个外显子的情况，不利于后续 rMATS 的使用；STAR 速度慢内存占用大
3. hisat2 加 --new-summary，更多软件可以识别且易人读，**hisat2 跑完后直接将结果 | 给 samtools 会等着，很慢，但是不产生中间文件少了 sam 文件的产生和删除**
4. 去掉了 samtools view，可以直接 samtools sort 转化 sam 文件为 bam，新增 samtools quickcheck 判断 bam 文件完整性
5. hisat2 去掉了 --dta，该参数专门用于转录本组装，会使得部分比对到两个外显子的 reads 由于比对到一端过短被认定为空比对而去掉，去掉该参数增加比对覆盖率和比对数
6. ~~增加 BAM 比对文件基本统计展示基本信息 samtools 实现~~（本处不需要，不需要对 bam 文件进行处理）
7. ~~第六条增加的 samtools flagstat 对 bam 文件进行初步统计，会把多个比对的结果都加上，凭空多出许多 reads~~

~~~bash
HISAT2 summary stats:
	Total pairs: 19525117	# 全部的双端读段，以下都以 pairs 计数
		Aligned concordantly or discordantly 0 time: 434759 (2.23%)	# unmapped reads，没有形成配对比对
		Aligned concordantly 1 time: 18030910 (92.35%)	# uniquely mapped reads
		Aligned concordantly >1 times: 1050978 (5.38%)	# multi mapped reads，形成正常配对，但有多处比对位置
		Aligned discordantly 1 time: 8470 (0.04%)	# discordant reads，都能比对，但配对关系异常
	Total unpaired reads: 869518	# 不匹配的 reads，以下都以 reads 计数
		Aligned 0 time: 691931 (79.58%)	# 79% 的 reads 单端 reads 一次也没有匹配上
		Aligned 1 time: 165902 (19.08%)	# 19% 的 reads 匹配了一次
		Aligned >1 times: 11685 (1.34%)	# 1% 的 reads 匹配了多次
	Overall alignment rate: 98.23%	# 总的 reads 减去 Aligned 0 time 的 reads 再除以总 reads
~~~

## Step3.GenesExpress.sh

1. **featureCounts 区分单端和双端测序，单端测序统计 reads 数量，双端测序统计 fragments 数增加 -p（BAM 是双端） --countReadPairs（统计 fragment），主要缺点是和历史双端分析对不上**
2. 新增 PCA 主成分分析，根据 Count 表判断表达模式接近的样本
3. ~~删除了 gene_id 和 gene_name 关联的交集表和并集 FPKM、COUNT、TPM 三张表格的 Cor、Violin 图，只保留原始计数后的图~~
4. **想增加一个基因聚类，找到表达模式相同的基因，也可作为后续关注的重点，试了下但是没有好的展示方式**
5. featureCounts 不要管多重比对，和比对到不同基因的外显子的情况，很复杂

## Step4.DiffGenes.sh

1. ~~多批次比对会因实验材料、实验条件等等各种因素产生必要的误差称为批次效应。处理方法找到变量中的不变量，根据不变量的变化倍数消除批次效应的影响，需提供历史分析的路径所产生的 Count 和 sample_info 表，这需要分析软件和软件版本一致，而我们由于双端使用了 Fragment 计数（单端可直接用），所以如果要和历史数据做批次效应需要重新分析对历史数据进行计数，而且不可避免的我们的软件版本要更新，所以要重新质控和比对。**然后需要和客户解释**~~

2. ~~**对于多个实验样本、多个药物剂量、多个时间点等因素，使用多因子基因差异表达分析，也就是让 DESeq2 考虑多个因素的比较方法，需要在配置文件中写明**，会根据多个因素重新评估模型，可能会导致不同的差异分析~~

3. 差异分析使用 padj，但是不明白 padj < 0.05 加上 |log2FC| > 1 的限制条件会使得差异基因变得那么少

4. Pvalue < 0.05 改成 Padj < 0.05，可是大量 Padj 是 NA 这咋办？
   发现大量 Padj 是由于低表达基因也就是 1000

5. 原始 COUNT 计算 CPM：每百万个基因计数中的基因数。该部消除了测序深度的影响


$$
CPM_{ij} = \frac{\text{基因 } i \text{ 在样本 } j \text{ 中的 COUNT}}{\text{样本 } j \text{ 中所有基因的 COUNT 之和}} \times 10^6
$$

6. 再算 log2(CPM + 1) 进行 z-score 计算。该步骤比较的是单一基因在不同样本之间的相对变化
   Xij：基因 i 在样本 j 中的表达量
   Xi：每个样本中基因 i 的平均值
   Si：基因 i 在全部样本中的样本标准差

$$
Z_{ij}=\frac{x_{ij}-\bar{x}_i}{s_i}
$$

## Step6.GO_KEGG_Enrichment.sh

1. 富集时会自动取背景集和注释集的交集，没有注释或者 GO 注释条目不符合的不会存在于背景集

~~~R
enrichment <- enricher(
gene = gene_id, universe = background,
TERM2GENE = unique(anno[, c("go", "ID")]),
TERM2NAME = unique(anno[, c("go", "name")]),
pAdjustMethod = "BH", pvalueCutoff = 1, qvalueCutoff = 1
)

# universe 是背景集参数，如果不指定，就会以注释集合也就是 GO_function 的所有集合作为背景
# 富集是计算比例，即差异基因中某个 GO 的占比和所有 GO_function 中所有基因的占比
~~~



## Step10.WGCNA

~~~python
# 10. WGCNA {#Step-10}

WGCNA用于寻找在不同样本中呈现相似表达变化的基因，并将它们划分为共表达模块。这些模块可能反映共同参与的生物学过程。分析从经过标准化的表达数据出发，保留表达可靠且具有一定变异的基因，不预先限定为差异基因；随后概括各模块的整体表达模式，分析其与实验分组或已提供表型的关联，并按模块成员度kME筛选候选枢纽基因。kME越高，表示该基因的表达模式越接近所属模块的整体模式，并不直接证明其具有调控作用。

本流程根据可用样本量选择分析方式：6–14个独立样本进行探索性分析，15个及以上进行常规分析；少于6个可用样本或有效基因不足100时跳过建网。模块与表型的关联以Pearson相关系数表示，正负分别代表同向和反向变化，显著性结合BH校正P值判断。灰色（grey）表示未归入有效模块的基因，不参与模块关联检验；模块颜色仅作编号，不代表特定功能。

```{python}
wgcna = Path("src/wgcna")
status = (wgcna / "WGCNA_status.txt").read_text(encoding="utf-8").strip()
print(status, "\n")
has_modules = status.startswith("COMPLETED") and "all genes are grey" not in status
if status.startswith("SKIPPED"):
    print("本次未进行建网。")
if "all genes are grey" in status:
    print("未识别出有效共表达模块，所有基因均归入grey。")
if status.startswith("COMPLETED"):
    exploratory = "EXPLORATORY" in status.upper()
    if exploratory:
        print("<p>当前样本量较小，模块及候选枢纽基因适合用于提出后续研究假设。关联采用双侧标签置换检验并进行BH校正，有限的样本组合会限制检验分辨率，相关系数较高也不一定达到显著性。留一法通过每次省略一个样本，观察既有模块关联是否明显改变，用于识别对个别样本较敏感的结果；它不能代替独立样本验证。</p>")
    power = (wgcna / "power_selection.txt").read_text(encoding="utf-8")
    for method, message in [
        ("sample_size_fallback", "本次网络拟合未达到预设目标，采用按样本量选择的经验软阈值；该选择不表示网络已达到理想拓扑结构，结果需谨慎解读。"),
        ("user_supplied", "本次网络采用项目预设的软阈值，拟合情况见下方诊断图。"),
        ("scale_free_fit", "本次软阈值依据网络拟合诊断选择，用于在保留基因关联的同时突出较强的共表达关系。"),
    ]:
        if f"selection: {method}" in power:
            print(message, "\n")
            break
    print("""
![样本聚类：分支越接近，表示整体表达模式越相似，可据此关注偏离其他样本的个体。](src/wgcna/sample_clustering.png){width=100%}

![软阈值诊断：比较不同权重设置下的网络拟合程度和连接强度。](src/wgcna/soft_threshold.png){width=100%}

![基因聚类与模块划分：树形分支反映基因表达模式的相似性，下方色条标出各基因的模块归属。](src/wgcna/gene_dendrogram_modules.png){width=100%}
""")
    if has_modules:
        print("![模块与表型关联：格内标注相关系数和BH校正P值，颜色显示关联的方向与强弱。](src/wgcna/module_trait_heatmap.png){width=100%}\n")
```

:::: {.table-results}

```{python}
#| table-id: wgcna-traits
#| tbl-cap: 模块与表型关联
#| table-align: center
#| head-align: center
#| body-align: center
#| caption-align: center

if has_modules:
    traits = pd.read_csv(wgcna / "module_trait_association.txt", nrows=30, sep="\t", encoding="utf-8", dtype=str, na_filter=False)
    trait_table = traits.to_markdown(index=False, tablefmt="html", disable_numparse=True)
    print(trait_table)
```

- module：共表达模块。
- trait：表型或编码后的分组变量。
- correlation：模块特征向量与表型的Pearson相关系数。
- pvalue：未经多重检验校正的P值。
- padj：BH校正后的P值。
- pvalue_asymptotic：相关系数的t近似P值。
- pvalue_method：本次使用的P值计算方法。
- permutations：使用的独立标签配置或置换次数。
- analysis_mode：小样本探索性或常规分析模式。

```{python}
if has_modules and exploratory:
    print("\n![留一法检查：比较省略不同样本后的相关系数，变化越大表示模块关联对个别样本越敏感。](src/wgcna/leave_one_out_association.png){width=100%}\n")
```

```{python}
#| table-id: wgcna-hubs
#| tbl-cap: 按模块成员度 kME 排序的候选基因
#| table-align: center
#| head-align: center
#| body-align: center
#| caption-align: center

if has_modules:
    hubs = pd.read_csv(wgcna / "candidate_hub_genes.txt", nrows=30, sep="\t", encoding="utf-8", dtype=str, na_filter=False)
    hub_table = hubs.to_markdown(index=False, tablefmt="html", disable_numparse=True)
    print(hub_table)
```

- id：基因原始编号，可附加基因名称。
- own_kME：基因与所属模块特征向量的相关系数。
- rank_in_module：按模块成员度排列的模块内名次。

::::
~~~

