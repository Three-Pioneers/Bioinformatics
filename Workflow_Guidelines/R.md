==读取写入文件全部使用 read.table()、write.table()；处理数据全部使用 tidyverse；建立统一规范标准==

## Header

### 传参

~~~R
args <- commandArgs(TRUE)	# TRUE 即 trailingOnly = TRUE，只返回用户传给脚本的参数，不包含 R 自身的启动参数
if (length(args) != 6) {
  stop("用法：Rscript volcano.R All_genes_exprData.txt A_vs_B Sig_metric P_cutoff log2FC_cutoff output_dir")
}	# R 中 args 数量不包括脚本数；但是 Python 中包含脚本本身

P_cutoff = as.numeric(args[4])	# args 默认传入字符串，数值型需要转化
~~~

### 装包

~~~R
install.packages(c("BiocManager", "tidyverse", ))

BiocManager::install(c("clusterProfiler", "DESeq2", ))
~~~

### 载包

~~~R
suppressMessages(library(tidyverse))	# suppressMessages() 去掉了载入包时没用的信息
~~~



## File

### 读取

~~~R
data <- read.table(args[1], header = T, sep = "\t", quote = "", check.names = F, comment.char = "")
# 不加 as.is = TRUE，因为从 R=4.0.0，字符型不会再默认转化为 factor。factor 是分类型向量，适合于统计、分组、绘图等
# quote = "", 不加如果元素中出现引号，会一直找到下一个引号为止，两个引号中间的作为一个元素
# check.names = F，不转化列名，就是列名保持原样，如果列名要计算或者转义，就 T
# comment.char = ""，不加 # 后面的都不做元素处理
~~~

### 写入

~~~R
write.table(heatmap_input, file.path(outdir, "heatmap_input.txt"), sep = "\t", quote = F, row.names = F)
# quote = F，去掉读取表格时的引号，不加产生的表格元素就会被双引号包围
# row.names = F，不要行名
~~~

