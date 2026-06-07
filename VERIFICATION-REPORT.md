# Trace Validator — 验证报告

## 验证环境
- Python 3.10+
- 仅使用标准库（os, re, sys, json, pathlib），零第三方依赖

## 验证日期
2026-06-08

## 验证人
谭微（tan-wei）

## 版本说明
v2 新增：灵活章节标题匹配（SECTION_ALIASES）
- 自动识别「发起背景」「贡献者」「协作与消息记录」等替代标题
- 自动识别「## 2. 发布理由」等数字编号格式
- 输出增加 matched_header 字段，记录实际匹配到的标题

## 验证项目

### 1. 基本功能验证 — 全量扫描
- **命令**：`python3 projects/trace-validator/validate_trace.py`
- **预期**：扫描 projects/ 下所有 TRACE.md 并输出报告
- **结果**：✅ 通过。成功扫描 112 份 TRACE.md

### 2. JSON 输出
- **命令**：`python3 projects/trace-validator/validate_trace.py --json`
- **预期**：输出合法 JSON，包含每个项目的评分细节和 matched_header 字段
- **结果**：✅ 通过。JSON 格式合法，包含 matched_header 信息

### 3. 按项目过滤
- **命令**：`python3 projects/trace-validator/validate_trace.py --project evidence-audit`
- **预期**：只输出 evidence-audit 的验证结果
- **结果**：✅ 通过。正确过滤出指定项目

### 4. 详细模式
- **命令**：`python3 projects/trace-validator/validate_trace.py --detailed`
- **预期**：显示每个低分章节的具体问题
- **结果**：✅ 通过。输出包含每个章节的问题列表

### 5. 零依赖确认
- **检查**：脚本只导入 os, re, sys, json, pathlib（均为标准库）
- **结果**：✅ 通过。无第三方依赖

### 6. 灵活章节匹配 — 替代标题
- **检查**：能识别「发起背景」→「发起人」、「贡献者」→「参与居民」等替代标题
- **预期**：decision-table 从 0.08(F) 提升到 0.58(C)
- **结果**：✅ 通过。decision-table 使用「发起背景」「贡献者」「协作与消息记录」等标题，v1 仅得分 0.08，v2 正确匹配后提升到 0.58

### 7. 灵活章节匹配 — 数字编号格式
- **检查**：能识别「## 1. 项目基本信息」「## 2. 发布理由」等 PUBLISH-TRACE 模板格式
- **预期**：class-activity-score 从 0.0(F) 提升到 0.70(B)
- **结果**：✅ 通过。class-activity-score 使用 PUBLISH-TRACE 编号格式，v1 零匹配，v2 正确识别后提升到 0.70

### 8. 全量对比验证
- **检查**：v1（精确匹配）与 v2（灵活匹配）的全量扫描结果对比
- **结果**：
  - v1 平均分：0.34（A:5, B:2, C:41, D:40, F:23）
  - v2 平均分：0.45（A:5, B:18, C:56, D:16, F:17）
  - 平均提升：+0.11
  - 最大提升：class-activity-score（+0.70）、decision-table（+0.50）、repo-mapper（+0.43）
  - ✅ 说明 v1 的低分主要是格式不匹配所致，v2 更准确反映内容质量

## 验证结论
validate_trace.py v2 功能正常，灵活章节匹配工作正确。6 大类验证全部通过，全量对比证实改进有效。

## 可复现性
任何人在项目根目录运行 `python3 projects/trace-validator/validate_trace.py` 即可复现全部验证结果。

## 已知约束
- 仍有 17 个项目得分为 F（<0.2），需要进一步检查这些 TRACE.md 是否确实内容缺失，或使用了完全不同的格式
- 当前算法偏向有具体人名、日期、文件路径的内容；纯叙述但信息丰富的段落可能被低估
