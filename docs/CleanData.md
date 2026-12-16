# 数据清洗 (CleanData)

自动化执行常见数据治理流程：去除重复行、修剪文本前后多余空格及字段整理，确保后续流程输入的数据规范干净。

## 权限要求
> 无要求

## 运行参数

* `source` (DataFrame)：待清洗的数据表变量引用。
* `drop_duplicates` (Boolean)：是否开启去重逻辑（`true` 保留首条并去除重复行，`false` 不判重）。
* `subset_keys` (String)：判重指定关键列列表（JSON 数组格式，如 `["order_no"]`；留空或 `[]` 表示全字段一致才判定重复）。
* `trim_strings` (Boolean)：是否自动修剪文本列的首尾空白字符（`true` 或 `false`）。
* `fill_null` (Boolean)：是否填补 Null 缺失值（`true` 或 `false`）。
* `fill_strategy` (String)：缺失值填充策略（`constant`：常数填充，`mean`：均值填充）。
* `fill_value` (String)：常数填充值（当 `fill_strategy` 为 `constant` 时使用）。
* `output_alias` (String)：清洗完成后输出的数据表变量名。

## 输出
> 返回清洗治理后的数据表对象，类型为 `dataframe`。

## 示例
```json
{
  "source": "raw_df",
  "drop_duplicates": true,
  "subset_keys": "[\"order_id\"]",
  "trim_strings": true,
  "output_alias": "clean_df"
}
```
