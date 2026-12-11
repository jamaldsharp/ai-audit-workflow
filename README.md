# AI-Assisted Smart Contract Audit Workflow

将审计经验工程化：规则库 + 提示词模板 + 标准作业流程。

AI 负责机械化筛查，人类专注逻辑推理与业务风险判断。

## 工作流

Scope Mapping -> Manual Pass -> AI Assist -> Verification -> Report

## 目录结构

| 目录 | 说明 |
|---|---|
| rules/ | 漏洞检测规则库（含误报排除逻辑） |
| prompts/ | AI 审计提示词模板 |
| sop/ | 标准作业流程 |
| templates/ | 漏洞报告模板 |

## 工具链

- AI: Cline + Qwen
- Framework: Foundry
- Static Analysis: Slither, Aderyn

## Disclaimer

个人研究产出，不保证覆盖所有漏洞类型。
