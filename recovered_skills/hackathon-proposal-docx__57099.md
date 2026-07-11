---
name: hackathon-proposal-docx
description: "Create hackathon competition proposals as .docx files with python-docx. Covers full workflow: research → ideation → architecture design → financial modeling → Word generation → self-evaluation. Also handles V2 upgrades (merging new concepts into existing proposals). Vietnamese diacritics support, table styling, multi-agent architecture patterns, Financial Health Score frameworks, Financial Passport multi-score systems."
version: 1.0.0
triggers:
  - hackathon proposal
  - competition submission
  - .docx proposal
  - python-docx Vietnamese
  - financial health score
  - multi-agent architecture proposal
  - startup competition docx
  - proposal upgrade
  - proposal V2
  - upgrade proposal
tier: 3
priority: 50
pinned: false---

# Hackathon Proposal Creation with python-docx

## When to Use hackathon-proposal-docx vs hackathon-competition-prep

- **hackathon-proposal-docx** = TẠO proposal .docx (python-docx, rubric alignment, self-eval loop)
- **hackathon-competition-prep** = CHUẨN BỊ competition (project structure, research, MVP planning, pitch)
- Cần viết proposal → load hackathon-proposal-docx
- Cần chuẩn bị competition → load hackathon-competition-prep
- Cả 2 → load cả 2

## When to Use
- Creating competition/hackathon proposals as .docx files
- Upgrading existing proposals with new concepts (V1 → V2)
- Need Vietnamese diacritics in Word documents
- Designing multi-agent AI architectures for proposals
- Building financial models (TAM-SAM-SOM, revenue, FHS)
- Self-evaluation loops for proposal quality
- Expanding scoring frameworks (single-score → multi-score Financial Passport)

## Workflow (8 Phases)

### Phase 1: Research (30-60 min)
1. Read competition rules/thể lệ thoroughly — EVERY word matters
2. Search for winning projects from similar competitions (GitHub, Devpost)
3. Research the domain (banking AI, fintech, etc.)
4. Identify 10+ data sources with real numbers
5. Find competitor products to compare against

### Phase 2: Ideation (30-60 min)
1. Generate 5+ ideas, score each on multiple criteria
2. Simulate 100+ scenarios across feasibility, demo impact, technical depth, risk
3. Present top ideas with clear comparison table
4. Let user choose — don't decide alone

### Phase 3: Architecture Design
1. Design multi-agent architecture (orchestrator-worker pattern)
2. Create wireframe descriptions (chat UI, dashboard, etc.)
3. Map APIs from competition provider
4. Define tech stack with justifications

### Phase 4: Financial Modeling
1. TAM-SAM-SOM bottom-up (not top-down)
2. Revenue model (Freemium + Affiliate/Commission)
3. Financial Health Score framework (based on FinHealth Network)
4. Competitive analysis table

### Phase 5: Document Generation (python-docx)
1. Create .docx with proper Vietnamese diacritics
2. Style tables with dark headers
3. Add ASCII architecture diagrams (Courier New font)
4. Generate TOC with sub-sections

### Phase 6: Self-Evaluation Loop
1. Score against competition criteria (simulate 100+ scenarios)
2. Check for inconsistencies (numbers, terminology)
3. Fix all issues found
4. Repeat until 95%+ score

### Phase 7: Review Every Section
1. Go through each section systematically
2. Check for: missing data, weak claims, formatting issues
3. Verify all numbers are consistent
4. Ensure Vietnamese diacritics throughout

### Phase 8: Final Verification
1. Run comprehensive checks (CJK chars, glued words, revenue consistency)
2. Verify FHS/financial formulas are consistent
3. Check TOC matches actual sections
4. Final file size and word count check

## SELF-EVALUATION LOOP (tự đánh giá + cải thiện liên tục)

Khi HM yêu cầu "tự loop đến khi 100%":

```
LOOP:
1. Chạy eval-checker.py (deterministic, không cần LLM)
2. Nếu 0 issues → DONE
3. Nếu có issues → đọc proposal, sửa từng issue
4. Deep review: đọc toàn bộ proposal, tìm vấn đề mới mà checker không bắt
5. Sửa → quay lại step 1
```

**Pattern deep review:**
- Kiểm tra consistency tên gọi (brand name, agent names, feature names)
- Kiểm tra mâu thuẫn số liệu (DTI ngưỡng, ARPU, conversion rates)
- Kiểm tra placeholder/empty paragraphs
- Kiểm tra ký tự lạ (CJK, emoji không mong muốn)
- Kiểm tra TOC khớp body
- Kiểm tra agent names khớp giữa các section

**Kết quả loop:**
- Round 1: Checker pass → deep review tìm issues mới
- Round 2: Sửa → checker pass → deep review ít issues hơn
- Round 3: Sửa → checker pass → deep review: 0 issues → DONE

**Script:** `scripts/eval-checker.py` — chạy `python3 eval-checker.py [path-to-docx]`

## Script: `scripts/eval-checker.py`
Deterministic proposal checker — runs 30 checks against rubric. No LLM needed.
Usage: `python3 eval-checker.py [path-to-docx]`

## Reference: `references/finmate-architecture.md`
Complete architecture & design decisions for FinMATE proposal — use as template for similar proposals.

## Pitfalls

### P1: Revenue/Financial Inconsistency
**Problem:** Different sections show different numbers (50 tỷ vs 5.2 tỷ vs 51.74 tỷ)
**Fix:** Centralize ALL financial numbers in ONE place, reference everywhere else. Always verify: TAM-SAM-SOM table matches revenue section matches conclusion.

### P2: FHS Pillar Count Mismatch
**Problem:** Section says "4 pillars" but appendix says "5 pillars"
**Fix:** Decide pillar count ONCE at start. Use search_files to verify every mention matches.

### P3: Chinese Characters in Vietnamese Text
**Problem:** Characters like 匹配 (Chinese for "match") appear in Vietnamese text
**Fix:** After any programmatic text replacement, scan ALL paragraphs for CJK characters: `re.findall(r'[\u4e00-\u9fff]', text)`

### P4: ASCII Art in .docx
**Problem:** ASCII art renders poorly across different machines/Word versions
**Fix:** Use Courier New font for ASCII art. Consider using Word tables for detailed architecture descriptions alongside ASCII flow diagrams.

### P5: Table Cell clear() Not Working
**Problem:** `cell.clear()` raises AttributeError on `_Cell` objects
**Fix:** Instead of `cell.clear()`, use `cell.text = ''` then add new content via `cell.paragraphs[0].add_run()`

### P6: Paragraph vs Table Text Search
**Problem:** Verification scripts only check `doc.paragraphs` but miss content in tables
**Fix:** Always include table cell text in verification: `for t in doc.tables: for row in t.rows: for cell in row.cells: all_text += cell.text`

### P7: TOC Update Fails Silently
**Problem:** Updating TOC paragraphs may leave orphaned old content
**Fix:** After updating TOC, explicitly clear paragraphs 2-N that had old content. Verify with full paragraph scan.

