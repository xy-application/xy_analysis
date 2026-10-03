# 获取行数 (RowsCount)

快速获取当前数据表中包含的有效记录总行数。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待统计记录数的数据表变量引用。
* `output_alias` (String)：记录行数统计结果输出的变量名。

## 输出
> 返回数据表的总行数，类型为 `number`（整数）。

## 示例
```json
{
  "source": "customer_df",
  "output_alias": "total_rows"
}
```
