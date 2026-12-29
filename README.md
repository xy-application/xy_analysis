# 📊 Excel 与表格快速处理 (Table Analysis)

[![Plugin Version](https://img.shields.io/badge/version-0.57.1-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Analysis-indigo.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

面向大规模数据分析与自动化处理的企业级精炼表格处理套件。专为海量数据流式清洗、多条件/表达式复杂检索、多表 VLOOKUP 关联、分类汇总及微秒级表格运算量身定制。

---

## 📖 简介 (Overview)

`xy_analysis` 提供高吞吐、低内存占用的 11 大精炼表格处理核心算子：
- **高效批处理与流式计算**：基于 Rust + Polars 向量化内核，支持全量内存与 `Lazy Engine` 延迟流式模式，微秒级处理千万级数据行。
- **原生 Excel 全格式支持**：原生解包与流式导出 `.xlsx`、`.xls`、`.xlsm`、`.xlsb` 格式，支持自定义工作表 (`sheet_name`)。
- **一站式数据清洗与治理**：开箱即用的去重 + 剔除首尾空格 + 空值填补（`CleanData`）、列重命名与子集重构（`ManageColumns`）。
- **统一模式筛选**：支持可视化规则集与高级表达式双模式筛选（`FilterDataTable`）。
- **企业级高阶算子**：支持多表关联/VLOOKUP（`JoinTables`）、分类分组汇总（`GroupByAgg`）、多列联合排序（`SortDataTable`）、衍生公式列计算（`ComputeColumn`）。
- **统一切片与检索**：支持基于行列数字坐标与表头列名的统一定位切片（`LocateData`）。
- **轻量迭代与协同**：提供常数时间复杂度行数统计（`RowsCount`）与轻量化游标循环迭代（`IterRow`）。

---

## 🛠️ 11 大精炼核心算子速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `LoadDocument` | 加载文档 | 快速载入 Excel (.xlsx/.xls)、CSV、TSV、Parquet、JSON 数据表格，支持选择 Sheet 与 Lazy 引擎 | `dataframe` |
| `SaveDocument` | 保存文档 | 流式导出数据表为 Excel (.xlsx)、CSV、Parquet 或 JSON 文件 | `string` |
| `FilterDataTable` | 筛选数据表 | 支持可视化规则集与高级条件表达式双模式筛选，保留或剔除匹配行 | `dataframe` |
| `ManageColumns` | 列管理 | 一站式列重命名、列删除及列子集选择提取 | `dataframe` |
| `CleanData` | 数据清洗 | 一站式按关键列去重、文本前后空格剔除与 Null 缺失值填补 | `dataframe` |
| `SortDataTable` | 数据表排序 | 对表格中的数据按指定列进行升序或降序多条件排序 | `dataframe` |
| `GroupByAgg` | 分组聚合 | 按指定分组列分类汇总数据，计算求和、平均值、计数或最大最小值 | `dataframe` |
| `JoinTables` | 多表关联 | 类似 Excel VLOOKUP 或 SQL Join，基于公共关联键合并两张数据表 | `dataframe` |
| `ComputeColumn` | 计算衍生列 | 基于现有列做简单公式算术（加、减、乘、除）计算并添加新列 | `dataframe` |
| `LocateData` | 数据定位 | 根据行列物理数字坐标或表头列名统一定位提取单元格或切片区域 | `dataframe` |
| `RowsCount` | 获取行数 | 快速获取数据表现存总记录行数 | `number` |
| `IterRow` | 遍历数据行 | 初始化数据表遍历游标与迭代状态，协同循环流控动作 | `void` |

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_analysis",
  "name": "Excel 与表格快速处理 (Table Analysis)",
  "version": "0.52.0",
  "group": "Analysis",
  "group_icon": "📊",
  "description": "提供海量 Excel、CSV 表格数据的快速读取、多条件与表达式筛选、多表关联、分类汇总与报表导出功能",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
