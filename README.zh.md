# dsh-research-ops

成建制事实调研：拆 ≥2 路外派查事实前先查调研档案防重复，按剂量档位拆路、任务书四件套+输出契约，结论抽验落痕并归档。触发词：调研 / 拆两路 / 外派调研。

把 `research-ops` 技能打包成 DSH bundle：装一次，技能自动注册进你的 DSH 会话。

## 安装

```
dsh plugin install dsh-research-ops
```

## 包内有什么

- `skills/research-ops/SKILL.md` - 操作规程正文（中文，带触发词）
- `index.js` - 插件加载时经 `ctx.skills.register()` 注册技能
- MIT 许可。无遥测、无网络调用。

## 作者

ZZR-rui-997
