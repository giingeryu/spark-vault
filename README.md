# Spark Vault - 灵感金库 ✨

将碎片化灵感和日常记录转化为有价值的内容选题。

## 简介

Spark Vault 是一个基于 Claude Code 的 skill，帮助内容创作者管理灵感、挖掘选题、智能分析和推荐创作方向。

## 功能特性

- 🎯 **初始化选题库** - 自动创建飞书多维表格模板
- 💡 **日记挖掘** - 从日常记录中提取选题灵感
- 🔍 **智能分析** - 自动补全选题的目标人群、痛点、差异化角度
- 📊 **选题推荐** - 根据优先级和热度推荐最值得创作的选题
- 📈 **数据报告** - 生成选题库统计报告

## 安装

1. 确保已安装 [Claude Code](https://claude.ai/code)
2. 确保已配置 lark-cli（用于飞书多维表格操作）
3. 将此 skill 复制到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/giingeryu/spark-vault.git
cp -r spark-vault ~/.claude/skills/
