<a id="readme-top"></a>

<div align="center">

# 리드마스터 Lesson Studio 에이전트 하네스

**교재를 원문 근거가 연결된 학생용·강사용 수업 패키지로 바꾸는 제품, 리드마스터 Lesson Studio의 설계 문서입니다. 이 저장소에는 아직 앱 코드가 없고, 에이전트 하네스(역할, 계약, 검수 게이트)만 있습니다.**

![Docs](https://img.shields.io/badge/status-design%20docs-lightgrey)

[English](./README.md) · **한국어**

</div>

---

> [!NOTE]
> 아직 앱 코드는 없습니다.

## 🔄 파이프라인

```mermaid
flowchart TD
  A["업로드·검증·파싱<br/>document-parser"] --> B["구조 QA"]
  B --> C{"강사<br/>structureReview"}
  C --> D["어휘·문항·해설·수업안<br/>병렬 생성<br/>lesson-builder"]
  D --> E["근거·콘텐츠 QA<br/>evidence-content-qa"]
  E --> F{"강사<br/>contentReview"}
  F --> G["학생용·교사용·정답해설<br/>렌더링<br/>renderer-export"]
  G --> H["출력 QA → 불변 version"]
```

[AGENTS.md](./AGENTS.md)의 핵심 규칙:

- `sourceRefs`가 없는 생성 항목은 다음 단계로 넘기지 않습니다.
- `structureReview`와 `contentReview`를 모두 통과한 version만 조판합니다.
- 강사 승인과 공개·배포 결정을 AI가 대신하지 않습니다.

## 📚 문서

| 경로 | 내용 |
|---|---|
| [docs/harness/manifest.md](./docs/harness/manifest.md) | 시작점: 목표, 트리거, 아키텍처, 단계, 불변식 |
| `docs/harness/agents/` | 역할 카드: orchestrator, document-parser, lesson-builder, evidence-content-qa, renderer-export |
| `docs/harness/contracts/` | handoff packet, canonical document, review gates, export manifest |
| [docs/harness/runs/](./docs/harness/runs/README.md) | 실행 기록과 기록해도 되는 항목, 안 되는 항목 |
| `docs/superpowers/specs/` | 하네스 설계 스펙 |
| `tasks/` | 계획, 승인된 스펙, 교훈 기록 |

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
