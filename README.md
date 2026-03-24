# introduction_writing

用于技术论文/项目报告引言写作的通用 SKILL。核心目标是把引言组织成一条清晰的读者认知推进链：

1. 让读者认可问题重要  
2. 说明现有方法为什么不够  
3. 定位关键瓶颈与矛盾  
4. 给出本文研究主线与贡献映射  
5. 解释优势来源并建立可信度

## 使用方式（Claude Code）

可选择**全局安装**或**项目级安装**两种方式。

### 1) 全局安装

```bash
mkdir -p "$HOME/.claude/skills"
cp -R introduction_writing "$HOME/.claude/skills/"
```

### 2) 项目级安装

```bash
mkdir -p .claude/skills
cp -R introduction_writing .claude/skills/
```

### 3) 在提示词中显式调用

```text
Please use the introduction_writing skill
```

如果你希望用中文调用，也可以写：

```text
请使用 introduction_writing 这个 skill
```

## 适用场景

- 引言构建
- 期刊/会议论文 introduction 重写与结构优化
- 项目报告中的背景与方法现状章节
- 多篇工作整合成统一研究主线

## SKILL 输出特点

- 按“范式地图”组织 related work，而不是逐篇罗列
- 按“现象-根因-后果”组织现有问题，而不是空泛批评
- 按“问题-贡献-验证”组织本文工作，而不是零散堆点
- 显式控制 AI 写作痕迹（避免模板化、绝对化和翻译腔）

## 建议输入

在调用该 SKILL 时，建议至少提供以下信息：

- 任务/领域关键词（中英文）
- 研究时间范围（如 2010-2026）
- 偏好文献来源（WoS/IEEE/ACM/arXiv 等）
- 是否允许引用预印本
- 希望的引言篇幅与结构粒度（短引言/长引言/博士论文章节）
- 现有草稿（可选，便于重构）

## 工作流概览

本 SKILL 默认按以下逻辑推进：

1. **任务重要性与应用压力**：明确为何值得研究  
2. **方法谱系与范式地图**：概括主流路线及演化动力  
3. **优缺点与关键瓶颈**：提炼本质矛盾  
4. **本文做了什么**：映射章节贡献与研究问题（RQ）  
5. **优势与机制解释**：把实验结论连接到方法设计  
6. **补充模块**：研究范围、贡献列表、章节组织  
7. **降 AI 痕迹**：针对表达模式进行人工化修订

## 目录说明

- `skill.md`：主技能文档，包含完整引言写作框架
- `references/Task_importance_writing.md`：任务重要性写作参考
- `references/Existing_research_methods_writing.md`：方法现状/范式地图写作参考
- `references/Pros_and_cons_writing.md`：优缺点与瓶颈归纳参考
- `references/avoid.md`：应避免的高 AI 痕迹表达
- `references/Lower_AIGC.md`：降低 AI 痕迹的修改策略

## 使用建议

- 先用 `skill.md` 搭骨架，再按 `references` 精修段落
- 每段首句写“主题结论”，避免段落内才给核心观点
- 每条贡献都要能回指一个具体瓶颈与验证结果
- 若需要真实文献引用，必须先完成可验证检索

## 引用与真实性约束

涉及文献条目时，建议遵循以下规则：

- 仅引用可检索、可核实来源
- 每条引用包含作者、年份、标题、venue、DOI 或 arXiv 链接
- 未检索到可靠来源时，明确标注“待确认”，不要编造
- 若当前环境无法联网，先请求用户提供候选文献/BibTeX

## 版本与维护

- 当前版本：`v1`
- 维护建议：当写作策略调整时，优先更新 `skill.md`，再同步修订对应 `references` 文档以保持一致性。

