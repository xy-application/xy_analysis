# 遍历数据行 (IterRow)

逐行循环读取表格中的每一条记录，配合流程控制循环操作处理每行数据。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `source` (DataFrame)：待遍历的数据表变量引用。
* `output_alias` (String)：迭代游标在上下文中的变量名称。

## 输出
> 无直接返回值（类型为 `void`）。执行后在流程上下文中注入循环迭代游标对象。

## 示例
```json
{
  "source": "customer_df",
  "output_alias": "current_row"
}
```
