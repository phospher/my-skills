# my-skills

个人 DeepSeek Harness / Agent Skills 集合。

## Skills

| Skill | 说明 |
|---|---|
| [`my-writing-voice/`](my-writing-voice/) | 把输入内容改写成本人（知乎 / 微博 `Phospher`）的写作风格，去掉 AI 腔，让内容看起来是人工手写的。支持知乎回答、知乎长文、微博短帖三种场域。 |

`my-writing-voice` 的风格档案来自本人在知乎 1,408 条回答与文章、微博 100 条内容的归纳，包含本人原句样本与 AI 代笔腔反例，见 `my-writing-voice/references/`。

## 安装

把需要的 skill 目录复制到 DSH 的 skills 发现目录即可：

```bash
# 用户级（所有会话可用）
cp -R my-writing-voice ~/.dsh/skills/

# 或项目级（仅当前工作区）
cp -R my-writing-voice <project>/.dsh/skills/
```

安装后，agent 会按 `SKILL.md` frontmatter 里的 `description` 触发条件自动加载；也可以直接让 agent 读取 `SKILL.md` 与 `references/` 下两份参考文件后使用。

## 目录结构

```
my-skills/
└── my-writing-voice/
    ├── SKILL.md
    └── references/
        ├── voice-profile.md
        └── voice-samples.md
```
