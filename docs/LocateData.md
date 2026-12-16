# 数据定位 (LocateData)

根据行列物理坐标或列名称定位提取单元格、指定列或切片区域。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：目标数据表。
* `mode` (String)：定位模式（`by_index`：行列数字坐标；`by_name`：表头列名）。
* `row` (Number)：行索引数字（0-based，在 `by_index` 模式下使用）。
* `column` (Number)：列索引数字（0-based，在 `by_index` 模式下使用）。
* `column_name` (String)：目标列名称（在 `by_name` 模式下使用）。
* `output_alias` (String)：定位获取后输出的数据或数据表变量名。

## 输出
> 根据模式返回单元格字符串或截取的数据表。
