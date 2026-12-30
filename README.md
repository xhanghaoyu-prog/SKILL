# Prompt Master for Muse

把粗略需求写成一条可直接复制使用的高质量提示词，默认目标是 Meta 的个人智能体 Muse，也可以为其他 AI 工具写。

改编自 [nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) v1.8.2，遵循 MIT 协议，原版权声明见 [LICENSE](LICENSE)。

## 适配 Muse 的改动

- 默认目标是 Muse，不点名工具时按 Muse 任务简报来写
- 新增 Template O（Muse 任务简报）：目标、背景与已有决定、输入材料、范围与权限边界、约束、交付物、验收与验证、停下来问用户的条件
- 利用 Muse 的记忆、工具和权限审批：先查记忆和文件，实时信息去源头核实，对外发送、花钱、删除前先批准
- 手动调用：只有明确说「调用 prompt_master」或「用提示词 skill」时才启用，平时不打扰正常任务
- 提示词和说明使用用户粘贴的语言

## 安装到 Muse

把本仓库文件放到 Muse 的自定义 skill 目录：

```text
~/workspace/custom-skills/prompt_master/
  SKILL.md
  skill.yaml
  LICENSE
  README.md
  references/
    templates.md
    patterns.md
```

## 使用

在 Muse 里说：

```text
调用 prompt_master，帮我把这个需求写成提示词：<你的粗略需求>
```

它会给出一条可直接复制的提示词，并说明目标工具和优化了什么。如果目标是 Muse 且任务可执行，它还会问你要不要直接运行。