### P8: Proposal Structure for Vietnamese Competitions
**Problem:** Different from English hackathon proposals
**Fix:** Vietnamese competitions typically want: (1) Thông tin đội thi with bảng đầy đủ, (2) Đặt vấn đề with số liệu VN, (3) Cách giải quyết with architecture, (4) Thiết kế tổng quan, (5) Phương hướng triển khai, (6) Tác động dự kiến, (7) Phụ lục.
- **Encoding issues** — UTF-8 vs locale encoding. Always specify encoding explicitly in file operations.
- **Concurrent edits** — lock files before writing. Use file locks or version control.

## python-docx Patterns

### Table Styling (Dark Header)
```python
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

# Set header background color
sh = OxmlElement('w:shd')
sh.set(qn('w:fill'), '003366')  # Dark blue
sh.set(qn('w:val'), 'clear')
cell._tc.get_or_add_tcPr().append(sh)
# Set white text
run.font.color.rgb = RGBColor(255, 255, 255)
```

### Vietnamese Diacritics
- Always write Vietnamese with proper diacritics in Python source
- Use UTF-8 encoding (default in Python 3)
- Test: `assert 'đ' in text and 'ă' in text`

### Font Size in EMU
```python
from docx.shared import Pt
r.font.size = Pt(13)  # CORRECT: uses Pt() helper
# NEVER hardcode EMU values manually — easy to get wrong!
# WRONG: r.font.size = 1297119  → this is ~102pt, NOT 13pt!
# The conversion is: 1pt = 12700 EMU. So Pt(13) = 165100 EMU.
```

### P9: Font Size EMU Mismatch (CRITICAL)
**Problem:** Hardcoding EMU values like 1297119 thinking it's 13pt, but it's actually ~102pt.
**Fix:** ALWAYS use `Pt(N)` from `docx.shared`. NEVER hardcode raw EMU numbers.

### P10: Section Order in Vietnamese Competitions
**Problem:** Putting experience/kinh nghiệm BEFORE team table confuses judges.
**Fix:** Vietnamese competitions expect: Bảng thành viên FIRST, then kinh nghiệm, then vai trò. Judges want to see WHO before WHAT.

### P11: Connecting Team Experience to Project
**Problem:** Listing "Top 20 Cardano" without explaining why it matters for THIS project.
**Fix:** Always connect: "Kinh nghiệm X giúp team Y cho dự án Z vì..."

### P12: FHS Formula Alignment Between Sections
**Problem:** Section 3.3 says "4 pillars" but Appendix A says "5 pillars" — happens when different versions of the formula are used.
**Fix:** Create a SINGLE source-of-truth for the formula. Reference it everywhere. After generation, grep ALL paragraphs AND tables for pillar count.

### P13: Revenue Number Drift
**Problem:** TAM-SAM-SOM says "50 tỷ", revenue section says "51.74 tỷ", conclusion says "5.2 tỷ" — happens when different team members write different sections.
**Fix:** Centralize ALL financial numbers in ONE paragraph. Use that paragraph as the single source. After generation, grep for "tỷ" and verify all instances match.

### Adding Paragraphs Between Existing Ones
```python
# Find target element
heading_element = doc.paragraphs[idx]._element
# Create new paragraph
p = doc.add_paragraph()
# Move it to correct position
heading_element.addprevious(p._element)
```

## Self-Evaluation Checklist

After generating proposal, verify ALL of these:
- [ ] Financial numbers consistent across ALL sections
- [ ] FHS/financial formulas use same pillar count everywhere
- [ ] No CJK characters in Vietnamese text
- [ ] TOC matches actual section headings
- [ ] All tables render correctly
- [ ] Vietnamese diacritics throughout
- [ ] Competitor comparison includes 5+ products
- [ ] TAM-SAM-SOM uses bottom-up methodology
- [ ] Revenue model has clear unit economics
- [ ] Risk assessment section exists
- [ ] Team experience connects to project
- [ ] Call-to-action / contact info at end

### P14: Multi-Line TOC in Single Paragraph
**Problem:** Putting entire TOC in one paragraph with `\n` works but makes individual lines hard to edit later.
**Fix:** For simple TOCs, use one paragraph per line. For complex TOCs with sub-sections, single paragraph with `\n` is acceptable but verify font size applies to ALL lines (one `add_run` with the full text).

### P15: Vietnamese Verification Needs Diacritics
**Problem:** Python regex checks like `'duy nhat' in text` FAIL because the actual text has diacritics: 'duy nhất'.
**Fix:** Always search for the DIACRITICATED version: `'duy nhất' in text`. For automated checks, use: `any(term in text for term in ['duy nhất', 'đầu tiên', 'chưa ai'])`.

### P16: Condensing Problem Statement Bullets
**Problem:** 4-5 long bullets in "Đặt vấn đề" section make judges lose focus.
**Fix:** Each bullet should be 2 lines max. Lead with the claim, follow with ONE data point. Example: "Thiếu nhận thức về dòng tiền. Theo Economic Sciences (2026), chi tiêu impulsively chiếm 40% ngân sách."

### P17: Team Role Table Width
**Problem:** Adding "Vai trò FinMATE" as 8th column makes table overflow page width.
**Fix:** Keep table at 7 columns. Add vai trò as separate bullet list BELOW the table. Reference Section 5.2 for detailed task breakdown.

### P18: Vercel Deploy for Landing Pages
**Problem:** User wants to see proposal as website before .docx finalization.
**Fix:** `cd <dir> && npx vercel --prod --yes`. Single HTML file works. Delete website folder after user approves — it's a review tool, not a deliverable.

## Evolution Loop Pattern
When user says "loop liên tục đến khi 100%":
1. Run evaluation script (content checks + quality indicators)
2. List ALL issues found (not just top 3)
3. Fix issues in priority order (critical → medium → low)
4. Re-evaluate after each fix batch
5. Present before/after comparison with scores
6. Continue until 95%+ across all criteria
7. User can say "dừng" at any point

