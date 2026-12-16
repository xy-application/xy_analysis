# 多表关联 (JoinTables)

类似 Excel VLOOKUP 或 SQL Join，基于公共关联键合并两张数据表。

## 权限要求
> 无要求

## 运行参数

* `left_source` (DataFrame)：主表数据源。
* `right_source` (DataFrame)：副表数据源。
* `on_column` (String)：关联键列名。
* `join_type` (String)：关联方式（`left`、`inner`、`outer`）。
* `output_alias` (String)：合并输出的数据表变量名。

## 输出
> 返回关联合并后的数据表，类型为 `dataframe`。
