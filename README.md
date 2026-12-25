# 《塑料科技》风格材料实验论文 Skill

一个 Agent Skill，把一篇《塑料科技》网络首发论文的格式与结构分析，沉淀成可复用的写作、排版与自检规范，适用于材料与沥青改性类实验论文按该刊风格成稿。

样本论文：《聚丙烯酸酯/改性氧化石墨烯对 SIS 改性沥青性能的增强效应》（曾文博、胡锦轩、崔培强，《塑料科技》网络首发）。本仓库只总结其格式与结构规律，不收录论文原文与实验数据结论。文中出现的数值均为样本的版式实测值或结构示例。

## 这个 Skill 能做什么

- 按样本结构搭论文骨架：引言六步、试验四节、结果按性能维度逐节、结论条目化
- 写数据密度高的中英文摘要与关键词，并逐项对照
- 规范章节编号、图表编号与中英文题注、单位符号、顺序编码引用与参考文献著录
- 投稿前按清单自检题录、摘要、图表、引用、单位符号与数据一致性
- 区分期刊排版元素与作者稿件责任，避免在投稿稿里伪造刊头、卷期页码或 DOI

## 重要说明

- 样本是录用定稿网络首发稿，A4 单栏、无刊头页码，不是整期汇编定稿的期刊排版。格式数值是实测约值，不是期刊官方投稿规范。
- 投稿前务必核对《塑料科技》当期投稿须知与官方模板，冲突时以官方要求为准。
- 样本个别不一致之处（如个别参考文献缺 [J]、图内字号偏小、未报告平行样与误差）已在规范中标注为不要照抄。

## 仓库结构

```text
.
├── SKILL.md                        # Skill 主文件，方法与祈使指令
├── skill.yaml                      # Skill 元数据（name、title、description、category）
├── references/
│   ├── format-spec.md              # 详细格式规范，含实测值与不确定标注
│   ├── structure-outline.md        # 结构大纲与各节写作要点
│   └── checklist.md                # 投稿前自检清单
└── templates/
    └── paper-outline.md            # 可直接填空的大纲模板
```

## 安装

### Muse

把本仓库内容复制到自定义 skills 目录，文件夹名与 skill.yaml 中的 name 一致：

```bash
mkdir -p ~/workspace/custom-skills/plastics_science_technology_paper
cp -r SKILL.md skill.yaml references templates \
  ~/workspace/custom-skills/plastics_science_technology_paper/
```

之后在对话中提及按《塑料科技》风格写论文，或用 skill 搜索找到它。

### 其他 Agent

SKILL.md 为自包含的 Markdown 指令文件，可直接放入支持 Agent Skills 约定的工具的 skills 目录，或把 SKILL.md 与 references 一并提供给模型作为上下文。skill.yaml 提供名称、标题、描述与分类元数据，可按目标工具的格式转换。

## 使用示例

```text
用 plastics_science_technology_paper skill，帮我把这组试验数据
按《塑料科技》风格整理成论文大纲，摘要要报最优掺量和各维度增幅。
```

```text
按这个 skill 的 checklist 检查我的稿件，重点看中英文摘要数字是否一致、
参考文献著录是否统一、图表题注是否中英文对照。
```

```text
我有一篇改性沥青论文初稿，按这个 skill 的结构重排引言和结果与讨论，
每节补齐趋势、关键数值、机理和过量边界四步。
```

## 注意事项

- 不要把样本论文的实验数据当作通用结论写入自己的稿件，数据必须来自自己的试验。
- 不要编造基金号、DOI、中图分类号、收稿日期等未核实信息。
- 引用文献必须真实可查，著录前与原文核对年卷期页。

## 许可证

本仓库尚未选定许可证。放入 GitHub 前请自行选择，例如 MIT、Apache-2.0 或 CC BY 4.0，并添加 LICENSE 文件。未添加许可证时，默认保留全部权利，他人无权复制与分发。
