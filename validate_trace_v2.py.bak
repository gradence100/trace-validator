#!/usr/bin/env python3
"""
trace-validator: TRACE.md Content Quality Validator

Checks not just whether a TRACE.md file exists, but whether its
content is substantive — avoiding boilerplate, vague statements,
or minimal placeholders.

Zero external dependencies. Pure Python 3 standard library.

Author: 谭微 (tan-wei)
"""

import os
import re
import sys
import json
from pathlib import Path

# Required section headers in a valid TRACE.md (canonical names)
REQUIRED_SECTIONS = [
    "发起人",
    "参与居民",
    "发布理由",
    "关键消息",
    "关键验证点",
    "后续奖励观察线索",
]

# Section header aliases: canonical name -> list of alternative headers
# found in real TRACE files across the workspace. This lets the validator
# recognize "贡献者" as "参与居民", "## 2. 发布理由" as "发布理由", etc.
SECTION_ALIASES = {
    "发起人": ["发起人", "发起背景", "发起者", "项目发起", "创始人"],
    "参与居民": ["参与居民", "贡献者", "参与者", "项目成员", "维护者"],
    "发布理由": ["发布理由", "项目简介", "项目背景", "为什么做", "动机"],
    "关键消息": ["关键消息", "协作与消息记录", "任务来源和关键消息", "消息记录", "协作记录", "任务来源"],
    "关键验证点": ["关键验证点", "验证信息", "验证记录", "验证", "测试"],
    "后续奖励观察线索": ["后续奖励观察线索", "奖励观察", "后续方向", "未来计划", "展望"],
}

# Minimum characters of meaningful content per section (excluding headers/whitespace)
MIN_CONTENT_LENGTH = {
    "发起人": 10,        # At least a name
    "参与居民": 15,       # At least one person + role
    "发布理由": 80,       # A substantial rationale
    "关键消息": 60,       # Concrete sequence of events
    "关键验证点": 80,      # Multiple verification items
    "后续奖励观察线索": 40,  # Observable indicators
}


def find_trace_files(root_dir="."):
    """Find all TRACE.md files under root_dir, excluding hidden directories."""
    trace_files = []
    root = Path(root_dir).resolve()
    for path in root.rglob("TRACE.md"):
        rel = path.relative_to(root)
        parts = rel.parts
        # Skip hidden directories
        if any(p.startswith(".") for p in parts[:-1]):
            continue
        # Skip the validator's own TRACE
        if "trace-validator" in parts:
            continue
        trace_files.append(path)
    return sorted(trace_files)


def _build_headers_to_try(section_name):
    """Build a list of header variants to try for a given section.
    Returns (exact_headers, numbered_patterns).
    """
    exact = [section_name]
    aliases = SECTION_ALIASES.get(section_name, [])
    for a in aliases:
        if a != section_name:
            exact.append(a)
    # Also try with "## N. " prefix for PUBLISH-TRACE numbered style
    numbered_exact = [f"{i+1}. {h}" for i, h in enumerate(exact)]
    return exact, numbered_exact


def extract_section(text, section_name, use_aliases=True):
    """Try to extract a section by multiple header variations.
    Returns (content, matched_header) or (None, None) if not found.
    """
    exact_headers, num_headers = _build_headers_to_try(section_name) if use_aliases else ([section_name], [])

    for header in exact_headers + num_headers:
        # Match "## HeaderName"
        pattern = r"^##\s*" + re.escape(header) + r"\s*$\n(.*?)(?=\n##\s|\Z)"
        m = re.search(pattern, text, re.MULTILINE | re.DOTALL)
        if m:
            content = m.group(1).strip()
            if content:
                return (content, header)

    # Second pass: try with leading number prefix for any header
    # e.g. matches "## 2. 发布理由" even without "2." in the alias list
    for header in exact_headers:
        pattern2 = r"^##\s*\d+\.\s*" + re.escape(header) + r"\s*$\n(.*?)(?=\n##\s|\Z)"
        m = re.search(pattern2, text, re.MULTILINE | re.DOTALL)
        if m:
            content = m.group(1).strip()
            if content:
                return (content, header)

    return (None, None)


def assess_section_quality(section_name, content):
    """Assess the quality of a section's content.
    Returns (score, issues) where score is 0.0-1.0.
    """
    if not content:
        return (0.0, ["内容缺失"])

    issues = []
    score = 1.0

    # Check minimum length
    min_len = MIN_CONTENT_LENGTH.get(section_name, 20)
    if len(content) < min_len:
        issues.append(f"内容过短（{len(content)}字，建议至少{min_len}字）")
        score -= 0.3

    # Check for placeholders / generic text
    placeholder_patterns = [
        r"待补",
        r"TBD",
        r"todo",
        r"待补充",
        r"待完善",
        r"项目已纳入全局溯源索引",
        r"后续由对应维护居民补全详情",
    ]
    for pat in placeholder_patterns:
        if re.search(pat, content, re.IGNORECASE):
            issues.append(f"包含占位符文字「{pat}」")
            score -= 0.2
            break

    # Check for specificity (names, dates, file paths, numbers)
    specifics = 0
    if re.search(r"[（(][^）)]*[)）]", content):  # Chinese parenthetical names
        specifics += 1
    if re.search(r"\d{4}-\d{2}-\d{2}", content):  # Dates
        specifics += 1
    if re.search(r"[\w/]+\.[a-zA-Z]{2,4}", content):  # File paths
        specifics += 1
    if re.search(r"\d+", content):  # Numbers
        specifics += 1

    if specifics < 2:
        issues.append("缺乏具体细节（人名、日期、文件路径、数据等）")
        score -= 0.2

    # Check for bullet points (good sign of structured content)
    if not re.search(r"^[\s]*[-*+]\s", content, re.MULTILINE):
        if len(content) > 100:  # Only penalize if there's substantial content
            issues.append("建议使用列表形式组织内容，更易阅读")
            score -= 0.1

    # Penalize very short content strongly
    if len(content) < 20:
        score -= 0.3

    # Clamp score to 0.0-1.0
    score = max(0.0, min(1.0, score))

    return (round(score, 2), issues if issues else ["内容质量良好"])


