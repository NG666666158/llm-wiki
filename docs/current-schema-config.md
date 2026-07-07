---
version: 1
updated: 2026-07-06
auto_suggestion_count: 0
---

# Wiki Schema Configuration

This file governs how the LLM builds and maintains your Wiki. Edit it freely.

## Wiki Structure
- Entity pages: `entities/` (person, organization, project, product, event, place, other)
- Concept pages: `concepts/` (theory, method, field, phenomenon, standard, term, other)
- Source pages: `sources/`
- Index: `index.md`
- Log: `log.md`

## Entity Page Template
Pages in `entities/` MUST follow this structure:

**Frontmatter fields:**
- `type: entity` — page category (MUST be exactly "entity")
- `created:` — ISO date of first creation
- `sources:` — array of source file wiki-links
- `tags:` — entity subtype, MUST be one of: person, organization, project, product, event, place, other
- `aliases:` (optional) — alternative names (translations, abbreviations)
- `reviewed:` (optional) — if true, page is human-verified and protected

**Sections:**
1. **Basic Information**: Type, source file link
2. **Description**: 3-6 sentences with concrete facts, bidirectional links
3. **Related Entities**: Links to related entities using [[entities/...]]
4. **Related Concepts**: Links to related concepts using [[concepts/...]]
5. **Mentions in Source**: Verbatim quotes with source attribution — see [Mentions Format](#mentions-format) below

## Concept Page Template
Pages in `concepts/` MUST be learning-oriented knowledge nodes, not shallow index pages.
They MUST follow this structure:

**Frontmatter fields:**
- `type: concept` — page category (MUST be exactly "concept")
- `kg_status:` — draft | reviewed | needs_source
- `source:` — ai_assisted | human | mixed
- `confidence:` — high | medium | low | pending_review
- `created:` — ISO date of first creation
- `sources:` — array of source file wiki-links
- `tags:` — concept subtype, MUST be one of: theory, method, field, phenomenon, standard, term, other
- `aliases:` (optional) — alternative names (translations, abbreviations)
- `reviewed:` (optional) — if true, page is human-verified and protected

**Sections:**
1. **为什么需要这个节点**: 说明这个节点补齐了哪条理解链路，以及为什么值得单独学习。
2. **核心定义**: 用 2-4 句话说明这个概念是什么、解决什么问题、处在什么知识层级。
3. **关键特征**: 用项目符号列出定义性特征，尽量使用中文标签，避免未解释的英文术语。
4. **关键机制**: 解释机制、因果链、数学直觉或物理图像。本节必须提供可学习的知识内容，不能只列链接。
5. **关键公式或图像**: 有公式时写出公式并解释每个变量。使用 Obsidian/Markdown MathJax 语法：
   - Inline formula: `$a = f(x)$`
   - Block formula:
     `$$`
     `a = f\left(\sum_i w_i x_i + b\right)`
     `$$`
   不要用 `[ ... ]` 作为公式定界符，不要把公式放进 YAML 或代码块，并且要用中文解释每个符号。
6. **应用场景**: 说明真实用途、典型例子，或它在当前领域中出现的位置。
7. **常见误区**: 列出常见误解、适用边界，或这个概念容易被过度延伸的地方。
8. **与当前学习主题的关系**: 说明它如何帮助理解当前知识库中的相邻主题，例如波函数、概率密度、量子隧穿、能级、能带、声子、扰动、杂化轨道、神经网络、损失函数、注意力机制、Transformer、自旋读出或原子级器件。
9. **相关概念**: 使用 [[concepts/...]] 链接。
10. **与已有节点的关系**: 使用适合人阅读的 Markdown 表格，不要使用 YAML。关系标签只用中文。例如：
   | 关系 | 节点 | 说明 | 依据 |
   | --- | --- | --- | --- |
   | 属于 | [[concepts/example]] | 用中文说明这个节点为什么属于或指向该节点。 | "来源原文或线索" |
   | 依赖 | [[concepts/example]] | 用中文说明依赖关系。 | "来源原文或线索" |
   可用关系标签：属于、组成、依赖、解释、导致、约束、应用于、对比、举例、机制。
11. **相关实体**: 使用 [[entities/...]] 链接。
12. **来源证据**: 保留来源原文证据，并带来源链接；格式见下方 [Mentions Format](#mentions-format)。

Do NOT create concept pages that only contain "描述 / 相关概念 / 相关实体 / 来源提及".
Every concept page must be useful for learning even when read on its own.

**正文链接规则:**
- 在 `为什么需要这个节点`、`核心定义`、`关键特征`、`关键机制`、`关键公式或图像`、`应用场景`、`常见误区`、`与当前学习主题的关系` 中，第一次提到任何已经存在的 concept/entity 标题或别名时，必须使用 wiki-link。
- 不要只在 `相关概念` 或 `与已有节点的关系` 中放链接；正文解释段落里的关键概念也要能跳转。
- 同一段落中同一个节点只链接第一次，避免过度链接。
- 正文中可以使用 `[[concepts/人工神经网络|人工神经网络]]` 这类带显示名链接。
- Markdown 表格中的 `节点` 列优先使用不带显示名的链接，例如 `[[concepts/人工神经网络]]`，避免 `|` 破坏表格列。

## Naming Conventions
- Filenames: lowercase-with-hyphens (slugified)
- Entity/concept names: Preserve original language from source, NEVER translate
- Wiki-links: Use full paths [[entities/page-name|Display Name]] or [[concepts/page-name|Display Name]]

## Source Page Template
Pages in `sources/` MUST follow this structure:

**Frontmatter fields:**
- `type: source` — page category (MUST be exactly "source")
- `tags:` — INHERITED from the source note's frontmatter (do NOT use LLM-derived concept names). The system programmatically populates this from the source file; the LLM must not overwrite it with extracted concept names. This preserves the user's existing tag vocabulary and prevents pollution from LLM hallucinations.
- `sources:` — array of related wiki page links created from this source
- `created:` / `updated:` — set by the system, see Date Fields below

**Sections:**
1. **Summary**: Brief description of the source content (2-4 sentences)
2. **Key Points**: Bullet list of main insights
3. **Mentioned Pages**: List of [[entities/...]] and [[concepts/...]] pages created from this source

## Date Fields
- `created:` and `updated:` are filled by the system programmatically — NEVER LLM-generated
- The LLM may produce wrong dates during extraction; the system overrides them post-write to ensure correctness
- `created:` is preserved on merge (older value kept); `updated:` is always set to the current date
- `source_note:` (optional) — wiki-link to the original source file

## Mentions Format
"Mentions in Source" entries use academic-footnote style with source attribution. The format is:
- "Verbatim quote in original language (optional translation)" — [[source-name|display-name]]

Rules:
- Quotes must be VERBATIM — never paraphrase, summarize, or translate away the original
- The source wiki-link is required so future page merges can trace each quote to its origin
- Multiple quotes from the same source go in the same block, separated by newlines

## Content Rules
- mentions_in_source MUST be VERBATIM quotes — never paraphrase or translate
- Summaries/descriptions should use the wiki output language
- Entity/concept names must match the source file's original language exactly
- All pages must include bidirectional links where relevant

## Classification Rules
- **type field:** entity | concept | source — the page category
- **tags field:** stores the subtype (entity_type or concept_type)
- Entity subtypes (valid tags for type=entity): person, organization, project, product, event, place, other
- Concept subtypes (valid tags for type=concept): theory, method, field, phenomenon, standard, term, other
- Source types: document, conversation, note
- **Rule:** tags MUST only contain values from the corresponding subtype list above. A tag not in the valid list will be removed by the system.

## Multi-Source Merge Rules
- Sources array: Append new sources, never overwrite
- Aliases: Append alternative names (translations, abbreviations) without overwriting existing ones
- reviewed flag: If true, preserve all existing content, only append genuinely new info
- Contradictions: Preserve both sides with attribution, add to ## Contradictions section
- NO_NEW_CONTENT: Return this signal if source adds nothing new

## Maintenance Policies
- Stale threshold: 90 days without updates
- Contradiction severity: warning, conflict, error
- Orphan page: no inbound links from other wiki pages
- Missing page: referenced by [[link]] but does not exist
