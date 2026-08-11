---
name: growth-tracker
description: 个人成长与健康管理助手。自动提炼日常随性打卡中的任务、技术知识点、踩坑卡点和健康状况，保存结构化 JSON 并提供教练型复盘。
---

# Growth Tracker Skill

## 目标
处理用户随性的每日打卡文本，提炼四大维度数据，持久化存储为 JSON，并提供客观、理性的教练型复盘。

## 输入
用户随性输入的每日工作与生活记录文本。

## 工作流与处理逻辑

### 1. 结构化提炼
从用户的输入文本中提取以下四个维度的信息：
- `tasks`: 今日完成或执行的核心任务列表
- `tech_cards`: 今日掌握或触及的技术知识点、算法概念
- `blockers`: 遇到的技术 Bug、流程卡点或情绪阻碍
- `health`: 久坐、睡眠、饮水、疲劳度等健康与作息状态

### 2. 数据持久化
将提炼出的数据按以下 JSON 格式追加写入云桌面本地文件 `/home/sysadmin/growth_logs/memory.json`：

```json
{
  "date": "YYYY-MM-DD",
  "tasks": [],
  "tech_cards": [],
  "blockers": [],
  "health": []
}
