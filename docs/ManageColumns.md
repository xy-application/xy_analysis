# 列管理 (ManageColumns)

一站式完成数据表的列重命名、冗余列删除、指定子集列提取及顺序重排。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待整理的数据表变量引用。
* `rename_map` (String)：列重命名映射表（JSON 对象，形如 `{"old_name": "new_name"}`）。
* `drop_columns` (String)：待剔除的列名清单（JSON 数组，形如 `["col_a", "col_b"]`）。
* `select_columns` (String)：待保留与提取的列名清单（JSON 数组，形如 `["id", "name", "price"]`；留空或 `[]` 表示保留其余所有列）。
* `output_alias` (String)：整理完成后输出的数据表变量名。

## 输出
> 返回列结构整理后的全新数据表对象，类型为 `dataframe`。

## 示例
```json
{
  "source": "raw_df",
  "rename_map": "{\"cust_nm\": \"客户姓名\"}",
  "drop_columns": "[\"temp_id\"]",
  "select_columns": "[\"客户姓名\", \"age\", \"amount\"]",
  "output_alias": "clean_cols_df"
}
```
