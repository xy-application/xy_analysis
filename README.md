# 📊 Excel 与表格快速处理 (Table Analysis)

[![Plugin Version](https://img.shields.io/badge/version-0.50.5-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Analysis-indigo.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)

面向大规模数据分析与自动化处理的企业级数据表格处理套件。专为海量数据流式清洗、多条件复杂检索、列模式重组及微秒级数据表格运算量身定制。

---

## 📖 简介 (Overview)

`xy_analysis` 提供高吞吐、低内存占用的数据表格处理能力：
- **高效批处理计算**：支持大规模数据表格在统一内存模型下的极速筛选与重排。
- **内存安全与低占用**：紧凑的高性能列式内存布局，内存占用低，支持千万级行记录毫秒级响应。
- **灵活的数据清洗与治理**：开箱即用的多条件可视化过滤（`FilterDataTable`）、多列键值去重与空白修剪（`CleanData`）、列重命名与子集重构（`ManageColumns`）。
- **多样化切片与检索**：支持简洁条件表达式查询（`DataFrameQuery`）、基于行列物理坐标的定位（`IndexLoc`）及列名提取（`NameLoc`）。
- **轻量迭代与协同**：提供常数时间复杂度行数统计（`RowsCount`）与轻量化游标循环迭代（`IterRow`）。

---

## ✨ 核心特性 (Features)

- **高性能执行引擎**：向量化执行核心，轻松应对海量数据清洗与计算需求。
- **多格式高效 IO**：原生流式解析与导出 `CSV`、`TSV`、`Parquet` 及 `JSON` 数据表格。
- **声明式与可视化过滤**：既支持界面化多字段 `keep` / `remove` 规则集组合，也支持直通简洁条件表达式的高阶查询。
- **列结构快速重排**：一站式完成重命名、丢弃冗余字段与重构所需列顺序。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- |
| `LoadDocument` | 加载文档 | 快速载入 CSV、TSV、Parquet、JSON 数据表格 | `dataframe` |
| `SaveDocument` | 保存文档 | 流式导出数据表为 CSV、Parquet 或 JSON 文件 | `string` |
| `FilterDataTable` | 筛选数据表 | 可视化多条件数据表筛选，支持数值/文本/空值与 AND/OR 组合 | `dataframe` |
| `ManageColumns` | 列管理 | 一站式列重命名、列删除及列子集选择提取 | `dataframe` |
| `CleanData` | 数据清洗 | 按指定关键列去重与文本两端空格修剪 | `dataframe` |
| `DataFrameQuery` | 表达式查询 | 输入简洁条件表达式极速检索数据 | `dataframe` |
| `IndexLoc` | 坐标切片定位 | 基于行列物理索引切片提取单元格或局部子集 | `dataframe` |
| `NameLoc` | 列名定位 | 基于指定列名定位并提取特定列子集 | `dataframe` |
| `RowsCount` | 获取行数 | 快速获取数据表现存总记录行数 | `number` |
| `IterRow` | 遍历数据行 | 初始化数据表遍历游标与迭代状态，协同循环流控动作 | `void` |

---

## 📚 详细参数说明与使用参考 (Detailed Reference)

### 1. 文件加载与持久化 (I/O Operations)

#### `LoadDocument` - 加载文档
解析磁盘文件并加载为内存数据表。
- **输入参数：**
  * `file` (FilePicker)：待读取的本地文件路径（支持 CSV, TSV, Parquet, JSON）。
  * `has_header` (Boolean)：第一行是否作为字段名解析（默认 `true`）。
  * `separator` (String)：文本表格字段分隔符（CSV 默认为 `,`，TSV 选 `\t`）。
  * `encoding` (String)：文件编码集（中文 Windows 环境可指定 `gbk`）。
  * `output_alias` (String)：存储加载生成数据表实体的上下文变量名。
- **输出类型：** `dataframe`

#### `SaveDocument` - 保存文档
将内存中的数据表导出至本地文件。
- **输入参数：**
  * `doc` (DataFrame)：待持久化的数据表对象。
  * `folder` (FilePicker)：输出存储的磁盘文件夹路径。
  * `filename` (String)：保存的文件主名称（无需后缀）。
  * `extension` (String)：导出格式（可选 `csv`、`json`、`parquet`）。
- **输出类型：** `string`（保存后的完整文件绝对路径）

---

### 2. 表格清洗与列治理 (Data Cleaning & Column Management)

#### `FilterDataTable` - 筛选数据表
支持多字段与多层级条件组合过滤。
- **输入参数：**
  * `source` (DataFrame)：输入的目标数据表。
  * `mode` (String)：`keep`: 保留满足条件的行；`remove`: 剔除匹配行。
  * `relation` (String)：多条规则之间的逻辑关系（`and` / `or`）。
  * `rules` (String)：规则配置集合（包含列名、操作符与比对基准值）。
  * `output_alias` (String)：过滤后的数据表变量名。
- **输出类型：** `dataframe`

#### `ManageColumns` - 列管理
一次性完成列重命名、冗余列移除与目标列重排。
- **输入参数：**
  * `source` (DataFrame)：目标数据表。
  * `rename_map` (String)：形如 `{"old_col": "new_col"}` 的映射 JSON。
  * `drop_columns` (String)：形如 `["col_a", "col_b"]` 待丢弃的列名 JSON 列表。
  * `select_columns` (String)：形如 `["id", "name", "price"]` 指定按序提取的子集 JSON 列表。
  * `output_alias` (String)：处理后的新数据表变量名。
- **输出类型：** `dataframe`

#### `CleanData` - 数据清洗
- **输入参数：**
  * `source` (DataFrame)：输入的原始数据表。
  * `drop_duplicates` (Boolean)：是否开启去重逻辑。
  * `subset_keys` (String)：判定重复的特定列列表，留空基于全列判重。
  * `trim_strings` (Boolean)：是否自动修剪文本列首尾空白。
  * `output_alias` (String)：清洗后的数据表变量名。
- **输出类型：** `dataframe`

---

### 3. 数据定位与高级检索 (Locating & Query Expressions)

#### `DataFrameQuery` - 表达式查询
使用简洁高效的表达式直接完成条件检索过滤。
- **输入参数：**
  * `source` (DataFrame)：输入的数据表。
  * `expr` (String)：表达式字符串（例如：`age > 18 & status == 'active'`）。
  * `output_alias` (String)：结果变量名。
- **输出类型：** `dataframe`

#### `IndexLoc` 与 `NameLoc` - 坐标与列名切片
- **`IndexLoc`**：
  * `source` (DataFrame)：输入数据表。
  * `row` (Number)：行物理索引（0-based 数字）。
  * `column` (Number)：列物理索引（0-based 数字）。
- **`NameLoc`**：
  * `source` (DataFrame)：输入数据表。
  * `column_name` (String)：目标列名。
  * `output_alias` (String)：提取变量名。

---

### 4. 统计与循环迭代 (Row Count & Iteration)

#### `RowsCount` - 获取行数
- **输入参数：** `source`（目标表）、`output_alias`（存储计数值的变量名）。
- **输出类型：** `number`

#### `IterRow` - 遍历数据行
- **输入参数：**
  * `source` (DataFrame)：目标数据表。
  * `output_alias` (String)：循环过程中承载单行数据的游标变量名。
- **协同机制：** 与流程控制模块中的循环动作联动，实现针对每一行数据的稳定遍历处理。
- **输出类型：** `void`

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_analysis",
  "name": "Excel 与表格快速处理 (Table Analysis)",
  "version": "0.50.5",
  "group": "Analysis",
  "group_icon": "📊",
  "description": "提供海量 Excel、CSV 表格数据的快速读取、多条件筛选、数据清洗去重与报表导出功能",
  "actions": [...]
}
```
 
---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
