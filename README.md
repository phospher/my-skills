# my-skills

个人写作类 Skills 集合。

## Skills

| Skill | 说明 |
|---|---|
| [`my-writing-voice/`](my-writing-voice/) | 把输入内容改写成本人（知乎 / 微博 `Phospher`）的写作风格，去掉 AI 腔，让内容看起来是人工手写的。支持知乎回答、知乎长文、微博短帖三种场域。 |

`my-writing-voice` 的风格档案来自本人在知乎 1,408 条回答与文章、微博 100 条内容、CSDN 博客 15 篇技术长文的归纳，包含本人原句样本与 AI 代笔腔反例，见 `my-writing-voice/references/`。覆盖知乎回答、知乎长文、微博短帖、技术长文四种场域。

## 使用

每个 skill 都是一个自包含目录：核心是 `SKILL.md`（frontmatter 里写明触发条件），需要时再附 `references/` 下的参考文件。

- **直接调用**：让 agent 读取 `SKILL.md` 及其参考文件，再把要处理的文字交给它。
- **常驻使用**：把 skill 目录放到你所用 agent 工具的 skills 发现目录（用户级或项目级），之后会按 `description` 的触发条件自动加载。

## 目录结构

```
my-skills/
└── my-writing-voice/
    ├── SKILL.md
    └── references/
        ├── voice-profile.md
        └── voice-samples.md
```
