# Spec Kit Starter

> 大道至简：一句话需求 → 规格 → 计划 → 任务 → 实现 → 构建 → 交付

## 使用步骤
1. 在 Issues → New issue → 选择 **一句话需求**
2. AI/承包商会把需求写入 `/specs`（vision/plan/features）
3. 生成的任务会放到 `/tasks`
4. AI 生成代码 → 提交到 `/src`
5. GitHub Actions (`.github/workflows/ci.yml`) 自动构建
6. 构建产物出现在 Actions Artifacts 或 Releases

## 目录说明
- `/specs`：自然语言规格（需求、计划、功能卡）
- `/tasks`：任务拆解清单
- `/src`：代码实现（AI 生成）
- `.github/`：Issue 模板 + 自动构建工作流
- `.devcontainer/`：Codespaces 配置（预装扩展）

---
