# 分组聚合 (GroupByAgg)

按指定分组列分类汇总数据，计算求和、平均值、计数或最大最小值。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：目标数据表。
* `group_by_columns` (String)：分组列名。
* `agg_column` (String)：目标聚合列。
* `agg_function` (String)：聚合函数（`sum`、`mean`、`count`、`min`、`max`）。
* `output_alias` (String)：汇总输出的数据表变量名。

## 输出
> 返回分类汇总的数据表，类型为 `dataframe`。
