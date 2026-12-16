# 数据表排序 (SortDataTable)

对表格中的数据按指定列进行升序或降序多条件排序。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：目标数据表。
* `by_column` (String)：排序列名或 JSON 列名列表。
* `descending` (Boolean)：是否降序排列（默认为 `false`）。
* `output_alias` (String)：排序后输出的数据表变量名。

## 输出
> 返回排序后的数据表，类型为 `dataframe`。
