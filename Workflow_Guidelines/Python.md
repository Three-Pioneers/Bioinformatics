# Module

## sys

~~~python
import sys

if len(sys.argv) != 3:	# sys 的 argv 列表包括脚本本身
    print("Usage: python gene_name_result_stats.py gene_name.txt gene_id_dir")
    sys.exit(2)
~~~

| 写法        | 含义           | 示例                           |
| ----------- | -------------- | ------------------------------ |
| sys.exit(0) | 正常结束       | 成功生成 file                  |
| sys.exit(1) | 一般性错误     | 写入 file 失败                 |
| sys.exit(2) | 命令行参数错误 | 脚本需要三个参数，却只传入两个 |

---

## Path

~~~python
from pathlib import Path

data = Path("data")	# 转换成 Path 类型
bin = Path.cwd()	# 打印当前工作
~~~

---

## Pandas

~~~python
import pandas as pd

df = pd.read_csv(
    "file.txt",
    sep="\t",	# "\t" 分割
    header=0,	# 默认参数，以第 0 行作为表头；不用则为 None
    skiprows=3,	# 跳过行的数量
    index_col=["Chr"],	# 这样会看着奇怪，除[2, 1]外其余第二行其余元素为空，应该有设置方法；也可以用索引
    low_memory=False,	# 一次性全部读入，否则将分块读入，每一块推断数据类型，最后合并若推断不一致报错
    dtype=str,	# 指定数据类型，若设定，则不用 low_memory，同时空值会变成 NaN,
    keep_default_na=False,	# 空单元格不会变成 NaN
    comment=None,	# 默认值就是 none，comment="#" 会去掉行首为 # 的行，或者行中 # 字符之后的行
    quoting=3,	# 双引号作为普通字符串，不去找下一个双引号
    nrow=30	# 只读取前三十行
)


df = pd.read_csv("file.txt", sep="\t", low_memory=False, quoting=3, keep_default_na=False)

df.to_csv("output.txt", sep="\t", index=False, quoting=3, lineterminator="\n")
df.to_excel("output.xlsx", index=False)
~~~

==Pandas 行索引可以不唯一==