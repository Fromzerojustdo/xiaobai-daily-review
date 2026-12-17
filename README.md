# 小白日复盘 Skill · v0.2.0

提供当天笔记即可，也可附上相关历史或当前行动实验。
反馈按需选用看见、信号、洞察、挑战、追问、决策、行动。遇到反例会重新审视旧判断，平凡的一天可以不追问、不加任务。

## 使用
1. 在支持 Agent Skills 的 Agent 中，将本仓库根目录作为 `xiaobai-daily-review` Skill 安装到产品指定位置，或打开仓库并明确要求读取 `SKILL.md` 及其引用文件。GitHub 本身不执行 Skill。
2. 提供当次输入或授权数据源。
3. 调用示例：按我的日复盘 Skill 分析今天的记录。
4. 审阅结果，根据 `AGENTS.md` 迭代。

## 隐私
仓库只保存方法、空白模板、合成案例和变更记录。真实日记、账单、凭证、原始附件和报告不得提交；提交前检查差异。

## 验收
`python tests/validate_structure.py` 检查仓库结构。v0.2.0 已通过 `tests/acceptance.md` 中的九组合成场景测试，尚未用真实日记做端到端验证。

## 来源
由 `xiaobai-personal-skills` v0.1.0 拆分，原提交 `47c3915d56c0f6a73bbc984f25aede4c6c496b31`。拆分时保留了原有内容和模板，并在独立仓库重新建立 Git 历史。

格式参考：https://agentskills.io/specification
