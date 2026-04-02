# CLAUDE.md — dbskill Codebase Guide

This file helps AI assistants understand the dbskill repository structure, conventions, and development workflows.

---

## What This Project Is

**dbskill** is a collection of Claude Code skills distilling dontbesilent's business philosophy from 12,307 tweets into 4,176 structured knowledge atoms and 9 interactive diagnostic skills. It is **not** a traditional software project — there is no build pipeline, no test runner, and no compiled artifacts. The "code" is Markdown skill definitions.

**License**: CC BY-NC 4.0 — free for personal/non-commercial use; attribution required for public derivatives; commercial use requires separate authorization.

---

## Repository Structure

```
dbskill/
├── skills/                    # Claude Code skill definitions
│   ├── dbs/SKILL.md           # Main router (entry point)
│   ├── dbs-diagnosis/         # Business model diagnosis
│   ├── dbs-benchmark/         # Benchmarking via 5-filter method
│   ├── dbs-content/           # Content creation diagnosis
│   ├── dbs-hook/              # Short-video opening optimization
│   ├── dbs-action/            # Execution power diagnosis (Adlerian)
│   ├── dbs-deconstruct/       # Concept deconstruction (Wittgenstein)
│   ├── chatroom-austrian/     # Austrian economics discussion room
│   └── dbskill-upgrade/       # Self-update mechanism
├── 知识库/                    # Knowledge base (Chinese)
│   ├── 原子库/                # Structured knowledge atoms (JSONL)
│   │   ├── atoms.jsonl        # Full dataset: 4,176 atoms
│   │   ├── atoms_2024Q4.jsonl # Quarterly splits (740 atoms)
│   │   ├── atoms_2025Q1.jsonl # (586 atoms)
│   │   ├── atoms_2025Q2.jsonl # (742 atoms)
│   │   ├── atoms_2025Q3.jsonl # (689 atoms)
│   │   ├── atoms_2025Q4.jsonl # (665 atoms)
│   │   ├── atoms_2026Q1.jsonl # (754 atoms)
│   │   └── README.md
│   ├── Skill知识包/           # Curated methodology docs per skill
│   │   ├── diagnosis_公理与诊断框架.md
│   │   ├── diagnosis_问题消解案例库.md
│   │   ├── benchmark_对标方法论.md
│   │   ├── benchmark_平台运营知识.md
│   │   ├── content_内容创作方法论.md
│   │   ├── content_平台特性与案例.md
│   │   ├── action_心理诊断框架.md
│   │   ├── action_信号案例库.md
│   │   ├── deconstruct_语言与概念框架.md
│   │   └── deconstruct_解构案例库.md
│   └── 高频概念词典.md        # Top-46 terminology index
├── README.md                  # User-facing documentation
├── VERSION                    # Current version (2.2)
├── LICENSE
└── .gitignore
```

### Gitignored paths (do not commit)

- `SOURCE_OF_TRUTH.md` — internal development reference
- `plans/` — planning documents
- `chatbot/` — experiments
- `社媒推广/` — social media assets
- `知识库/legacy/`, `知识库/主题索引/`, `知识库/_预处理/` — deprecated knowledge base dirs

---

## Skill Architecture

Every skill lives at `skills/<skill-name>/SKILL.md`. Each file has:
1. **YAML frontmatter** — `name`, `description`, trigger phrases
2. **Philosophy/axioms** — the theoretical foundation
3. **Phase-based workflow** — numbered phases (Phase 1 → 5)
4. **Input/output spec** — what to accept, what to produce
5. **Edge cases** — explicit handling of ambiguous inputs
6. **Inline case library** — 3 positive + 2 negative examples
7. **Skill linkage** — when to recommend other skills
8. **Language rules** — respond in user's language; follow 《中文文案排版指北》 for Chinese

### Skill Routing Map

```
/dbs (router)
  ├── /dbs-diagnosis  — "我有个商业问题"
  ├── /dbs-benchmark  — "我该模仿谁"
  ├── /dbs-content    — "这个内容怎么做"
  │       └── /dbs-hook  — "开头怎么写"
  ├── /dbs-action     — "我知道该做但做不动"
  └── /dbs-deconstruct — "这个概念是什么意思"

/chatroom-austrian  — standalone Austrian economics discussion
/dbskill-upgrade    — standalone self-update utility
```

Skills automatically recommend each other:
- `dbs-diagnosis` → `dbs-action` when psychological blockers are found
- `dbs-diagnosis` → `dbs-benchmark` when no reference model exists
- `dbs-content` → `dbs-hook` when the opening is the bottleneck
- `dbs-benchmark` → `dbs-action` when avoidance behavior is detected
- Any skill → `chatroom-austrian` when Austrian economics principles apply

---

## Knowledge Atom Schema

Each line in `atoms.jsonl` is a JSON object:

