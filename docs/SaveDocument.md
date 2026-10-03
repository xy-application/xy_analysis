# 保存文档 (SaveDocument)

将处理好的数据表快速导出保存为 CSV、Parquet 或 JSON 格式的本地磁盘文件。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `doc` (DataFrame)：待保存导出的数据表变量引用。
* `folder` (FilePicker)：目标保存文件夹目录。留空时保存至当前工作目录。
* `filename` (String)：保存的文件主名称（不包含扩展名）。留空则按时间戳自动命名。
* `extension` (String)：导出格式，可选 `csv`、`json` 或 `parquet`。

## 输出
> 返回保存成功后的完整文件绝对路径，类型为 `string`。

## 示例
```json
{
  "doc": "result_df",
  "folder": "C:/exports",
  "filename": "summary_2026",
  "extension": "csv"
}
```
