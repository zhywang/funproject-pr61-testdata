# funproject PR #61 review 测试数据

zhywang/funproject#61（spreadsheet-tool：Excel/CSV 查询工具）review 用的测试数据文件。

- `merged_A1_XFD1000.xlsx`（2 KB）—— 单个合并区域 `A1:XFD1000`（1000 行 × 16384 列）。复现合并填充无面积上限的 OOM（review 评论见 `MergedCellFiller.java` 与 `StreamingSheetReader.applyMergedRegions`）：用 `load_spreadsheet` 加载，填充会展开成约 1600 万个 HashMap 条目。
- `rows100001_cols10.xlsx`（2.9 MB）—— 100001 行 × 10 列纯数字。复现 POI 全量 DOM 的内存暴涨（第二轮 review 实测：-Xmx1024m 下占堆约 700MB，-Xmx256m 直接 OOM）。

两个文件均按 review 评论里记录的参数重建（第二轮原件随 /tmp 清空丢失），已验证：merged 文件的 sheet XML 含 `<mergeCell ref="A1:XFD1000"/>`；大文件恰好 100001 行 × 10 列。
