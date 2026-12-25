# 《塑料科技》论文格式 Skill

一个只针对论文格式的 Agent Skill。格式数值来自对一篇《塑料科技》网络首发录用定稿的版式实测，只记录页面、字体、段落、题录排布、标题编号、图表题注、符号单位写法、引用标注与参考文献著录等形式规范。

本 skill 不处理研究内容、论证结构或文字表述，不包含任何样本论文的具体信息。

## 能做什么

- 按格式规范调整投稿稿的页面、版心、字体字号层级与段落形式
- 规范题名、作者、单位、摘要、关键词的中英文对照排布形式
- 规范标题编号、图表编号与中英文题注、表格线型
- 规范符号、单位、数值范围与小数位等写法形式
- 规范顺序编码引用标注与参考文献著录形式
- 按纯格式清单自检，区分期刊排版元素与作者稿件责任

## 重要说明

- 样本是录用定稿网络首发稿，A4 单栏、无刊头页码，不是整期汇编定稿的期刊排版。格式数值是实测约值，不是期刊官方投稿规范。
- 投稿前务必核对《塑料科技》当期投稿须知与官方模板，冲突时以官方要求为准。
- 样本个别形式不一致之处已在规范中标注为不要照抄。

## 仓库结构

```text
.
├── SKILL.md                        # Skill 主文件，仅格式指令
├── skill.yaml                      # Skill 元数据
├── references/
│   ├── format-spec.md              # 详细格式规范，含实测值与不确定标注
│   └── checklist.md                # 纯格式自检清单
└── templates/
    └── format-skeleton.md          # 纯格式骨架，只有占位符与格式标注
```

## 安装

### Muse

把本仓库内容复制到自定义 skills 目录，文件夹名与 skill.yaml 中的 name 一致：

```bash
mkdir -p ~/workspace/custom-skills/plastics_science_technology_paper
cp -r SKILL.md skill.yaml references templates \
  ~/workspace/custom-skills/plastics_science_technology_paper/
```

### 其他 Agent

SKILL.md 为自包含的 Markdown 指令文件，可直接放入支持 Agent Skills 约定的工具的 skills 目录，或把 SKILL.md 与 references 一并提供给模型作为上下文。

## 使用示例

```text
用 plastics_science_technology_paper skill，只检查我这篇稿件的格式：
题录排布、标题编号、图表题注、引用标注和参考文献著录，不要改内容。
```

```text
按这个 skill 的 format-skeleton 套一下版式，占位符换成我稿件原有文字，
只调整排布形式。
```

## 注意事项

- 不要编造基金号、DOI、中图分类号、收稿日期等未核实信息。
- 格式约值只作量级参考，投稿以期刊官方模板为准。

## 许可证

本仓库尚未选定许可证。请自行选择，例如 MIT、Apache-2.0 或 CC BY 4.0，并添加 LICENSE 文件。未添加许可证时，默认保留全部权利。
