# Changelog

All notable changes to P-CSO Writing Skills will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-03

### Changed - Rule 7 擴及冒號、分號與同位語；Rule 9 收窄為非限定關係子句

#### Changed
- `pinker-syntax` Rule 7 由「不用 em-dash 連接子句」擴為「不用標點符號連接子句，少用同位語」：
  冒號、分號、em-dash 都不用來連接兩個子句；"X, a Y, does Z"、"namely …"、冒號後接說明性名詞片語
  改成獨立句。保留情況：引出短名詞列舉的冒號、研究問題前的 "asks:"、圖說面板標籤、表格儲存格
- `pinker-syntax` Rule 9 由「不用關係子句」收窄為「不用非限定關係子句」：補充性的
  which/who/when/where 子句改成獨立句並補錨定語；界定指涉的限定子句可保留，但須緊鄰先行詞、
  不中心內嵌、保留關係代名詞。依據是逐例比較 Strunk 與 Pinker 書中範例的拆句與保留結果
- `pinker-syntax` 負面約束、Self-Review Checklist、速查表與範例同步更新；Pinker 平行結構範例加註
  依 Rule 7 的再改寫
- `pinker-coherence` 新增負面約束 4b（標點不算連接詞）；Elaboration 連接詞移除 *namely*、*that is*
- `p-cso-workflow` Stage 2 說明同步，並提醒 Stage 3 不可用冒號或同位語改回去

## [2.0.0] - 2026-10-22

### Changed - 規則衝突整併；`manuscript-writing-review` 縮為三道稽核

#### Breaking
- `manuscript-writing-review` 刪除原 Pass 1–3（冗詞、被動語態、句構）。這三道與
  `pinker-syntax`、`english-editing` 重疊，且原本建議用 dash 合併句子，與 Rule 7 衝突。
  原 Pass 4–6 改編號為 Pass 1–3（術語、數值與引註、主張紀律）。依舊編號呼叫
  「Pass 4–6」的用法需改為「Pass 1–3」

#### Fixed
- `pinker-syntax` Rule 10 與 Rule 11 互相矛盾：Rule 11 原本建議以 although／because
  取代 and，那正是 Rule 10 要拆掉的從屬子句。現在 Rule 11 改用句內 but／yet／so，
  或拆句後用句首 however／therefore；Rule 10 規定拆句時要用句首連接副詞保留關係
- `english-editing` 抵消 Rules 9–10：刪除以 with／where／as 合併句子的建議，
  改為明訂不合併句子、不新增子句
- `pinker-coherence` 連接詞清單移除 because、although、even though、despite
- `pinker-coherence` 原則數由 7 更正為 8；addition 與 elaboration 的連接詞分開
- `english-editing` 移除指向已退役 `/notes-to-manuscript`、`/pinker-quick` 的引用
- `manuscript-writing-review`、`english-editing`、`p-cso-workflow` 的 description
  加引號，修正嚴格 YAML 解析失敗

#### Changed
- `pinker-syntax` references 補上 Rule 11（負面約束、自我檢查、速查表）；
  Rule 11 併入「Rules 7–11」一節；兩個 ✅ 範例改為不含關係子句
- `p-cso-workflow` Stage 4 改為執行 `manuscript-writing-review` 全部三道稽核
- README 版本與引用資訊更新

## [1.0.0] - 2026-08-28

### Changed - Thin Orchestrator Architecture

技能改為「薄協調器 + 規則歸屬子技能」的架構。每條規則只住在一個地方，
直接呼叫子技能時同樣生效，不必每次都跑完整管線。

#### Added
- `manuscript-writing-review` skill：六道稽核（冗詞、被動語態、句構、術語、
  數值與引註、主張紀律），加入 marketplace 清單
- `pinker-syntax` Rules 7-11：四條子句規範加連接詞負荷檢查
- `pinker-coherence` Principle 8（主語施事）與 Principle 7D（學術語域）：
  偵測預告句、以交叉引用開頭的段落、作者姿態、報告立場而非提出主張、
  短平觀察堆疊
- `pinker-coherence` Principle 3C/3D：跨段抽象回指、代名詞收尾、
  讀者尚未取得概念前不使用該術語
