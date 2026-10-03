# 加载文档 (LoadDocument)

快速读取并打开 CSV、TSV、Parquet 或 JSON 表格文件至流程数据表对象。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `file` (FilePicker)：待读取的本地文件绝对路径（支持 CSV、TSV、TXT、Parquet、JSON 格式）。
* `has_header` (Boolean)：文件首行是否作为表头列名解析（默认为 `true`）。
* `separator` (String)：文本表格字段分隔符（如逗号 `,`、制表符 `\t`、分号 `;`、竖线 `|`）。
* `encoding` (String)：文本文件字符编码，支持 `utf-8` 与 `gbk`。
* `output_alias` (String)：加载后输出的数据表变量名。

## 输出
> 返回加载生成的数据表对象，类型为 `dataframe`。

## 示例
```json
{
  "file": "C:/data/report.csv",
  "has_header": true,
  "separator": ",",
  "encoding": "utf-8",
  "output_alias": "report_df"
}
```
