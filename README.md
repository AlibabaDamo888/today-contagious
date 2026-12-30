# today-contagious

```yaml
skill: contagious
repo: https://github.com/AlibabaDamo888/today-contagious
for: Today (todayai.cn) local skill
category: work
what: "疯传染（Contagious）：一步步过「STEPPS」六原则——社交货币、诱因、情绪、公开可见、实用价值、故事，诊断为什么没人转，怎么改。"
use_when:
  - "「为什么没人转发」「怎么设计邀请/分享机制」"
  - "做活动传播方案"
not_for:
  - "刷量、买转发"
  - "纯标题党（有风险）"
triggers:
  - "为什么没人转发"
  - "怎么让内容被传开"
  - "分享机制怎么设计"
  - "这条能不能火"
skill_path: ~/.today/skills/user/contagious/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-contagious.git ~/.today/skills/user/contagious
commands:
  - "读 references/upstream-skill.md 的完整流程（wondelai/skills）"
input: "要传播的内容/活动/产品"
output: "STEPPS 打分 + 改法"
runtime: "纯提示词"
upstream: https://github.com/wondelai/skills
upstream_stars: "4,373"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wondelai/skills](https://github.com/wondelai/skills)（2026-12-28：4,373 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-contagious.git ~/.today/skills/user/contagious
```

说「帮我诊断一下我这篇为什么没人转」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/case-studies.md
references/emotion.md
references/practical-value.md
references/public-visibility.md
references/social-currency.md
references/stories-trojan-horse.md
references/triggers.md
references/upstream-skill.md
references/viral-content-patterns.md
references/word-of-mouth.md
```

## 致谢

- 上游：[wondelai/skills](https://github.com/wondelai/skills)

## 许可证

MIT，见 `LICENSE`。
