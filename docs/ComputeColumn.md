# 计算衍生列 (ComputeColumn)

基于现有列做简单公式算术（加、减、乘、除）计算并添加新列。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：目标数据表。
* `new_column_name` (String)：新列名称。
* `left_column` (String)：左操作列。
* `operator` (String)：运算符（`*`、`+`、`-`、`/`）。
* `right_column_or_val` (String)：右操作列或数值。
* `output_alias` (String)：输出的数据表变量名。

## 输出
> 返回添加计算列后的数据表，类型为 `dataframe`。