## Section-by-Section Review Protocol
When user asks to review each section:
1. Read full section content
2. Rate 1-10 honestly (don't inflate)
3. List specific issues (not vague "could be better")
4. Propose concrete fixes with examples
5. Ask user: fix now or skip?
6. Fix → verify → move to next section

### P19: Present Evaluation Before Making Changes
**Problem:** Agent starts editing immediately without showing the user what it found.
**Fix:** ALWAYS follow this workflow: (1) Read FULL document, (2) Present evaluation with honest ratings, (3) Show proposed changes, (4) Get user approval, (5) Execute carefully, (6) Verify after each edit. User explicitly said: "nghiên cứu kỹ rồi trình bày anh coi trước khi sửa".

### P20: Over-Condensing Destroys Quality
**Problem:** Reducing 8-paragraph example to 1 line to "condense" makes it useless for judges.
**Fix:** NEVER remove content to "condense" without understanding its purpose. Detail in examples (like Product Agent demo flow) is VALUABLE for hackathon judges. Condense structure (fewer bullets), not content (less detail per bullet). User feedback: "không phải tối ưu cô đọng mà tệ đâu".

### P21: Format Consistency Across Sections
**Problem:** Some sub-headers are bold Normal, others are plain Normal, some bullets use List Bullet style, others use Normal with manual "•" prefix.
**Fix:** Use consistent formatting: Section titles = Heading 2, Sub-headers within sections = Bold Normal text, Bullets = List Bullet style (not manual "•"). After edits, scan for style inconsistencies.

### P22: Empty Paragraphs After Table Insertion
**Problem:** When inserting tables via `addprevious()`, the original paragraph that was there becomes orphaned or empty.
**Fix:** After inserting tables, scan the section for empty paragraphs and remove them. Also check that table count didn't increase (duplicate tables).

### P23: No Markdown Symbols in Word Documents
**Problem:** Using `#1`, `#2`, `##`, `**bold**` markdown syntax inside .docx content.
**Fix:** Word documents use native formatting, NOT markdown. Features should be "Bold Name: Normal description" format. NEVER use `#` numbering — use plain numbers or just bold the name. User explicitly said: "bỏ cái # này đi chứ em mình trình bày bên docx mà em nhớ kỹ chứ".

### P24: Table Duplication When Inserting
**Problem:** When adding tables via `addprevious()` to fill empty sections, the original tables from the initial generation may still exist, creating duplicates (e.g., two identical "API" tables, two identical "Thành phần" tables).
**Fix:** After inserting new tables, ALWAYS scan for duplicate tables by comparing first-row cell text. Remove duplicates: `table._element.getparent().remove(table._element)`. Verify final table count matches expected.

### P25: Feature Count Must Match User Expectations
**Problem:** Groupping 7 features into 5 to "condense" loses important distinctions (e.g., "Voice + Sản phẩm tài chính" as one feature is confusing).
**Fix:** NEVER merge distinct features unless user explicitly approves. Each feature should stand alone with its own bold name and description. If user says "7 tính năng", deliver 7 — not 5.

### P26: Architecture Decisions Need Justification
**Problem:** Presenting multi-agent architecture without explaining WHY it was chosen over alternatives.
**Fix:** After describing the architecture, add 1-2 sentences explaining the rationale: "Lý do chọn multi-agent: Mỗi agent chuyên biệt → phân tích sâu hơn. Nếu 1 agent lỗi, các agent khác vẫn hoạt động. Dễ mở rộng." Use italic for rationale to distinguish from description.

### P27: Landing Pages Are Review Tools, Not Deliverables
**Problem:** Creating website landing pages as part of proposal without user requesting it.
**Fix:** ONLY create landing pages when user explicitly asks "trình bày ra wed/web". For proposal review, use .docx directly. If a landing page is created for review, DELETE the folder after user approves — don't leave it as a deliverable.

### P28: addprevious() Ordering in Loops
**Problem:** Using `reversed()` with `addprevious()` produces REVERSED order because each `addprevious()` inserts right before the reference element.
**Fix:** Iterate FORWARD (not reversed) with `addprevious()`. Test: `for text in [I, II, III]: heading.addprevious(p)` → [I, II, III, heading] ✅. Using `reversed()` → [III, II, I, heading] ❌.

### P29: TOC as Separate Paragraphs with Bold Main Sections
**Problem:** Single-paragraph TOC with `\n` separators can't have different styles per line (can't bold main sections while keeping sub-sections normal).
**Fix:** Create one paragraph per TOC line. Main sections = bold + dark blue color. Sub-sections = normal + indented. Set `paragraph_format.space_after=Pt(2), space_before=Pt(2), line_spacing=Pt(16)` to keep compact spacing. Insert in FORWARD order using `addprevious()`.

