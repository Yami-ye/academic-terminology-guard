---
name: academic-terminology-guard
description: Audit and rewrite Chinese or English academic papers, thesis chapters, LaTeX drafts, and defense PPT slides to eliminate LLM-coined jargon ("大模型感" / "去AI味"), data-engineering slang, non-literature terminology, and hallucinated/misattributed references or citations. Use whenever writing, polishing, or reviewing academic papers, proposals, abstracts, empirical sections, bibliographies, or academic presentations (including right after academic-ppt-master), or when the user asks to verify whether terms or citations are real.
allowed-tools: client google
---

# academic-terminology-guard

Guard academic papers, thesis drafts, and defense PPTs (including speaker notes and bibliographies) against AI-fabricated nouns, data-engineering slang, non-academic rhetoric, and hallucinated or misattributed citations by grounding every term and reference in verified local PDFs, `.tex`/`.bib` sources, and top-tier economics/management journals.

## When to Use

- Before submitting or presenting any thesis chapter, proposal, journal manuscript, or defense PPT (`.pptx` slides and speaker notes, `.tex`, `.md`, `.docx`, or pasted text).
- Immediately after generating or editing slides with `academic-ppt-master` as a mandatory terminology and citation quality gate.
- Whenever the user asks to remove "大模型感" or "AI味", verify whether a term exists in real literature, check bibliography authenticity, or align wording with their advisor and Chinese CSSCI top journals (管理世界, 经济研究, 中国工业经济, 世界经济, 数量经济技术经济研究, 科学学研究, 国际贸易问题, 世界经济研究, 世界经济与政治).

## Core Principles

