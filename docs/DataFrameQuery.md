# 表达式查询 (DataFrameQuery)

输入条件表达式（如 `age >= 18`、`sales > 5000` 或 `city == 'Beijing'`），快速检索和过滤数据表中的目标记录。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待查询的数据表变量引用。
* `expr` (String)：查询条件表达式，支持常见比较与逻辑运算符。
* `output_alias` (String)：查询结果输出的数据表变量名。

## 输出
> 返回符合条件的全新数据表对象，类型为 `dataframe`。若无任何行匹配，则返回空数据表。

## 示例
```json
{
  "source": "employee_df",
  "expr": "age >= 18 & department == '研发部'",
  "output_alias": "filtered_df"
}
```