- `manuscript-writing-review` Pass 4 領域用詞檢查與 Pass 6 主張紀律
- `p-cso-workflow` 改寫協定：改寫檔獨立、逐段新舊對照、
  HTML 註解回饋迴圈、整合後掃描過期數字
- `p-cso-workflow` 溝通語言規則：大幅改寫用中文討論、逐行編輯用英文、
  稿件文字恆為英文

#### Changed
- `p-cso-workflow` 由三階段擴為四階段，並移除自帶規則，全部委派子技能
- `pinker-syntax` 與 `pinker-coherence` 拆為 SKILL.md + references/，
  細則與校準範例移入 references/

#### Removed
- `pinker-quick`：規則子集停在舊版（6 條規則／7 條原則），與新架構矛盾，退役
- `notes-to-manuscript`：功能已由 `p-cso-workflow` Stage 1 涵蓋，退役

#### Notes
- 本版例句一律使用公開文獻題材，不含未發表稿件內容
- 本 repo 僅同步公開版；作者本機保留含未發表稿件逐字例句的版本

## [0.9.0] - 2025-11-07

### Changed - Marketplace Format Migration

**🚀 Major Update: Claude Code Marketplace Format**

This release represents a complete restructuring to support Claude Code marketplace distribution.

#### Added
- `.claude-plugin/marketplace.json` - Marketplace configuration file
- YAML frontmatter to all SKILL.md files with `name` and `description` fields
- Comprehensive README.md in Traditional Chinese with:
  - Installation instructions for marketplace
  - Complete workflow examples (A/B/C/D)
  - Quick reference tables
  - Best practices guide
  - P-CSO principles overview
- LICENSE file (MIT License)
- CHANGELOG.md (this file)
- Enhanced .gitignore

#### Changed
- Renamed all `skill.md` → `SKILL.md` (uppercase, marketplace requirement)
- Restructured repository for marketplace compatibility:
  - Root-level `.claude-plugin/` directory
  - Simplified directory structure
  - Skills-only distribution (agents removed)
- Updated README.md from English to Traditional Chinese
- Consolidated documentation from separate `docs/` folder into README

#### Removed
- `agents/writing-manager/` - Moved to separate development repository
- `docs/` directory - Content integrated into README.md
- Legacy file naming conventions
- English-only documentation

### Technical Details

**Skills Included (6 total):**
1. `p-cso-workflow` - Complete notes-to-manuscript pipeline
2. `pinker-syntax` - Sentence-level syntax optimization (Chapter 4)
3. `pinker-coherence` - Discourse-level coherence optimization (Chapter 5)
4. `pinker-quick` - Rapid cognitive cleanup for active drafting
5. `notes-to-manuscript` - Ethical AI-assisted scaffolding
6. `english-editing` - Academic English copyediting

**Installation:**
```bash
/plugin marketplace add SCgeeker/P-SCO
/plugin install p-cso-skills
```

**Status:** Preview/Beta - Ready for testing and feedback

---

## [1.0.0] - 2025-10-26

### Initial Release

**Personal Writing System (Pre-Marketplace Format)**

First implementation of P-CSO (Pinker's Cognitive Style Optimization) framework for academic writing assistance.

#### Components
- 1 agent: writing-manager (orchestration)
- 6 skills: p-cso-workflow, pinker-syntax, pinker-coherence, pinker-quick, notes-to-manuscript, english-editing
- Documentation: p-cso-writing-workflow.md, skills-vs-agents-guide.md, cross-device-setup.md
- Academic manuscript example

**Format:** Personal `.claude/` directory structure
**Language:** English
**Total:** ~25,000 words of prompts and documentation

---

## Future Plans

### [1.0.0] - Planned
- Incorporate user feedback from 0.9.0 preview
- Refine YAML descriptions based on usage patterns
- Add troubleshooting section based on common issues
- Potential addition of example use cases
- Consider multilingual support (English version of README)

### [1.1.0] - Ideas
- Advanced skills for specific academic disciplines
- Integration guides for popular tools (Zotero, Obsidian)
- Video tutorials or interactive examples
- Community-contributed examples

---

**Framework:** Based on Steven Pinker's "The Sense of Style" (2014)
**Maintainer:** Sau-Chin Chen (pmsp96@gmail.com)
**Repository:** https://github.com/SCgeeker/P-SCO