- **Layered Priority**: Fix hallucinated/misattributed citations and fabricated terms first (Tier 1), then data-engineering slang and consulting/blog metaphors (Tier 2), and finally news/colloquial verbs and formulaic AI rhythm (Tier 3).
- **Advisor and Top-Journal Anchor**: Prefer wording verified in the advisor's papers and Chinese CSSCI top journals over literal English translations or AI-coined four-character compounds.
- **Anti-Self-Coinage and Reverse-Verification Rule**: When replacing an AI-coined term, NEVER invent another stacked or slick substitute label (such as "政策前存续子样本" or "高维三维交互固定效应"). Every newly introduced Chinese academic term in a rewrite MUST itself be verified against the whitelist or Chinese CSSCI top journals before finalizing.
- **Empirical-Source Grounding Gate**: Before rewriting any term describing sample screening criteria, excluded countries/industries, variable definitions, or robustness subsamples (such as "边缘立法国"), inspect the user's local thesis draft or empirical code first so the rewrite matches the actual regression specification instead of guessing.
- **Zero-Hallucination Citation Gate**: NEVER trust AI-generated bibliography entries or in-text citations (especially papers attributed to the user's own advisor). Verify every bibliography entry and in-text citation against local PDFs, local `.tex`/`.bib` files, and web/journal search; flag zero-hit papers immediately as suspected fabricated references.
- **Zero-Fabrication Fidelity Gate**: When rewriting, NEVER alter empirical numbers, sample sizes, coefficients, standard errors, p-values, significance stars, variable formulas, or verified citation years.

## Steps

### 1. Select Audit Mode

Default to **Diagnostic Audit + Replacement Table** unless the user asks for direct in-place rewriting:

- **Mode A (Audit Only)**: Output a structured issue table with slide/line location, risk category, reason/literature basis, and suggested academic replacement.
- **Mode B (Audit + Safe Rewrite)**: Apply approved academic replacements directly to slide body text, speaker notes (`notesSlide*.xml`), and bibliography while verifying all empirical figures remain untouched.

### 2. Scan Against the High-Risk AI-Jargon Blacklist

Inspect every slide, speaker note, heading, table label, and paragraph for four high-risk categories:

#### A. Data-Engineering and Code Slang (Highest Advisor Irritation)

- `活跃主样本` / `活跃并购主样本` -> `基准回归样本` / `存在跨境并购记录的企业样本`
- `活跃出海企业` -> `开展海外并购的中国企业` / `具有跨境并购经历的上市公司`
- `冻结东道国` / `政策前冻结子样本` / `政策前存续子样本` -> `政策前样本东道国` / `固定东道国集合` / `政策前已有并购子样本` (or `政策前并购子样本`)
- `筛选漏斗` / `三层嵌套样本` -> `样本筛选过程` / `全样本、基准样本与稳健性子样本`
- `饱和三重 FE` / `高维三维交互固定效应` / `事前饱和联合检验` -> `高维固定效应` (or `多维固定效应`) / `事前联合显著性检验`
- `交错政策时钟` -> `基于交错政策冲击构建准自然实验` / `多期外资审查收紧时点`
- `扩展审计` / `稳健性矩阵` -> `补充稳健性检验` / `多维度稳健性检验`
- `四维堆叠` -> `堆叠回归样本` / `堆叠双重差分 (stacked DID)`
- `负向跳变` -> `显著负向下降` (avoid signal-processing slang)
- `截断至 2015-2019` (when shortening sample years) -> `缩短样本期至 2015-2019 年` (reserve "截断" strictly for statistical truncation)

#### B. Conceptual Overreach and AI-Coined Academic Compounds

- `反事实对照` (when referring to alternative firm-level variables) -> `企业层面整体网络指标对照` / `替代性测度对照`
- `技术生态邻近性` -> `技术邻近性` (technological proximity; do not insert "生态")
- `单一国家技术池` -> `单一东道国技术体系` / `知识基础` (reserve "专利池" for patent pools)
- `咽喉要道成本` -> `过度嵌入与路径锁定成本` (or `咽喉效应` only when citing Farrell & Newman, 2019)
- `基线审慎度` -> `原有审慎水平` / `既有风险偏好`
- `制度逆转期` / `制度常态阶段` -> `外资审查收紧后` / `外资审查收紧前`
- `……范式` (when describing policy regimes) -> `……导向` (e.g., `市场效率导向`, `国家安全导向`)
- `产权弹性` / `作用边界` / `调节边界` -> `企业产权性质的异质性影响` / `调节效应` / `调节因素`
- `存量撤资` -> `对已有海外资产的撤资行为` / `海外撤资`
- `双边定向嵌入` / `定向暴露` / `双边技术暴露` -> `对特定东道国的双边网络嵌入` / `双边专利引证依赖` / `对特定东道国的技术依赖风险`
- `泛化企业级整体网络广度` -> `企业层面整体创新网络广度`
- `广度缓冲` -> `整体网络广度的风险分散作用`
- `审查靶向` -> `针对性审查` / `选择性审查`
- `边缘立法国` -> check thesis/code first (e.g., `非综合立法国` or `立法界定存在争议的东道国`)
- `爆发烈度` -> `负向影响幅度` / `冲击强度`
- `边际承压主体` -> `承受更为显著并购收缩的企业群体`

#### C. Blog, Consulting, and Media Rhetoric

- `脆弱性放大器` / `脆弱性诱因` -> `加剧跨境并购收缩` / `放大企业海外利益脆弱性`
- `双刃剑反转` -> `双刃剑效应` / `积极效应向风险暴露转化`
- `护城河` -> `缓冲机制` / `风险抵御能力`
- `核心悬念` -> `核心研究问题` / `待检验问题`
- `断崖分化` / `断崖收缩` / `骤降` -> `显著分化` / `大幅下降` / `显著收缩`
- `飙升` -> `显著上升` / `大幅增加`
- `反噬自身` -> `转化为风险渠道` / `产生负向冲击`
- `深耕` / `承压最重` -> `深度嵌入` / `受冲击最为显著`
- `难觅替代标的` -> `转换成本高、替代标的有限`
- `精准锁死` / `精准靶向` / `精准护航` -> `高度集中于` / `重点针对` / `重点支持`
- `研发去单点化` -> `研发网络多元化布局` / `分散单一东道国依赖`
- `合规前置` / `前置排查` -> `提前开展合规评估` / `尽调初期开展审查风险评估`
- `赋能` / `抓手` / `痛点` / `闭环` / `破局` -> `促进或提升` / `政策工具或着力点` / `现实困境或制约因素` / `完善机制` / `应对策略`
- `直觉①` / `直觉②` -> `机制解释①` / `机制解释②`

#### D. Formulaic AI Rhythm

- **Slogan contrast ("害企业收缩的不是A而是B")**: Rewrite into objective academic prose.
- **Defensive filler openers ("值得注意的是", "不可否认的是", "从本质上看")**: Delete and state the finding directly.
- **Colloquial chart captions ("不管换用哪种...都贴在零线上")**: Rewrite into formal empirical prose ("在不同指标下...系数接近于零且不显著").

### 3. Anchor Terms in the Verified Literature Whitelist

Prefer verified terms from the user's local references and Chinese CSSCI top journals:

#### Tier 0: Advisor Papers and Local 18 Chinese Core References (Verified High-Frequency)

- **Innovation Networks**: `全球创新网络`, `网络嵌入`, `全球创新网络嵌入`, `融入全球创新网络`, `网络位置`, `中心度`, `网络中心度`, `中心性`, `结构洞`, `创新网络结构`, `结构嵌入`, `关系嵌入`, `合作网络`, `研发网络`, `跨国合作`, `研发国际化`, `海外研发机构`, `脱嵌`, `低端锁定`, `路径依赖`.
- **Knowledge Spillover and Patents**: `技术创新`, `知识溢出`, `技术溢出`, `逆向技术溢出`, `知识流动`, `知识转移`, `吸收能力`, `关键核心技术`, `后发企业`, `技术追赶`, `前沿技术赶超`, `技术差距`, `技术距离`, `技术邻近性`, `资源整合`, `发明专利`, `专利引证`, `后向引证`, `专利质量`.
- **Cross-Border M&A and Institutions**: `对外直接投资`, `跨国并购`, `海外并购`, `技术获取型海外并购`, `绿地投资`, `海外撤资`, `制度环境`, `制度距离`, `制度质量`, `双边政治关系`, `经济政策不确定性`, `地缘政治风险`, `逆全球化`, `脱钩`, `外来者劣势`, `跳板`, `脆弱性`, `结构性风险`.
- **Empirical Methodology**: `基准回归`, `实证分析`, `实证检验`, `理论分析`, `研究假说`, `研究假设`, `描述性统计`, `被解释变量`, `核心解释变量`, `控制变量`, `调节变量`, `中介变量`, `交互项`, `固定效应`, `年份固定效应`, `企业固定效应`, `行业固定效应`, `双向固定效应`, `交互固定效应`, `双重差分`, `平行趋势检验`, `事件研究`, `稳健性检验`, `内生性问题`, `工具变量`, `倾向得分匹配`, `安慰剂检验`, `作用机制`, `传导机制`, `机制检验`, `中介效应`, `调节效应`, `异质性分析`, `异质性检验`, `研究样本`, `全样本`, `子样本`, `样本筛选`, `产权性质`, `国有企业`, `非国有企业`, `民营企业`, `高技术行业`, `高新技术企业`, `稳健标准误`, `显著性水平`.

#### Tier 1: Supplementary Chinese Top-Journal Standard Terms

- **Foreign Investment Screening and Geopolitics**: `外资安全审查`, `外商投资安全审查`, `国家安全审查`, `差别化审查`, `投资保护主义`, `挤出效应`, `区位调整`, `合规成本`, `尽职调查`, `寒蝉效应`, `相互依赖的武器化` / `武器化相互依赖`, `网络枢纽节点`, `全景敞视效应`, `咽喉效应`, `技术民族主义`, `脱钩断链`, `来源国劣势`, `合法性劣势`, `海外利益保护`.
- **Staggered DID and High-Dimensional FE**: `多期双重差分` / `交叠双重差分` / `交错双重差分`, `交错政策冲击`, `异质性处理效应`, `异质性处理效应偏误`, `双向固定效应估计偏误`, `负权重问题`, `禁止性比较组`, `交互加权估计量 (IW 估计量)`, `组别-时期平均处理效应`, `堆叠双重差分`, `堆叠回归`, `高维固定效应` / `多维固定效应`, `三向固定效应`, `双向聚类标准误`, `野靴法 (Wild cluster bootstrap)`, `广延边际`, `集约边际`, `反双曲正弦变换`, `缩尾处理`.

#### Tier 2: English Top-Journal Standard Translations

- `global innovation network` -> `全球创新网络`
- `foreign investment screening` -> `外资安全审查`
- `backward patent citations` -> `后向专利引证`
- `technological proximity` -> `技术邻近性`
- `weaponized interdependence` -> `武器化相互依赖` / `相互依赖的武器化`
- `liability of foreignness` -> `外来者劣势`
- `springboard perspective` -> `跳板理论` / `跳板效应`
- `chilling effect` -> `寒蝉效应` / `威慑效应`
- `overembeddedness` -> `过度嵌入`
- `staggered DID` -> `多期双重差分` / `交叠双重差分`
- `heterogeneous treatment effects` -> `异质性处理效应`
- `interaction-weighted estimator` -> `交互加权估计量`
- `high-dimensional fixed effects` -> `高维固定效应`

### 4. Verify Both Terms and Citations/References

1. **Term Reverse-Verification**: Check unfamiliar 4-to-8-character compound nouns against local PDFs or Chinese CSSCI top journals. Apply the **exact same verification** to any new academic term you propose as a replacement.
2. **Reference Authenticity Audit**: For every entry in the bibliography or reference slide, verify author list, exact title, journal, year, volume/issue/pages/article number against local PDFs, local `.tex`/`.bib` files, and web search. Pay extra attention to papers attributed to the user's advisor (LLMs frequently fabricate advisor papers or mistranslate English papers into fake Chinese papers).
3. **In-Text Citation Content Audit**: For every in-text citation, verify (a) the cited paper actually exists, (b) co-authors and year are accurate, and (c) the claim or mechanism attributed to that paper genuinely matches its real topic and findings (no misattribution such as citing Uzzi 1997 for "咽喉效应" or citing a digital-MNE paper for "武器化相互依赖").

### 5. Post-Rewrite Sanity Checks (Mandatory Before Delivering Mode B)

Run four final checks before saving or returning rewritten text:

1. **Whole-Sentence Collocation Check**: Re-read every modified sentence in full to verify verb-object collocations and missing head nouns (never leave mismatches like "构建...政策冲击" or dangling shorthand like "整体缓冲").
2. **Acronym and Qualifier Fidelity**: When aligning an acronym's Chinese full name (such as `TWFE` -> `双向固定效应`), preserve all original contextual qualifiers (such as `多期`, `高维`, `双边`) so the sentence's econometric meaning stays intact.
3. **Numerical and Notes Verification**: Verify that every number, coefficient, p-value, significance star, and verified citation matches the original verbatim across both slide body text and speaker notes.
4. **Zero-Hallucination Reference Sign-Off**: Confirm zero unverified or fabricated references remain in the bibliography or in-text citations.

### 6. Deliver Output

Present a concise 4-column table: **位置**, **原表述与风险类别**, **问题与文献依据**, **建议规范替代**.

## Gotchas

- **Do not replace one AI coinage with another**: Never invent a stacked or clever new label (like "政策前存续子样本" or "高维三维交互固定效应") to replace an old one. Plainly state the screening criterion or use a verified journal term.
- **Check empirical source before renaming subsamples**: Never guess what a robustness subsample drops; verify against the local `.tex`/code first.
- **Never trust AI-generated advisor citations**: Always verify advisor papers against local PDFs, `.tex`/`.bib`, and official university/journal pages.
- **Always check PPTX speaker notes**: Defense PPTs often hide outdated AI jargon inside `ppt/notesSlides/notesSlide*.xml` even after slide body text is cleaned.
- **Do not over-flag legitimate policy names**: Proper legislation or national strategy names (FIRRMA, NSI Act, 2026 "十五五"规划纲要) are valid even if absent from older reference PDFs.
- **Keep PPT slides concise**: Replace AI buzzwords with short standard academic phrases instead of expanding bullets into long prose.
- **Preserve formal symbols**: Never rename formal variable symbols (`BwdShare`, `Screening`, `HighTech`, `SOE`) when replacing their Chinese labels.