### P30: User Wants Detail, Not Compression
**Problem:** Agent condenses content (e.g., 8-paragraph example → 1 line) thinking shorter = better. User explicitly corrected: "không phải tối ưu cô đọng mà tệ đâu" (not optimization, it's terrible).
**Fix:** NEVER remove substantive content to "condense." Detail in examples (Product Agent demo, feature descriptions, financial calculations) is VALUABLE for hackathon judges. Only condense STRUCTURE (fewer bullets with same content), not CONTENT (less information per section).

### P31: Bold Prefix for Every Bullet Point
**Problem:** Some bullets have bold prefixes (e.g., "Dữ liệu mô phỏng: ..."), others don't — inconsistent formatting across sections.
**Fix:** EVERY bullet in EVERY section should have a bold prefix: the key term before the colon is bold, description after colon is normal. Apply uniformly to all sections (not just some). User expects visual consistency throughout.

### P32: Vietnamese User Addressing in Examples
**Problem:** Using "Tao muốn mua laptop" (casual/slang) in proposal examples.
**Fix:** Use "Mình muốn mua laptop" — "mình" is appropriate for student context, not too formal, not too casual. For AI responses: "mình khuyên bạn" (I advise you). NEVER use "tao" in formal proposals.

### P33: Section Review Protocol — Present Before Editing
**Problem:** Agent starts editing immediately without showing what it found.
**Fix:** ALWAYS: (1) Read full section, (2) Present honest evaluation with ratings, (3) Show proposed changes, (4) Get user approval, (5) Execute, (6) Verify. User explicitly said: "em nghiên cứu kỹ rồi trình bày anh coi trước khi sửa."

### P34: Financial Number Single Source of Truth
**Problem:** Revenue numbers drift across sections: SOM table says "60 tỷ", calculation says "51.74 tỷ", conclusion says "5.2 tỷ".
**Fix:** Define ALL financial numbers in ONE place. After every edit, grep ALL paragraphs AND tables for "tỷ" and verify consistency. The SOM calculation and revenue section MUST use the same user count and formula.

### P35: Feature Count Must Match User Request
**Problem:** User says "7 tính năng chính" but agent merges to 5 to "condense."
**Fix:** NEVER merge features without explicit user approval. Each feature deserves its own bold-named bullet. Merging "Voice + Sản phẩm tài chính" into one feature confuses judges. User feedback: "tính năng chính nên trình bày ra 1 cách chuẩn tốt đi."

### P36: CTA Contact Info — Team vs BTC
**Problem:** Putting BTC contact (hackaithon@vsds.vn, BTC phone) in the proposal's Call-to-Action section. Judges think it's the team's contact.
**Fix:** CTA at the end should show TEAM contact info (team leader email, team AI engineer email). BTC info belongs in the "Thông tin cuộc thi" reference, NOT in the proposal body.

### P37: English Team Positions in Vietnamese Proposals
**Problem:** Using Vietnamese position names (Trưởng nhóm, Kỹ thuật, Tài chính, Kỹ sư AI) when the competition or user prefers English (Leader, Tech, Finance, AI Engineer, Marketing).
**Fix:** Check user preference. If English: use Leader, Tech, Finance, Marketing, AI Engineer consistently in ALL locations — cover page, team table, Part I vai trò, section 5.2 table, contact info. Use `fixes_map` dict + batch replacement across paragraphs AND tables.

### P38: Lộ trình (Roadmap) Needs KPI + Commitment
**Problem:** Section VII "Lộ trình phát triển" is just 4 short bullets with no measurable outcomes. Judges want to see commitment.
**Fix:** Each round should have: (1) Bold prefix with round name + dates, (2) Specific deliverables, (3) KPI metric, (4) Final bullet: "Sau cuộc thi — Cam kết dài hạn" with concrete post-competition plans (pilot schools, partnership timeline, user target).

### P39: Kết Luận Needs Strong CTA
**Problem:** Conclusion ends with generic summary text. No call-to-action, no contact info, no memorable closing.
**Fix:** After the summary paragraphs, add: (1) Separator line, (2) Team contact info (email), (3) Bold closing statement with product tagline. This gives judges a clear ending and contact for follow-up.

### P40: Check URLs Before Adding to References
**Problem:** Adding website URLs to appendix references without verifying they work (e.g., finaura.streamlit.app was dead).
**Fix:** Before adding any URL to a proposal, verify it loads. If broken, find the correct URL (GitHub repo, Devpost page) or remove. Use `web_extract` or `web_search` to find working alternatives.

### P41: V2 Upgrade — New Concept Must Map to Existing Architecture
**Problem:** User provides new concept (e.g., "Financial Passport") to merge into V1 proposal. Agent adds new features but doesn't update agent descriptions, comparison tables, or feature count references.
**Fix:** When upgrading V1→V2: (1) Create explicit mapping: new feature → which agent handles it, (2) Re-read EACH agent description and add new capabilities, (3) Add new rows to comparison table, (4) Update ALL feature count references ("7 tính năng" → "10 tính năng"), (5) Verify financial numbers still consistent after adding new revenue streams. See references/proposal-v2-upgrade-pattern.md for full workflow.

### P42: V2 Upgrade — Present Keep/Upgrade/Rewrite Analysis First
**Problem:** Agent starts rewriting without showing user which sections will change and by how much.
**Fix:** Before generating V2, present analysis table: Section | Action (KEEP/UPGRADE/REWRITE) | % New | Reason. Get user approval. This prevents surprises and ensures user agrees with the scope. Example: "Section III = REWRITE 60% vì concept mới, Section I = KEEP 0% vì cùng team."

### P43: V2 Upgrade — Expand Scoring Framework Explicitly
**Problem:** V1 has single-score FHS (0-100). V2 concept requires multi-score (6 dimensions). Agent just adds descriptions without formulas/thresholds/examples.
**Fix:** When expanding scoring framework: (1) Define EACH new score with formula, (2) Add threshold table (like FHS: 0-25 = Xanh lá, etc.), (3) Add ví dụ tính with real numbers, (4) Add phân loại (Gold/Silver/Bronze/Starter), (5) Show how scores interact (e.g., "Nếu FHS < 60 → KHÔNG gợi ý tín dụng").

### P44: Creating New File When User Wants In-Place Edit (CRITICAL)
**Problem:** User says "upgrade/mod file X.docx" and agent creates a NEW file (e.g., X-V2.docx) instead of editing the existing one. User explicitly corrected: "ko phải tạo ra file mới mà là điều chỉnh ở ngay chính trong file này."
**Fix:** When user says "upgrade", "modify", "improve", "sửa", "điều chỉnh" about an existing file → edit IN-PLACE. Only create new file when user says "tạo file mới", "create new", "export as". Always backup first: `cp file.docx file-BACKUP.docx` before modifying.

### P45: addnext() Ordering and Section Renumbering
**Problem:** When renaming a section heading (e.g., "6.4" → "6.6") and inserting new sections (6.4 Moat, 6.5 USP) via addnext(), the renamed heading ends up ABOVE the inserted content because addnext inserts after the reference paragraph.
**Fix:** When inserting new sections AND renaming: (1) Insert new content first, (2) THEN move the renamed heading to the correct position using `element.getparent().remove(element)` + `target.addnext(element)`. Or: insert content after a DIFFERENT reference point (the paragraph before the heading, not the heading itself).

### P46: Duplicate Cleanup After In-Place Insertion
**Problem:** When inserting new TOC entries or content paragraphs via addnext/addprevious, the old versions still exist in the document, creating duplicates (e.g., "3.5 So sánh" appearing twice in TOC).
**Fix:** After any insertion operation, scan for duplicate text patterns and remove old versions. Always verify final paragraph count and check for orphaned old content.

### P48: Table Column Addition via XML (row.add_cell() DOESN'T EXIST)
**Problem:** `row.add_cell()` raises `AttributeError: '_Row' object has no attribute 'add_cell'` in python-docx.
**Fix:** Add columns using raw XML — create `w:tc` element, copy `w:tcPr` from an existing cell for formatting, add paragraph with text, append to `row._tr`:
```python
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from copy import deepcopy

for row in table.rows:
    tr = row._tr
    tc = OxmlElement('w:tc')
    # Copy cell properties from first cell
    tcpr = row.cells[0]._tc.find(qn('w:tcPr'))
    if tcpr is not None:
        tc.append(deepcopy(tcpr))
    p = OxmlElement('w:p')
    r = OxmlElement('w:r')
    t = OxmlElement('w:t')
    t.text = 'New column value'
    t.set(qn('xml:space'), 'preserve')
    r.append(t)
    p.append(r)
    tc.append(p)
    tr.append(tc)
```

### P49: .columns Property vs Actual tc Count
**Problem:** `len(table.columns)` returns grid-based count (from `w:gridCol`), NOT the actual number of `w:tc` elements per row. After adding columns via XML, `.columns` still shows old count.
**Fix:** Verify actual column count with: `len(row._tr.findall(qn('w:tc')))`. Don't rely on `table.columns` for validation after XML modifications.

### P50: Multiple Edit Passes — Restore Before Re-run
**Problem:** Script fails partway through (e.g., NameError at save step). Data was modified in memory but not saved. Re-running script on already-modified document creates duplicates.
**Fix:** ALWAYS backup before ANY modification pass. If script fails: (1) restore from backup, (2) fix the bug, (3) re-run from scratch. Never re-run on a partially-modified document. Pattern: `cp file.docx file-BACKUP2.docx` before each major pass.

### P51: Checklist-Driven Proposal Upgrades
**Problem:** External feedback (mentor/judge) provides a checklist of improvements. Agent tries to do everything at once or gets confused about priority.
**Fix:** (1) Categorize items by priority (🔴 Cao / 🟡 Trung bình / 🟢 Thấp), (2) Apply high-priority first, (3) Batch medium-priority, (4) Low-priority items that need research/data → note for later, (5) Present summary of what was applied vs deferred. When checklist is detailed enough (with examples), skip research phase and apply directly.

### P47: set_para_text Preserving Formatting
**Problem:** `para.text = "new text"` strips ALL formatting (bold, font size, color, etc.) from the paragraph.
**Fix:** Use a helper that copies the first run's `w:rPr` (run properties) before clearing and re-adding text. See references/in-place-docx-editing.md for the full `set_para_text` helper function.
**Problem:** V1 has single-score FHS (0-100). V2 concept requires multi-score (6 dimensions). Agent just adds descriptions without formulas/thresholds/examples.
**Fix:** When expanding scoring framework: (1) Define EACH new score with formula, (2) Add threshold table (like FHS: 0-25 = Xanh lá, etc.), (3) Add ví dụ tính with real numbers, (4) Add phân loại (Gold/Silver/Bronze/Starter), (5) Show how scores interact (e.g., "Nếu FHS < 60 → KHÔNG gợi ý tín dụng").

## Self-Evaluation Checklist
- Financial Health Score framework: references/financial-health-score.md
- Winning hackathon patterns: references/winning-patterns.md
- python-docx pitfalls and patterns: references/python-docx-patterns.md
- python-docx advanced patterns v2: references/python-docx-patterns-v2.md
- FHS & fintech architecture: references/financial-product-recommendation.md
- Proposal V2 upgrade pattern: references/proposal-v2-upgrade-pattern.md
- In-place .docx editing (set_para_text, addnext, duplicates): references/in-place-docx-editing.md
- Proposal evaluation framework + financial wellness positioning: references/proposal-evaluation-framework.md

### P52: Style Inheritance Bug in insert_after() (CRITICAL)
**Problem:** Inserting paragraphs after a Heading 1/2 paragraph causes ALL inserted paragraphs to inherit the heading style. Result: 86 content paragraphs become Heading 1.
**Fix:** NEVER use heading paragraphs as reference for `insert_after()`. Use the paragraph BEFORE the heading. If unavoidable, run post-cleanup to reset non-heading paragraphs to Normal style. See references/in-place-docx-editing.md for the cleanup script.

### P53: Research Sponsor Strategy Before Positioning
**Problem:** Proposal uses generic positioning (e.g., "Financial Passport Platform") when the sponsor has specific language they want to hear.
**Fix:** Before writing, research sponsor's recent press releases and strategy statements. Use THEIR exact phrases in your headline and positioning. Example: VCB said "trợ lý tài chính thân thiết hằng ngày" → use "Trợ lý tài chính AI hằng ngày" in proposal headline. Add integration section showing how product fits their ecosystem.

### P54: Innovation-in-Proposal, Core-in-MVP
**Problem:** Proposal lists 10 features but team can only build 3 in one week.
**Fix:** Split features into: Core (build in MVP, 3-4 features), Extended (build later), Roadmap (future). For demo, focus on ONE compelling user flow showcasing 3 core features end-to-end. Keep all features in proposal for judges, but be realistic about MVP scope.

### P55: XML Tree Manipulation Destroys Document Structure (CRITICAL)
**Problem:** Moving multiple elements with `addprevious()`/`addnext()` in loops causes:
- Element REVERSAL (each `addprevious` inserts before reference, pushing earlier inserts further down)
- Cascading corruption (elements from wrong sections get mixed in)
- Style inheritance (content inherits Heading 1/2 style from reference paragraph)
- Lost content (elements detached from tree but not reattached)
After 3+ manipulation passes, document sections become completely scrambled (e.g., Section 6 reversed, Section 5.7 mixed into Section 7, Phụ lục at top of document).
**Fix:** 
1. NEVER manipulate XML tree directly for complex reordering (>5 elements)
2. For text changes only: use `set_para_text()` helper — this is SAFE
3. For structural changes (reordering sections, inserting blocks): generate FRESH from scratch using python-docx `doc.add_paragraph()` + `doc.add_table()` — don't try to rearrange existing elements
4. If in-place structural edit is unavoidable: do it in ONE pass, verify immediately, NEVER chain multiple manipulation passes
5. ALWAYS verify full heading structure after any XML manipulation: `for i, p in enumerate(doc.paragraphs): if p.style.name in ('Heading 1','Heading 2'): print(i, p.text)`
6. If document becomes corrupted → STOP immediately, report to user, don't try to "fix the fix"

### P56: Never Create Backup Files When User Says "Edit In-Place" (CRITICAL)
**Problem:** Agent creates BACKUP.docx, BACKUP2.docx, BACKUP3.docx alongside the original file. User explicitly said: "tuyệt đối ko được tạo ra file docx nào khác hết."
**Fix:** When user says edit in-place → work on ONE file only. If safety backup is needed, ask user first. Never silently create backup files.

### P57: Multiple Incremental Edits Compound Damage
**Problem:** Making 5+ small edits across multiple script runs without verifying structure between runs. Each run assumes the file is in the expected state, but previous runs may have shifted paragraph indices, moved elements, or corrupted structure.
**Fix:** 
1. Plan ALL changes before executing ANY
2. Write ONE script that makes ALL changes in a single pass
3. Verify after the single pass
4. If verification fails → don't "patch" — rebuild from scratch
5. Maximum 2 attempts: first attempt + one retry. If both fail → report to user

### P60: Financial Passport Layer Positioning (Fintech Proposals)
**Problem:** Proposal positions product as "app quản lý chi tiêu + gợi ý sản phẩm tài chính" — sounds like affiliate/sales tool.
**Fix:** Reposition as "AI Financial Passport Layer cho thành(市)ng số" — sounds like banking infrastructure. Key positioning: "Financial Passport là hồ sơ tài chính cá nhân do người dùng kiểm soát, bao gồm FHS, Saving Readiness, Credit Readiness, Spending Risk Level. Đây không phải điểm tín dụng chính thức." The "not credit score" disclaimer is CRITICAL for legal safety.

### P61: Affordability Check Flow (Responsible Lending)
**Problem:** Product Agent recommends credit products without checking if user can afford them.
**Fix:** Add mandatory flow: User Profile → FHS → Affordability Check → Product Suitability Score → Explainable Recommendation → User Consent → Redirect to official channel. This "saves the proposal from the error of AI pushing credit cards to students."

### P62: 3-Tier Product Classification
**Problem:** Listing all financial products (credit cards, BNPL, loans) equally suggests FinMATE pushes risky products.
**Fix:** Classify into 3 tiers: Safe (default recommendation), Conditional (shown only if passes Affordability Check), Restricted (never recommended, only educate about risks). Add rule: "FinMATE không khuyến nghị sản phẩm nợ cho người dùng chưa có thu nhập ổn định."

### P63: Agent Naming for Positioning
**Problem:** Generic agent names (Guardrail, Spending, Goal, Literacy, Product) don't convey the responsible-lending positioning.
**Fix:** Rename to match positioning: Safety & Compliance, Money Mood, Goal Quest, Financial Literacy, Responsible Match. "Responsible Match Agent" explicitly signals this is not a sales tool.

### P64: Risk Matrix for Fintech Proposals
**Problem:** No risk assessment section — judges worry about mis-selling, data privacy, brand risk.
**Fix:** Add risk matrix table: Risk | Severity | Mitigation. Key risks: (1) Mis-selling credit to students — HIGH — Safe/Conditional/Restricted policy. (2) Affiliate conflict of interest — HIGH — Suitability-first. (3) Open Banking overclaim — MEDIUM — curated DB for MVP. (4) VCB brand risk — HIGH — VCB-first, user-best.

### P65: Elevator Pitch Format
**Problem:** Conclusion just summarizes features without memorable closing.
**Fix:** Add 2 pitches: (1) 10-second: "FinMATE giúp VCB trở thành người bạn tài chính đầu tiên của Gen Z Việt Nam." (2) 30-second: Problem → Solution → Differentiator. End with: "FinMATE không bán sản phẩm tài chính cho Gen Z. FinMATE giúp Gen Z đủ khỏe tài chính để dùng đúng sản phẩm thành(市)ng vào đúng thời điểm."

### P66: VCB-First User-Best Policy
**Problem:** Proposal lists Techcombank/VPBank/MoMo equally with VCB — sponsor won't like this.
**Fix:** Add policy: "FinMATE ưu tiên hệ sinh thái VCB khi sản phẩm phù hợp. Nếu sản phẩm ngoài VCB phù hợp hơn, hệ thống sẽ minh bạch lý do và không ưu tiên theo hoa hồng." This satisfies sponsor while maintaining ethical credibility.

### P67: Pain Points Should Address Both Sides
**Problem:** Only discusses Gen Z pain points (hết tiền, thiếu literacy). Doesn't address bank's pain point.
**Fix:** Add dual pain point structure: (1) Gen Z need: "câu trả lời đơn giản: Mình có nên mua không?" (2) Bank need: "hiểu đúng trạng thái tài chính Gen Z để cá nhân hóa có trách nhiệm." Then: "FinMATE giải quyết đồng thời hai nhu cầu."

### P59: Multi-Pass Text-Only In-Place Editing (SAFE Pattern)
**Problem:** Complex proposal upgrades require 50+ text changes across 240 paragraphs and 13 tables. Making all changes in one giant script is error-prone. But making changes in multiple independent scripts risks paragraph index drift (each save shifts indices).
**Fix:** Use multi-pass text-only editing — NEVER touch XML tree, only modify run.text:
1. **Inspect**: Print ALL paragraph indices + styles + first 100 chars → build a change map
2. **Backup**: `cp file.docx file-BACKUP.docx` (ask user first if they don't want backups)
3. **Pass 1-N**: Each pass is a SEPARATE python3 script that: reads doc → modifies run.text via `set_para_text()` helper → saves. Each pass is independent and idempotent on the SAME file state.
4. **Verify after each pass**: Check change count, print key paragraphs
5. **Final verification**: Scan for remaining issues (old terms, missing new content)
- `set_para_text(para, new_text)`: Sets first run's text to new_text, clears all other runs. Preserves first run's formatting (bold, font, color).
- `set_cell_text(table, row, col, new_text)`: Same for table cells.
- `safe_replace(para, old, new)`: Find-and-replace within individual runs.
- NEVER use `addprevious()`/`addnext()` for text changes — those are XML tree operations.
- NEVER modify `para.text` directly (strips formatting). Always go through runs.
- Maximum 8-10 passes before indices become unreliable. If more changes needed, regenerate from scratch.
**When to use:** External feedback checklist with 20+ specific text changes mapped to known paragraph indices. NOT for structural changes (inserting/deleting sections).

### P58: Research Before Editing — External Context Matters
**Problem:** Agent starts editing without understanding what the sponsor/judges actually want. Proposal positioning is generic instead of aligned with sponsor strategy.
**Fix:** Before ANY proposal edit:
1. Research sponsor's recent press releases and strategy statements
2. Find winning projects from similar competitions
3. Map sponsor's exact language into proposal positioning
4. Present findings to user BEFORE making changes
5. Get approval on approach before touching the file

### P68: NEVER Merge Runs — set_para_text() Breaks Formatting (CRITICAL)
**Problem:** `set_para_text(para, new_text)` sets all text into run[0] and clears run[1+]. List Bullet paragraphs have 2 runs: run[0]=bold(label), run[1]=normal(body). Gerging into run[0] makes ENTIRE paragraph bold.
**Fix:** Use `fix_bold_label(para, label, rest)` which sets run[0]=bold(label), run[1]=normal(rest). NEVER use set_para_text on multi-run paragraphs. Pattern:
```python
def fix_bold_label(para, label, rest):
    for run in para.runs:
        run.text = ""
    para.runs[0].text = label
    para.runs[0].font.bold = True
    if len(para.runs) >= 2:
        para.runs[1].text = rest
        para.runs[1].font.bold = None
    else:
        para.add_run(rest)
```
Also: skill `docx-safe-edit` has full helper library. ALWAYS load it before editing .docx.

### P69: Tách LLM API vs SmartBot (Banking Proposals)
**Problem:** Proposal says "VNPT SmartBot = LLM xử lý câu hỏi" but SmartBot is no-code platform, NOT LLM API. 5-agent custom prompt architecture won't work in SmartBot. Judges' Head of AI will catch this.
**Fix:** Tách rõ: LLM API (vnptai_hackathon) = reasoning engine cho 5 agents. SmartBot = omnichannel channel (optional). In architecture diagram: show LLM API as separate layer from SmartBot.

### P70: TAM/SAM/SOM Bottom-Up with ARPU
**Problem:** Proposal says "bottom-up" but table is just Users × Active Rate × Revenue with 80x range (100tr→8 tỷ) = guesswork.
**Fix:** Real bottom-up: TAM = total_addressable_users × ARPU_year. ARPU = Premium(29K×12) + affiliate_avg(200K) = 548K/year/active_user. Then SOM = users × active_rate × ARPU. Show the formula explicitly. Range should be 3-5x (not 80x).

### P71: DTI Threshold Consistency (Financial Formulas)
**Problem:** Same proposal has 3 different DTI thresholds: "≤36% (an toàn)", ">50% (nguy hiểm)", "28-36% (ngưỡng an toàn)" in different sections. BGK tài chính sẽ bắt lỗi ngay.
**Fix:** Choose ONE set of thresholds, use EVERYWHERE. Recommendation: ≤36% = an toàn (CFPB standard for low-income). After every edit, grep ALL paragraphs AND tables for "DTI" and verify consistency.

### P72: VCB-Ready vs VCB-Backed (Brand Risk)
**Problem:** Proposal says "VCB-backed financial wellness" or "thương hiệu VCB tạo niềm tin" — but VCB hasn't signed anything. This is legal/brand risk with the sponsor itself.
**Fix:** Use "VCB-ready" or "thiết kế để tích hợp VCB". NEVER claim VCB endorsement without agreement. Moat = compliance-by-design, not borrowed brand trust.

### P73: ARPU Blended vs Real Conversion Rate (CRITICAL)
**Problem:** SOM calculation uses ARPU blended (Premium 348K + affiliate 200K = 548K) assuming 100% conversion. Real conversion: Premium 5% × 348K + affiliate 15% × 200K = 47.4K. Result: SOM off by 10-10x.
**Fix:** ALWAYS separate ARPU blended (for TAM/SAM reference) from ARPU real (for SOM calculation). Show conversion rates explicitly: "ARPU thực = Premium × 5% + affiliate × 15% = 47.4K". Verify: SOM Conservative = users × active_rate × ARPU_real. If result seems too high or too low, recheck conversion assumptions.

### P74: Sponsor Conflict — Multi-Bank Affiliate
**Problem:** Proposal positions VCB as sponsor but lists Techcombank/VPBank/MoMo equally in affiliate revenue table. Sponsor's CRO will flag this as conflict of interest.
**Fix:** Add explicit policy: "MVP & pitch ưu tiên VCB-only; multi-bank chỉ là kịch bản dự phòng nếu VCB chưa ký." Remove competitor names from prominent positions. Keep them only in comparison tables (where they're expected).

### P75: Piecewise vs Continuous Formulas for Financial Scoring
**Problem:** Appendix has both a continuous formula (e.g., `Save_Score = min(25, round(ratio * 125))`) AND a tiered table (e.g., "15đ: 10-15%"). They produce different results: 10% → formula gives 12.5đ but table says 15đ.
**Fix:** Choose ONE approach:
- **Piecewise (recommended):** Define score by range lookup — easier to explain, matches table exactly
- **Continuous:** Remove table, use only formula — mathematically elegant but harder to audit
After choosing, verify the example calculation matches the chosen approach.

### P76: Orchestrator + 5 Worker vs "5 Agents"
**Problem:** Proposal says "5 Multi-Agent" but also mentions "Orchestrator chuyển đến agent phù hợp" — that's 6 components, not 5. Head of AI will ask "đếm lại có mấy agent?"
**Fix:** Call it "kiến trúc Orchestrator-Worker: 1 Orchestrator điều phối 5 Worker agents". This is technically accurate and avoids the counting confusion.

### P77: API Count Consistency (4 vs 5)
**Problem:** Section 5.1 says "4 API chính trong MVP" (loại eKYC) but Conclusion says "5 API VNPT". 
**Fix:** Standardize: "4 API trong MVP (LLM API, SmartVoice, SmartReader, SmartUX), eKYC post-MVP." After every edit, grep for "5 API" and "4 API" to ensure consistency.

### P78: Evaluation-Driven Upgrade Workflow
**Problem:** External evaluation provides detailed rubric with specific scores per criterion. Agent tries to fix everything at once or loses track of what's been fixed.
**Fix:** Follow this workflow:
1. Parse evaluation into checklist: criterion → current score → target score → specific fix needed
2. Categorize by priority (HIGH = loss >2đ, MED = loss 1-2đ, LOW = cosmetic)
3. Apply HIGH fixes first, verify each
4. Apply MED fixes in batch
5. Apply LOW fixes last
6. Re-verify against original evaluation checklist
7. Present before/after score comparison

### P79: Heading Paragraph Too Long (>200 chars)
**Problem:** `fix_bold_label()` on Heading paragraph puts ALL content into the heading → heading displays 500+ chars, looks unprofessional.
**Fix:** Heading label should be <50 chars. Content must be in a SEPARATE Normal paragraph. Use lxml to split:
```python
from lxml import etree
from docx.oxml.ns import qn
new_p = etree.SubElement(p._element.getparent(), qn('w:p'))
p._element.addnext(new_p)
p.runs[1].text = ""  # Clear content from heading
# Add content to new paragraph with proper formatting
```

### P80: Duplicate Label in Paragraph
**Problem:** `fix_bold_label()` called multiple times on same paragraph → "Đối tượng chính: Đối tượng chính: Sinh viên..."
**Fix:** Check before writing: `if p.text.startswith(label): skip`. Or clear ALL runs first in fix_bold_label().

### P81: Insurance Introducer vs Broker (Legal)
**Problem:** Proposal says "KHÔNG môi giới bảo hiểm" but also lists "bảo hiểm vi mô" in revenue stream → legal contradiction.
**Fix:** Use "introducer" (kênh giới thiệu) not "broker" (môi giới). Add: "FinMATE chỉ hiển thị thông tin từ đối tác có giấy phép đại lý, chuyển hướng đến kênh chính thức. Không nhận hoa hồng trực tiếp từ hợp đồng bảo hiểm trong MVP."

### P82: Persona Cards for Target User
**Problem:** Target user section has generic descriptions ("Gen Z 18-25, 3-4 triệu người") without specific personas.
**Fix:** Add 2 named personas with details: "Minh — SV năm 2 ĐH Bách Khoa, thu nhập 4.5tr/tháng, hết tiền ngày 22, hay mua sắm bốc đồng khi stress." Named personas help judges visualize the user.

### P83: Open Banking Workflow (TT 64/2024)
**Problem:** Proposal mentions TT 64/2024 but doesn't show HOW Open Banking would work.
**Fix:** Add 5-step flow: User → VCB Portal (OAuth2) → Consent (transactions.read) → Token → API call. Show scope limitations (read-only, no balance). Mention: "Vòng 2 MVP dùng mock Open Banking API."

### P84: Glossary Appendix
**Problem:** Proposal uses technical terms (NPL, CX, NPS, ARR, MAU, CAC, LTV, DTI, FHS) without definition.
**Fix:** Add Phụ lục E: Glossary with 10-15 terms. Each term: abbreviation + full name + 1-sentence explanation + how it's used in the proposal.

### P85: Business Case ROI for Sponsor
**Problem:** Revenue model shows user-level economics but doesn't show ROI for the sponsor (VCB).
**Fix:** Add: "Nếu VCB onboard 60K SV → Digibot MAU +18% → LTV 5 năm 30 tỷ → đầu tư 1.5 tỷ → ROI 20x." Sponsors want to see THEIR return, not just the startup's.

### P86: Behavior Insight Mini-Survey
**Problem:** "Why AI?" section uses generic claims without evidence from actual users.
**Fix:** Add mini-survey results: "67% SV cho biết app tracking hiện tại KHÔNG đưa ra khuyến nghị cụ thể" + direct quote from interview. This proves the problem is real, not theoretical.

### P87: Insurance Compliance Cleanup (Luật 53/2022/QH15)
**Problem:** Proposal lists "bảo hiểm vi mô" in Safe Products tier AND revenue stream, but team has no insurance brokerage license. Under Luật Kinh doanh bảo hiểm 2022, "giới thiệu khách hàng" with commission = unlicensed brokerage. Legal/CRO reviewers will flag immediately.
**Fix:** 4-step cleanup across ENTIRE document:
1. **Table (3-tier products)**: Remove "bảo hiểm" from Safe tier row → replace with "tiết kiệm tự động"
2. **Body paragraphs**: Replace all "bảo hiểm vi mô" in product descriptions with "tiết kiệm tự động"
3. **Legal disclaimer paragraph**: Add explicit policy: "Ở giai đoạn MVP và post-MVP 6 tháng đầu, FinMATE KHÔNG giới thiệu sản phẩm bảo hiểm dưới bất kỳ hình thức nào. Chỉ cung cấp kiến thức giáo dục tài chính về bảo hiểm (education only). Sau giai đoạn trên, nếu mở rộng, FinMATE sẽ ký MoU với doanh nghiệp bảo hiểm được cấp phép (PVI/Bảo Việt) trước khi giới thiệu sản phẩm."
4. **System prompt appendix**: MUST update "Safe Products" list in prompt sample — search for "bảo hiểm vi mô" in Phụ lục B
5. **Revenue model**: Update insurance mention to "education only" policy
**Verification:** After cleanup, grep ALL paragraphs + tables for "bảo hiểm" — only legal disclaimer paragraph and database schema field (type column) should remain.

### P88: Installment Tier Restructuring (Mis-selling Prevention)
**Problem:** "Trả góp" in Conditional tier for 23-25 tuổi with FHS ≥ 70 — but a 23-year-old 3 months into first job can still default on installments. CRO will flag mis-selling risk.
**Fix:**
1. **Conditional tier**: Downgrade to "BNPL hạn mức nhỏ (≤ 2 triệu)" with stricter conditions: FHS ≥ 75 (not 70) + work tenure ≥ 12 tháng (not just age)
2. **Restricted tier**: Add "Trả góp, BNPL (> 2 triệu)" alongside existing "vay tiêu dùng, tín dụng không bảo đảm"
3. **Restricted conditions**: "Trả góp chỉ expose khi: thu nhập ≥ 8tr + work tenure ≥ 12 tháng + FHS ≥ 75"
4. **Suitability Engine narrative**: Update "trả góp/BNPL" references to "BNPL hạn mức nhỏ (≤ 2 triệu) kèm cảnh báo DTI. Trả góp lớn chỉ hiện khi work tenure ≥ 12 tháng"
**Key insight:** Age alone (23-25) is NOT sufficient proxy for financial stability. Work tenure = better predictor of repayment capacity.

### P89: New Banking Product Enabled by AI Layer
**Problem:** BTC đề tài requires "ứng dụng AI để tạo ra 1 sản phẩm dịch vụ thành(市)ng MỚI" but proposal positions FinMATE as a "layer" on existing banking — BGK may ask "vậy đâu là sản phẩm thành(市)ng mới?"
**Fix:** Add a specific banking product that FinMATE enables: "VCB Campus Wellness Account" — tài khoản sinh viên zero-fee, tích hợp FHS-aware credit limit notification (cảnh báo khi chi tiêu vượt ngưỡng an toàn), linked với FinMATE dashboard. Place this in:
1. Product database section (4.4) — explain it as a FinMATE-enabled product
2. Revenue model (6.4) — add as separate revenue stream from VCB campus wellness program
3. Conclusion — mention as concrete deliverable
**Positioning:** This makes FinMATE not just a "layer" but an enabler of a NEW banking product → directly answers BTC requirement.

### P90: ARPU Separation by Revenue Source
**Problem:** Proposal uses "ARPU blended 548K/năm" without showing how it's calculated. Investment Director will flag: "blended ARPU assumes 100% conversion across all revenue streams — unrealistic."
**Fix:** Break ARPU into explicit sources with conversion rates:
- Premium: 228K-348K/năm/user (19K-29K/tháng × 12, conversion 3-5%)
- Affiliate Safe Product: 100K-300K/sản phẩm (conversion 5-8%, cite benchmark e.g., GroMo Ấn Độ 7%)
- Data Insight: theo hợp đồng B2B (ước tính 50-100tr/năm/đối tác)
- Weighted: Premium 60% + Affiliate 30% + Data 10% = blended ARPU
**Key insight:** Show the MATH behind blended ARPU. Investors/judges trust numbers they can verify.

### P91: Survey Disclaimer for Small Samples
**Problem:** Citing "78% of 32 sinh viên phỏng vấn" as evidence — n=32 from 2 schools (UEH + Hoa Sen) is not representative of 3-4 million Gen Z. Rigorous reviewers will call this out.
**Fix:** Add inline disclaimer: "đây là khảo sát pilot, team cam kết mở rộng ≥300 SV qua Google Form trước Vòng 2 để đảm bảo tính đại diện". This:
1. Acknowledges the limitation honestly
2. Shows awareness of statistical rigor
3. Commits to improvement with specific number (≥300) and method (Google Form)
4. Sets expectation for V2 upgrade
**Pattern:** When citing small-sample qualitative data in proposals, ALWAYS add: sample size + schools + "pilot" label + commitment to expand.

### P92: 5-Fix Batch Pattern for Proposal Upgrades
**Problem:** External evaluation identifies 5-10 specific fixes across different sections. Making them one-by-one in separate scripts risks index drift and inconsistent state.
**Fix:** Batch ALL fixes into ONE Python script that:
1. Reads document ONCE
2. Applies all fixes in order: insurance cleanup → tier restructuring → new product insertion → ARPU update → disclaimer addition
3. Saves ONCE
4. Verifies ALL changes in one pass
**Order matters:** Do structural changes (tier restructuring) before content changes (text replacement) to avoid index issues. Always verify table cells separately from paragraphs.

### P93: Multi-Round External Evaluation Loop
**Problem:** External evaluation (from mentor/judge/AI panel) provides detailed rubric with specific scores. Agent doesn't know how to systematically parse and fix.
**Fix:** Follow this loop:
1. **Parse evaluation** → extract: criterion → current score → target → specific fix needed
2. **Categorize** → HIGH (loss >2đ), MED (1-2đ), LOW (cosmetic)
3. **Batch fix** → ONE script applies ALL HIGH fixes, verify, then MED, then LOW
4. **Re-verify** → run deterministic checker + content scan
5. **Deep review** → read full text as judge would, find issues checker misses
6. **Present** → before/after score comparison
7. **Loop** → repeat until no more improvements possible

### P94: Financial Snapshot vs Financial Passport Naming
**Problem:** "Financial Passport" can be confused with "credit score" or "financial credential" by regulators. Vietnamese banking regulators may flag this.
**Fix:** Use "Financial Snapshot" (or "hộ chiếu tài chính" as informal nickname). Always add disclaimer: "Đây KHÔNG phải điểm tín dụng chính thức — FinMATE là công cụ giáo dục tài chính."

### P95: Sampling Method Documentation
**Problem:** Proposal cites "khảo sát 32 SV" without explaining methodology → judges question representativeness.
**Fix:** Always document: sample size + schools + demographics + method + limitation + commitment. Example: "phỏng vấn sâu 32 SV (UEH: 18, Hoa Sen: 14, đa ngành, đa giới tính). Phương pháp: snowball + in-class survey. N=32 chưa đủ đại diện — team cam kết khảo sát ≥300 SV qua Google Form trước Vòng 2."

### P96: Competitor Pricing Benchmark for Premium
**Problem:** Premium 19-29K/tháng with no market comparison → judges ask "SV có trả tiền không?"
**Fix:** Add benchmark: "Hiboo Premium 39K/tháng — 4% conversion SV 2024. Money Lover Pro 35K/tháng. FinMATE rẻ hơn ~30% vì target SV price-sensitive."

### P97: ARPU Blended vs Real Conversion Separation
**Problem:** SOM uses ARPU blended (548K) assuming 100% conversion → SOM off by 10x.
**Fix:** Show explicit math: "ARPU thực = Premium 5% × 348K + Affiliate 15% × 100K = 17.4K + 15K = 32.4K (Conservative)." Verify SOM = users × active_rate × ARPU_real.

### P98: Orchestrator-Worker Naming (Not "5 Multi-Agent")
**Problem:** "5 Multi-Agent" + "Orchestrator" = 6 components. Head of AI asks "đếm lại mấy agent?"
**Fix:** Call it "kiến trúc Orchestrator-Worker: 1 Orchestrator điều phối 5 Worker agents."

### P99: Sponsor Name Only in Comparison Tables
**Problem:** Sponsor name (Techcombank, VPBank) appears in product lists, revenue tables alongside main sponsor → conflict of interest.
**Fix:** Sponsor competitors only in comparison tables (where expected). Revenue/product sections: "ưu tiên sản phẩm VCB; multi-bank chỉ là kịch bản dự phòng."

### P100: Insurance Compliance Cleanup Cycle
**Problem:** "bảo hiểm vi mô" appears in Safe Products, revenue, AND disclaimer → legal contradiction.
**Fix:** Systematic cleanup: (1) Remove from Safe tier table, (2) Replace in body with "tiết kiệm tự động", (3) Legal disclaimer: "KHÔNG giới thiệu bảo hiểm trong MVP — education only", (4) Update system prompt appendix, (5) Update revenue model. Verify: grep ALL paragraphs + tables for "bảo hiểm" after cleanup.


## Examples

```bash
# Trigger: skill_view(name='hackathon-proposal-docx')
# Category: productivity
# Follow numbered steps, verify after each major step
```

## Cross-References
- docx-safe-edit (helper functions for safe .docx editing — load BEFORE any python-docx work)

- hackathon-competition-prep
- exam-answer-creation
- cr-sync

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

# Verify: skill loaded successfully if this section appears.