```json
{
  "id": "2024Q4_042",
  "knowledge": "提炼后的知识点",
  "original": "推文原文（≤200字）",
  "url": "https://x.com/dontbesilent/status/...",
  "date": "2024-10-01",
  "topics": ["商业模式与定价", "语言与思维"],
  "skills": ["dbs-diagnosis", "dbs-deconstruct"],
  "type": "anti-pattern",
  "confidence": "high"
}
```

**`type` values**: `principle` | `method` | `case` | `anti-pattern` | `insight` | `tool`

**`confidence` values**: `high` | `medium` | `low`

**`topics` categories** (10 total):
- 商业模式与定价
- 内容创作与平台运营
- 语言与思维
- 心理与执行力
- 经济学与原理
- 对标与竞争
- 产品与用户
- 个人成长
- 社会观察
- 其他

**Atom ID format**: `{season}_{number}` e.g. `2025Q1_042`

---

## Core Theoretical Frameworks

These frameworks underpin the skills. Understanding them helps when editing skill content:

| Framework | Used In | Key Idea |
|-----------|---------|----------|
| 6 Business Axioms | dbs-diagnosis | Commerce is objective; model determines morality; etc. |
| Problem Dissolution Funnel | dbs-diagnosis | Language → Assumptions → Logic → Facts → Information |
| 5-Filter Benchmark Method | dbs-benchmark | Profitability → Comprehensibility → Executability → Remove self → No essence debate |
| 5-Dimension Content Diagnosis | dbs-content | Text cleanliness → Cover/title → Efficiency → Knowledge gap → AI workflow |
| Adlerian Psychology (6 Signal Types A–F) | dbs-action | Signal A: goal conflict; B: shame; C: fear; D: confusion; E: resource scarcity; F: genuine obstacle |
| Wittgenstein Language Philosophy | dbs-deconstruct | Meaning = use; language games; family resemblance |
| Austrian Economics (Hayek × Mises × Menger) | chatroom-austrian | Praxeology, spontaneous order, subjective value |

---

## Development Conventions

### File naming
- Skills: `skills/dbs-<name>/SKILL.md` — kebab-case with `dbs-` prefix
- Knowledge packs: `<skill-prefix>_<description>.md` — underscore separator
- Atom files: `atoms_<year>Q<quarter>.jsonl`

### Editing skills
- Keep all phases numbered and sequential
- Always include inline case library (3 positive + 2 negative)
- Always include skill linkage section at the end
- Maintain language rules section
- Do not remove the YAML frontmatter

### Editing the knowledge base
- `atoms.jsonl` is the source of truth — seasonal files are derived splits
- IDs must be unique and follow `{season}_{3-digit-number}` format
- Keep `knowledge` field concise (single insight per atom)
- `original` field must be ≤ 200 characters

### Version management
- Bump `VERSION` file on any release
- Use semantic versioning convention: major (v2.0, v3.0) for architectural changes, minor (v2.1, v2.2) for new skills or significant additions
- Tag releases with `vX.Y` git tags

---

## Installation & Deployment

Users install via:
```bash
npx skills add dontbesilent2025/dbskill
```

Or manually:
```bash
git clone https://github.com/dontbesilent2025/dbskill.git /tmp/dbskill
cp -r /tmp/dbskill/skills/dbs* ~/.claude/skills/
rm -rf /tmp/dbskill
```

The `dbskill-upgrade` skill handles in-place upgrades with backup/restore.

---

## Git Workflow

- **Main branch**: `main` — stable releases only
- **Feature branches**: `claude/<description>` or `feat/<description>`
- **Remote**: `origin` (proxied GitHub at `http://local_proxy@127.0.0.1:38847/git/PGAO-W/dbskill`)
- **Push command**: always `git push -u origin <branch-name>`

Commit message style (from history):
- `feat: add <skill-name> skill`
- `fix: <short description>`
- `chore: <maintenance task>`
- `refactor: <description>`
- Chinese is acceptable in commit messages

---

## What NOT to Do

- Do not add build systems, package.json, or CI pipelines — this project has none intentionally
- Do not translate skill content to English unless updating bilingual sections
- Do not modify `atoms.jsonl` without updating the quarterly split files to match
- Do not add skill frontmatter triggers that conflict with existing skills
- Do not add `type` values beyond the 6 defined types
- Do not create new top-level directories without updating this document

---

## Quick Reference: All Skills

| Slash Command | Aliases | Purpose |
|---------------|---------|---------|
| `/dbs` | `/商业`, "帮我看看" | Router — entry point |
| `/dbs-diagnosis` | `/问诊` | Business model diagnosis |
| `/dbs-benchmark` | `/对标` | Benchmarking analysis |
| `/dbs-content` | `/内容诊断` | Content creation diagnosis |
| `/dbs-hook` | `/hook` | Short-video opening optimization |
| `/dbs-action` | `/action` | Execution power diagnosis |
| `/dbs-deconstruct` | `/拆概念` | Concept deconstruction |
| `/chatroom-austrian` | `/奥派` | Austrian economics discussion |
| `/dbskill-upgrade` | — | Self-update mechanism |
