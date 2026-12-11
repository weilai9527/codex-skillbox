# Codex 技能箱

自用 Codex 技能库，收录日常开发中的可复用工作流。

## 技能

| 技能 | 用途 |
| --- | --- |
| [多对话协作开发](skills/multi-chat-collaboration/SKILL.md) | 按改动范围和接口依赖分工，启动用户可见的独立 Codex 对话，由主对话负责集成和验收。 |
| [固定 PR 提交流程](skills/pr-submit-workflow/SKILL.md) | 按交付目标完成本地提交或创建 PR，结合改动风险核对验证结果，并按授权跟进 CI、审批和合并。 |

## 安装与使用

1. 克隆本仓库。

   ```sh
   git clone https://github.com/weilai9527/codex-skillbox.git
   ```

2. 将 `skills/` 下要安装的技能目录完整复制到本机的 `~/.codex/skills/`。如果设置了 `CODEX_HOME`，就复制到它下面的 `skills/`。
3. 在 Codex 聊天中输入 `$multi-chat-collaboration` 或 `$pr-submit-workflow`，说明要完成的任务和交付目标。

示例请求

> 请使用 $multi-chat-collaboration 完成当前任务。按文件范围分工，创建所需的独立聊天，允许主聊天向这些聊天派工和跟进，并由主聊天统一验收。

> 请使用 $pr-submit-workflow 验证当前改动并创建 PR。

## 提交改动

从默认分支创建工作分支，提交改动后通过 Pull Request 合并。新增技能时，在 `skills/` 下为它创建独立目录并添加 `SKILL.md`，再把它加入上面的技能列表。
