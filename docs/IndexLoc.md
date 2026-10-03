# 坐标切片定位 (IndexLoc)

根据行号和列号快速获取或截取表格中的特定单元格或区域子集。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待提取的数据表变量引用。
* `row` (Number)：行物理索引位置（0-based 数字序号）。
* `column` (Number)：列物理索引位置（0-based 数字序号）。
* `output_alias` (String)：切片定位结果输出的变量名。

## 输出
> 返回定位切片后的数据表或单元格数据，类型为 `dataframe`。

## 示例
```json
{
  "source": "raw_df",
  "row": 0,
  "column": 2,
  "output_alias": "cell_value"
}
```
