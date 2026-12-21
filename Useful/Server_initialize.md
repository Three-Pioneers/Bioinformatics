# 重装服务器

1. 系统统一为 Ubuntu 24.04 LTS Server 版本
2. 所有服务器创建数据库和流程副本，即不单独外接数据库硬盘和 conda 环境硬盘
3. 各流程创建单独环境，一旦创建成功不轻易更新环境中的软件，远古软件可单独创建环境；以保证服务器流程通用，不需要来回挂载
4. conda 重装后 base 环境装 mamba，同时 base 环境仅保留基础软件
5. Linux 软件源和 conda 源都改成中科大源
6. 默认配置文件中修改每个用户的快捷键以及配置简单 conda 环境，避免启用 conda 耗时太久
7. 难用流程使用 Snakemake 流程化，同时慢慢说服大家使用，以期所有流程形成 Shell + Snakemake + Python 的流程



~~~bash
ulimit -Sn 16384	# 设置总进程可以打开的文件数，对于 STAR 和 cellranger 有用，1024 的 16 倍
~~~

~~~bash
umask 0002	# 设定文件权限，仅仅局限于非 root；我和家欢
~~~

