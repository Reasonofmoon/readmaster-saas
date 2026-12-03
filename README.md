<a id="readme-top"></a>

<div align="center">

# ReadMaster Lesson Studio — Agent Harness

**Design documents for ReadMaster Lesson Studio, a product that turns textbooks into student and teacher lesson packages with every generated item linked to its source. This repo holds the agent harness (roles, contracts, review gates), not application code yet.**

![Docs](https://img.shields.io/badge/status-design%20docs-lightgrey)

**English** · [한국어](./README.ko.md)

</div>

---

> [!NOTE]
> There is no application code here yet. The documents are written in Korean.

## 🔄 Pipeline

```mermaid
flowchart TD
  A["Upload, validate, parse<br/>document-parser"] --> B["Structure QA"]
  B --> C{"Teacher<br/>structureReview"}
  C --> D["Vocabulary, questions, explanations,<br/>lesson plans in parallel<br/>lesson-builder"]
  D --> E["Evidence & content QA<br/>evidence-content-qa"]
  E --> F{"Teacher<br/>contentReview"}
  F --> G["Render student, teacher,<br/>answer-key outputs<br/>renderer-export"]
  G --> H["Output QA → immutable version"]
```

Key rules from [AGENTS.md](./AGENTS.md):

- An item without `sourceRefs` does not move to the next step.
- Only a version that passed both `structureReview` and `contentReview` is typeset.
- The AI never makes the teacher's approval or publishing decisions.

## 📚 Documents

| Path | Contents |
|---|---|
| [docs/harness/manifest.md](./docs/harness/manifest.md) | Start here: goals, triggers, architecture, phases, invariants |
| `docs/harness/agents/` | Role cards: orchestrator, document-parser, lesson-builder, evidence-content-qa, renderer-export |
| `docs/harness/contracts/` | Handoff packet, canonical document, review gates, export manifest |
| [docs/harness/runs/](./docs/harness/runs/README.md) | Run records and what they may (and may not) contain |
| `docs/superpowers/specs/` | Harness design spec |
| `tasks/` | Plans, the approved spec and lessons learned |

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
