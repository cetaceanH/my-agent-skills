# My Agent Skills

个人维护的 Agent Skill 集合。一个技能一个目录，可直接复制到本地技能目录使用。

## 技能列表

| 技能 | 一句话说明 | 适用场景 |
| --- | --- | --- |
| [business-design-interview](skills/business-design-interview/) | 按目标公司的业务特性推导 RAG / 数据库 / 数据平台的设计决策，并给出带参数的技术方案 | 技术面试开放式设计题（"让你设计一个知识库你怎么做"） |

## 目录结构

```
skills/
└── <skill-name>/
    ├── SKILL.md        # 技能主文件，含 frontmatter（name / description）
    ├── README.md       # 面向人的说明
    └── references/     # 参考资料，SKILL.md 内用相对路径引用
```

## 使用方法

1. 下载或 clone 本仓库
2. 把 `skills/<skill-name>/` 整个目录复制到本地技能目录
3. 目录名需与 SKILL.md 中 `name` 字段一致，重启会话后生效

## 新增技能的约定

- 一个技能一个目录，目录名 = frontmatter 里的 `name`
- `SKILL.md` 必须位于技能目录根，不能嵌更深
- 引用文件统一放 `references/`，SKILL.md 内写相对路径