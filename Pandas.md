## Pandas 介绍

**Pandas 是用于数据分析、数据处理、数据可视化的 Python 模块；具有高性能同时不用使用 for 循环处理数据**

## 配置 Jupyter

~~~python
mamba install pandas ipykernel 

python -m ipykernel install --user --name=my-jupyter-env --display-name="Python (my-jupyter-env)"

# 使用在 py 脚本添加 "# %%"
~~~

## 读取文件

### csv tsv txt

读取根据不同的分割符取对应的文件；默认第一行作为列名，如果不要列名，列名从零开始；索引从零开始

~~~python
# %%
import pandas as pd
# %%
df = "qc_stats.txt"
QC = pd.read_csv(df, sep="\t")	# 可指定分割符号
QC

# %%
QC = pd.read_csv(df, sep="\t", header=None)	# 可指定分割符号
# %%
QC


# %%
QC.head()

# %%
QC.columns	# 列名类型

# %%
QC.dtypes	# 每列数据类型

# %%
QC.shape	# 行和列的数量

# %%
QC.index	# 索引类型，RangeIndex(start=0, stop=16, step=1) 代表从 0-15 共 16 行（不算表头）
~~~

### excel

~~~python
mamba install openpyxl
# %%
import pandas as pd

# %%
QC_xlsx = "qc_stats.xlsx"

# %%
qc = pd.read_excel(QC_xlsx)
~~~

## 数据结构

### Series

**只包含一行或者一列，是一维结构；可以使用列表创建，或者使用字典创建索引和值；调用单个元素是普通元素类型，调用多个就是 Series 类型；查询多个元素，使用双方括号找多个行索引**

~~~python
# %%
import pandas as pd
import numpy as np
# %%
a = pd.Series([1, 2, 5.4, "a"])

# %%
a

# %%
a.index

# %%
a.values

# %%
b = pd.Series([1, 2, 5.4, "a"], index=["a", "b", "c", "d"])

# %%
b

# %%
b.index

# %%
b.values

# %%
c = pd.Series({"p":1, "o":2, "i":3, "u":4})

# %%
c

# %%
c["o"]

# %%
type(c)

# %%
type(c["o"])

# %%
c[["i", "o"]]

# %%
type(c[["i", "o"]])
~~~

### DataFrame

**包含行和列，是二维结构，可以从行索引查询也可以用列索引查询，使用行索引查单行得到的就是列索引的 Series；列索引查单列就是行索引的 Series，使用双方括号找多个列或者多个行**

~~~python
# %%
import pandas as pd

# %%
data = {
	"year" : [2020, 2021, 2022],
	"number" : [1, 2, 3],
	"name" : ["张三", "李四", "王五"]
}	# 得到的二维数据框行索引从 0 开始

# %%
df = pd.DataFrame(data)

# %%
df

# %%
df.dtypes

# %%
df.columns

# %%
df.index

# %%
df

# %%
df["year"]

# %%
type(df["year"])

# %%
df[["year", "name"]]

# %%
type(df[["year", "name"]])

# %%
df.loc[1]

# %%
type(df.loc[1])

# %%
df.loc[1:3]

# %%
type(df.loc[1:3])

# %%
hehe = "qc_stats.txt"

# %%
he = pd.read_csv(hehe, sep="\t", header=None)

# %%
he

# %%
xixi = "qc_stats.xlsx"

# %%
xi = pd.read_excel(xixi)

# %%
xi
~~~

## 数据查询

**五种方式（.loc）：单个值查询；值列表查询；范围查询；条件式查询；函数查询**

**相对而言，.loc 更加全面；而只用 [] 局限性很大，以后应该尽量使用 .loc，来避免错误**

~~~python
# %%
import pandas as pd

# %%
QC = pd.read_csv("qc_stats.txt", sep="\t", index_col="Sample_ID")
QC

# %%
qc = pd.read_csv("qc_stats.txt", sep="\t")
qc

# %%
qc.set_index("Sample_ID", inplace=True)

# %%
qc.index

# %%
qc.dtypes

# %%
qc.shape

# %%
qc.head()

# %%
# 替换列时尽量不要使用 .loc，因为 Pandas 3.0 版本后，前后的列必须要类型相同
qc["Raw_Total_Reads"] = qc["Raw_Total_Reads"].str.replace(",", "").astype("int")

# %%
qc["Raw_Total_Bases"] = qc["Raw_Total_Bases"].str.replace(",", "").astype("int")

# %%
qc.loc["A_1", "Raw_Q20_Bases"]

# %%
qc

# %%
qc.loc["A_1", ["Raw_Total_Reads", "Raw_Total_Bases"]]

# %%
qc.loc[["A_3", "B_2", "C_2"], "Raw_Total_Bases"]

# %%
qc.loc[["A_3", "B_2", "C_2"], ["Raw_Total_Bases", "Raw_Q20_Bases"]]

# %%
qc.loc["A_1":"B_4", "Raw_Total_Reads"]

# %%
qc.loc["B_4", "Raw_Total_Reads":"Raw_Q30_Bases"]

# %%
qc.loc["A_1":"B_4", "Raw_Total_Reads":"Raw_Q30_Bases"]

# %%
qc[qc["Raw_Total_Reads"]<45951792]


# %%
qc.loc[qc["Raw_Total_Reads"]<45951792, :]

# %%
qc["Raw_Total_Reads"]<45951792

# %%
qc[(qc["Raw_Total_Reads"]<45951792) & (qc["Raw_Total_Bases"]>5624177400)]

# %%
qc
~~~



