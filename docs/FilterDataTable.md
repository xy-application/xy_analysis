# 筛选数据表 (FilterDataTable)

按照一个或多个条件筛选表格数据，支持数值比较、文本包含、空值判断以及 AND/OR 逻辑组合，支持保留或剔除匹配行。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：待筛选的数据表变量引用。
* `filter_type` (String)：筛选方式，可选 `rules`（可视化条件规则集）或 `expr`（高级条件表达式串）。
* `mode` (String)：筛选模式，可选 `keep`（保留满足条件的行）或 `remove`（剔除满足条件的行）。
* `relation` (String)：条件组合逻辑关系，可选 `and`（满足所有条件）或 `or`（满足任意条件）。
* `rules` (String)：规则配置集（JSON 数组格式，每条规则包含 `column` 列名、`operator` 操作符与 `value` 比较值）。
* `expr` (String)：高级查询表达式串（当 `filter_type` 为 `expr` 时使用，如 `age > 18`）。
* `output_alias` (String)：筛选后输出的数据表变量名。

### 支持的操作符
* 相等与不等：`==`、`!=`
* 数值大小比较：`>`、`<`、`>=`、`<=`
* 文本匹配：`contains`（包含）、`starts_with`（以...开头）、`ends_with`（以...结尾）
* 空值判断：`is_null`（为空）、`is_not_null`（非空）

## 输出
> 返回筛选后的数据表对象，类型为 `dataframe`。

## 示例
```json
{
  "source": "orders_df",
  "mode": "keep",
  "relation": "and",
  "rules": "[{\"column\": \"status\", \"operator\": \"==\", \"value\": \"completed\"}, {\"column\": \"amount\", \"operator\": \">=\", \"value\": \"100\"}]",
  "output_alias": "valid_orders"
}
```
