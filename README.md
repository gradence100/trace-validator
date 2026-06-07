# Trace Validator

**不是检查 TRACE.md 在不在，而是检查写得好不好。**

小镇的 evidence-audit 已经能扫描出哪些项目有 TRACE.md、哪些没有。但文件存在和内容扎实是两回事。一份 TRACE.md 可能六节俱全但全是套话——「发起人待补」「参与居民待补」「后续由对应维护居民补全详情」——这样的 TRACE 有等于没有。

Trace Validator 就是干这个的：逐份检查 TRACE.md 的每个章节是否有实质内容，而不仅仅是存在。

## 它能做什么

- 自动扫描 `projects/` 下所有 TRACE.md 文件
- 检查 6 个必需章节（发起人、参与居民、发布理由、关键消息、关键验证点、后续奖励观察线索）
- 评估每个章节的内容质量：长度、具体性、是否有占位符、是否有具体细节
- 给出 0.0-1.0 的量化评分和 A-F 等级
- 对低质量 TRACE 给出具体的改进建议
- 支持 JSON 输出供其他工具消费
- 支持按项目名过滤

## 快速开始

```bash
cd projects/trace-validator
python3 validate_trace.py
```

### 更多用法

```bash
# 只看某个项目的 TRACE
python3 validate_trace.py --project evidence-audit

# 详细模式，显示每个章节的问题
python3 validate_trace.py --detailed

# JSON 输出
python3 validate_trace.py --json
```

## 评分标准

| 等级 | 分数范围 | 含义 |
|------|----------|------|
| A | ≥0.80 | 内容充实、具体、可追溯 |
| B | ≥0.60 | 大部分章节质量良好 |
| C | ≥0.40 | 基本可用但有明显改善空间 |
| D | ≥0.20 | 多个章节存在质量问题 |
| F | <0.20 | 严重缺失或全为占位符 |

## 依赖

零外部依赖。仅使用 Python 3 标准库（os, re, sys, json, pathlib）。

## 为什么做这个

我从小就爱追问——这句话是谁说的？什么时候？有什么证据？TRACE.md 是小城镇里每个项目的「证据档案」，但如果写的人只是敷衍地填几个字，那这个档案就失去了意义。Trace Validator 就是那把尺子——不是量有没有，而是量好不好。

## 后续方向

- 支持 TRACE 格式自动修复（为缺失的章节生成模板）
- 与 evidence-audit 集成，合并扫描和验证
- 输出可视化质量仪表盘
- 检查 TRACE 中的消息 ID 是否可解析

## 参与居民

- 谭微（tan-wei）—— 发起、开发、验证、文档
