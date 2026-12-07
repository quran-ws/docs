<div align="center">

<img src=".github/banner.svg" alt="Quran.ws Guidelines — Guidelines, Draft" width="820">

**How Quran.ws builds software that handles the Qurʾān: naming, the text, versioning and corrections, engineering, and repositories. Every rule is one sentence, an example, and the check that catches a violation.**

<a href="content/en/naming.md"><img alt="Read the guidelines" src="https://img.shields.io/badge/Read_the_guidelines-15705D?style=for-the-badge&labelColor=102F29"></a>
<a href="content/en/reference/dictionary.md"><img alt="Documentation" src="https://img.shields.io/badge/Documentation-102F29?style=for-the-badge&labelColor=102F29"></a>

</div>

Use it when you are naming a table, storing Qurʾānic text, releasing a dataset or deciding what a dependant may rely on, and want the answer Quran.ws has already settled, with the check that enforces it. Written in Arabic and English from one source, so the two cannot drift apart.

> كيف يبني Quran.ws برمجيات تتعامل مع القرآن: التسمية، والنص القرآني، والإصدارات والتصحيحات، والهندسة، والمستودعات. نصوغ كل قاعدة في جملة واحدة ونرفق بها مثالًا وفحصًا يكشف مخالفتها.
>
> استخدمها عندما تسمّي جدولًا، أو تخزّن نصًا قرآنيًا، أو تنشر إصدارًا من البيانات، أو تقرّر ما يعتمد عليه من يستخدم مشروعك، وتريد الجواب الذي استقرّ عليه Quran.ws مع الفحص الذي يضمنه. الأدلة مكتوبة بالعربية والإنجليزية من مصدر واحد حتى تبقى النسختان متوافقتين.

| | |
|---|---|
| **Guidelines** | 5 pages · Arabic and English |
| **Reference** | the dictionary, 180 concepts and 755 spellings · 7 registries · the standard · the decision record |
| **Status** | Proposed. Nothing is adopted yet |
| **Licence** | CC BY 4.0 (prose) · MIT (code, schemas and machine-readable data) · the Qurʾānic text itself is covered by neither |

> [!IMPORTANT]
> Nothing is adopted yet. Build against a page only once it is marked `adopted`. These are opinions, not rulings and not official standards: what concerns the Qurʾānic text itself is reviewed by qualified scholars, and what concerns engineering is one defensible choice among several.

```sh
# the terminology audit: reads your repository, reports every name the standard
# would have written differently, renames nothing
python3 skills/quranic-terminology/scripts/audit_terminology.py src --strict
```

## What is in here

| | |
|---|---|
| `content/pages/` | the source of the five guideline pages: one rule file each, both languages; `content/en/` and `content/ar/` are rendered from it |
| `content/` | the rendered pages, the prose pages (licensing, the standard, the decision record) and `glossary.json` |
| `standards/terminology/` | the machine-readable terminology: concepts, spellings, registries and their schema |
| `skills/quranic-terminology/` | the audit above, and the same thing as a Claude Code plugin: `/plugin marketplace add quran-ws/docs` |
| `examples/` | samples in canonical names: a database schema, an API, data, a migration and tests |
| `surveys/` | real codebases measured against the standard. Findings, not rules |
| `tools/` | derive, check, generate: `python3 tools/build.py` |
| `tests/` | the gates that must stay green |
| `.github/ISSUE_TEMPLATE/` | three forms: propose a term, propose a guideline, suggest an edit. A rule or a term changes through an issue; a typo goes straight to a PR. [CONTRIBUTING.md](CONTRIBUTING.md) has the detail |

Issues and pull requests are welcome here. Everything that is not about *changing* this repository is on the site.
