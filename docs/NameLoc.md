# 列名定位 (NameLoc)

根据列名快速提取数据表中某一列或指定字段的数据子集。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待提取的数据表变量引用。
* `column_name` (String)：目标列名称。
* `output_alias` (String)：提取结果输出的变量名。

## 输出
> 返回提取出的单列或子集数据，类型为 `dataframe`。

## 示例
```json
{
  "source": "orders_df",
  "column_name": "amount",
  "output_alias": "amounts_df"
}
```