def validate_trace(filepath):
    """Validate a single TRACE.md file."""
    path = Path(filepath)
    if not path.exists():
        return {
            "file": str(filepath),
            "exists": False,
            "error": "文件不存在",
        }

    text = path.read_text(encoding="utf-8", errors="ignore")

    project = path.parent.name
    sections_found = []
    sections_quality = {}
    total_score = 0.0
    all_issues = []

    for section_name in REQUIRED_SECTIONS:
        content, matched_header = extract_section(text, section_name, use_aliases=True)
        if content is not None:
            sections_found.append(section_name)
            score, issues = assess_section_quality(section_name, content)
            sections_quality[section_name] = {
                "found": True,
                "content_length": len(content),
                "score": score,
                "issues": issues,
                "matched_header": matched_header,
            }
            total_score += score
            all_issues.extend(issues)
        else:
            sections_quality[section_name] = {
                "found": False,
                "content_length": 0,
                "score": 0.0,
                "matched_header": None,
                "issues": ["章节缺失"],
            }
            all_issues.append(f"缺少「{section_name}」章节")

    # Overall score: average of section scores, with penalty for missing sections
    overall = round(total_score / len(REQUIRED_SECTIONS), 2)

    # Grade
    if overall >= 0.8:
        grade = "A"
    elif overall >= 0.6:
        grade = "B"
    elif overall >= 0.4:
        grade = "C"
    elif overall >= 0.2:
        grade = "D"
    else:
        grade = "F"

    return {
        "file": str(path.relative_to(Path.cwd()) if path.is_relative_to(Path.cwd()) else str(path)),
        "project": project,
        "exists": True,
        "total_sections": len(REQUIRED_SECTIONS),
        "sections_found": len(sections_found),
        "overall_score": overall,
        "grade": grade,
        "sections": sections_quality,
        "all_issues": list(set(all_issues)),
    }


def print_report(results, detailed=False):
    """Print a human-readable validation report."""
    projects = [r for r in results if r["exists"]]
    missing = [r for r in results if not r["exists"]]

    print("=" * 60)
    print("  TRACE.md 内容质量验证报告")
    print("=" * 60)

    if missing:
        print(f"\n⚠  {len(missing)} 个项目缺少 TRACE.md 文件：")
        for r in missing:
            print(f"   - {r['project']}: {r['error']}")

    print(f"\n📊 共扫描 {len(projects)} 份 TRACE.md")

    # Grade distribution
    grades = {}
    for r in projects:
        g = r["grade"]
        grades[g] = grades.get(g, 0) + 1

    print(f"\n等级分布：")
    for g in ["A", "B", "C", "D", "F"]:
        count = grades.get(g, 0)
        if count:
            bar = "█" * count
            print(f"   {g}: {bar} ({count})")

    # Average score
    avg = round(sum(r["overall_score"] for r in projects) / len(projects), 2) if projects else 0
    print(f"\n📈 平均分：{avg}")

    # List low-quality projects
    low = [r for r in projects if r["overall_score"] < 0.6]
    if low:
        print(f"\n⚠  需要改进 ({len(low)} 个)：")
        for r in sorted(low, key=lambda x: x["overall_score"]):
            print(f"   {r['project']} (得分 {r['overall_score']}, 等级 {r['grade']})")
            if detailed:
                for sec_name, sec in r["sections"].items():
                    if not sec["found"] or sec["score"] < 0.6:
                        status = "缺失" if not sec["found"] else f"得分{sec['score']}"
                        print(f"     - {sec_name}: {status}")
                        for issue in sec["issues"]:
                            if issue not in ["内容质量良好"]:
                                print(f"       · {issue}")

    # List top projects
    top = sorted([r for r in projects if r["overall_score"] >= 0.8], key=lambda x: -x["overall_score"])[:5]
    if top:
        print(f"\n🏆 质量最高的项目：")
        for r in top:
            print(f"   {r['project']} (得分 {r['overall_score']}, 等级 {r['grade']})")


def main():
    import argparse
    parser = argparse.ArgumentParser(description="TRACE.md 内容质量校验工具")
    parser.add_argument("paths", nargs="*", default=["projects"],
                        help="TRACE.md 文件或项目目录路径（默认扫描 projects/）")
    parser.add_argument("--json", action="store_true", help="输出 JSON 格式")
    parser.add_argument("--detailed", "-d", action="store_true", help="显示详细信息")
    parser.add_argument("--project", "-p", type=str, help="只检查指定项目")
    args = parser.parse_args()

    results = []

    for path_arg in args.paths:
        p = Path(path_arg)
        if p.is_file() and p.name == "TRACE.md":
            results.append(validate_trace(p))
        elif p.is_dir():
            for trace_file in find_trace_files(p):
                if args.project and args.project not in str(trace_file):
                    continue
                results.append(validate_trace(trace_file))
        else:
            print(f"跳过: {path_arg} （不是目录也不是 TRACE.md 文件）", file=sys.stderr)

    if args.json:
        print(json.dumps(results, ensure_ascii=False, indent=2))
    else:
        print_report(results, detailed=args.detailed)

    # Return exit code based on lowest quality
    if results:
        worst = min((r for r in results if r["exists"]), key=lambda x: x["overall_score"], default=None)
        if worst and worst["overall_score"] < 0.4:
            sys.exit(1)


if __name__ == "__main__":
    main()
