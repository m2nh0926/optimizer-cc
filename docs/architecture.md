# Architecture — optimizer-cc

> AI agent/skill prompt를 자동으로 개선하는 2-Layer 시스템.
> Anthropic의 [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)에서 영감.

---

## Core Idea

AI 에이전트/스킬의 프롬프트(.md)를 두 단계로 자동 개선한다:

1. **autoimprove** — 구조 검증 (binary assertions)
2. **autorefine** — 레퍼런스 기반 품질 고도화 (rubric + few-shot anchors)

두 단계 모두 **Generator-Evaluator 분리** 원칙을 따른다.

---

## Why Generator-Evaluator Separation?

Claude는 자기 작업을 평가할 때 긍정 편향이 심하다:
- 문제를 발견해도 "괜찮다"고 넘긴다
- 표면적 테스트만 하고 엣지 케이스를 탐사하지 않는다

이를 해결하기 위해 **수정하는 에이전트**(Generator)와 **평가하는 에이전트**(Evaluator)를 분리한다.
Evaluator는 Generator가 무엇을 수정했는지 모른 채, 결과물만 보고 판단한다.

---

## System Map

```
        ┌─ skill-creator ─┐      ┌─ agent-creator ─┐
        │  스킬 설계/생성   │      │  에이전트 설계/생성│
        └───────┬──────────┘      └───────┬──────────┘
                │                          │
                ▼                          ▼
        ┌──────────────────────────────────────┐
        │         /auto-improve (구조 검증)        │
        │  • Generator-Evaluator 분리            │
        │  • eval.json binary assertions         │
        │  • 대상 무관 (스킬, 에이전트, 아무 .md)  │
        └───────────────┬──────────────────────┘
                        ▼
        ┌──────────────────────────────────────┐
        │         /auto-refine (품질 고도화)       │
        │  • Generator-Evaluator 분리            │
        │  • refs/ 레퍼런스 기반 rubric 자동 생성  │
        │  • 기존 잘 된 스킬/에이전트가 레퍼런스    │
        └──────────────────────────────────────┘
```

---

## Layer 1: /auto-improve

### What It Does

대상 .md 파일의 **텍스트를 직접 검사**하여 구조적 완성도를 개선한다.

- 필수 섹션 존재 여부
- 지시 구체성 (모호한 표현 vs 구체적 지시)
- 금지 사항 명시
- 예시/코드블록 충분성
- 논리적 일관성

### How It Works

```
1. 대상 .md 읽기 + eval.json 로드 (없으면 자동 생성)
2. prompt-evaluator: 각 assertion을 참/거짓 판정 → 초기 점수
3. Loop:
   a. prompt-tuner: 가장 영향력 큰 실패 assertion 분석 → atomic 수정 (1개)
   b. prompt-evaluator: 재채점 (수정 내역 모름, 결과만 판단)
   c. 점수 개선 → git commit / 아니면 → git rollback
   d. 3회 연속 rollback → 전략 피벗
4. 종료: threshold 도달 또는 max_loops
```

### eval.json Format (Layer 1)

```json
{
  "target_name": "example-skill",
  "target_path": "SKILL.md",
  "target_type": "skill",
  "layer1": {
    "pass_threshold": 90,
    "tests": [
      {
        "id": "struct-01",
        "description": "필수 섹션 구조",
        "assertions": [
          "## Workflow 섹션이 존재한다",
          "## Rules 섹션에 Do NOT 항목이 1개 이상 있다",
          "frontmatter에 name, description 필드가 있다"
        ]
      }
    ]
  }
}
```

### Pivot Strategy

```
같은 assertion에서 3회 연속 rollback:
  → 현재 전략(표현 변경) 포기
  → 다른 전략(구조 변경, 섹션 재설계 등)으로 피벗

전체 5회 연속 rollback:
  → plateau 판정, 루프 종료
  → improve-log에 "사용자 피드백 필요" 기록
```

---

## Layer 2: /auto-refine

### What It Does

**레퍼런스 파일들에서 품질 패턴을 추출**하여 rubric을 자동 생성하고, 대상 .md의 품질을 레퍼런스 수준으로 끌어올린다.

### Key Difference from Layer 1

| | Layer 1 (autoimprove) | Layer 2 (autorefine) |
|---|---|---|
| 기준 | eval.json (사전 정의) | refs/ (레퍼런스 파일) |
| 평가 방식 | binary assertions | rubric + few-shot anchors |
| 질문 | "구조가 맞는가?" | "레퍼런스만큼 좋은가?" |
| rubric 출처 | 수동 | **레퍼런스에서 자동 추출** |

### Reference Types

레퍼런스는 **아무 형태**의 파일이 가능하다:

- 과거 좋았던 에이전트/스킬 출력물
- 잘 만들어진 다른 에이전트/스킬의 .md 파일
- 사용자가 직접 쓴 품질 예시
- "이렇게 하지 마라" 안티패턴
- 외부 스타일 가이드

### How It Works

```
1. 대상 .md 읽기 + refs/ 내 모든 파일 읽기
2. prompt-evaluator: 레퍼런스 분석 → rubric 자동 생성
   - 공통 품질 패턴 추출
   - few-shot 앵커 생성 (low/mid/high 예시)
   - rubric.json으로 저장
3. prompt-evaluator: 현재 대상을 rubric 기준으로 채점
4. Loop:
   a. prompt-tuner: rubric 최저 차원 분석 → atomic 수정
   b. prompt-evaluator: 재채점
   c. 개선 → commit / 아니면 → rollback
5. 종료: threshold 도달 또는 max_loops
```

### Rubric Auto-Generation

레퍼런스 3개가 주어지면:

```
good-weekly-analysis.md에서:
→ "다차원 교차 분석이 있음"
→ "마진에 미치는 영향까지 연결"
→ 차원 추출: insight_depth, business_context

tone-reference.md에서:
→ "기초 설명 없이 바로 논점 진입"
→ "반론 + 근거 제시"
→ 차원 추출: tone_calibration

anti-patterns.md에서:
→ "교과서적 표현 금지"
→ 차원 추출: negative_constraints
```

생성된 rubric.json:

```json
{
  "generated_from": ["good-weekly-analysis.md", "tone-reference.md", "anti-patterns.md"],
  "dimensions": [
    {
      "name": "insight_depth",
      "weight": 3,
      "anchors": {
        "low": "표면적 진단. 'X가 하락했으니 Y를 바꿔보세요' 수준",
        "mid": "패턴 식별 + 방향 제시",
        "high": "다차원 분석 + 근본 원인 추론 + 실행 가능한 대안"
      }
    },
    {
      "name": "tone_calibration",
      "weight": 2,
      "anchors": {
        "low": "기초 설명 포함 또는 일방적 보고",
        "mid": "기초 설명 없으나 논의 톤이 아님",
        "high": "동료 수준 토론. 논점 중심, 반론 포함"
      }
    }
  ]
}
```

---

## Pipeline: Skill/Agent Creation

### Flow

```
/skill-creator "광고 크리에이티브 분석 스킬 만들어줘"

Phase 1: 설계
  • 요구사항 분석
  • 비슷한 기존 스킬 탐색 (레퍼런스 후보)
  • eval.json 초안 동시 설계

Phase 2: 초안 생성
  • SKILL.md 작성
  • eval.json 확정

Phase 3: /auto-improve (구조 검증)
  • eval.json assertions 기반 루프
  • 90%+ 도달까지

Phase 4: /auto-refine (품질 고도화) [선택적]
  • refs/ 있으면 실행 (비슷한 기존 스킬이 레퍼런스)
  • 없으면 스킵
```

에이전트 생성도 동일한 파이프라인:

```
/agent-creator "CS 자동응답 에이전트 만들어줘"

Phase 1: 설계 + 기존 에이전트 탐색
Phase 2: 에이전트 .md 초안 생성
Phase 3: /auto-improve
Phase 4: /auto-refine (기존 잘 된 에이전트가 레퍼런스)
```

### Reference Auto-Matching

새 스킬/에이전트 생성 시, 기존 잘 된 것들을 자동으로 레퍼런스 후보로 제안:

```
"커머스 CS 에이전트" 생성 시:

기존 에이전트 탐색:
  ├── commerce-expert.md → 도메인 유사 ← 레퍼런스 후보
  ├── ads-expert.md      → 동료 패턴 유사
  └── data-analyst.md    → 검증자 패턴

→ commerce-expert.md를 레퍼런스로 autorefine 실행
```

---

## Virtuous Cycle

```
잘 만든 스킬/에이전트 ──→ 좋은 출력물 생성
         ↑                       │
         │                       ▼
  레퍼런스로 축적          사용자: "이거 좋았어"
         ↑                       │
         │                       ▼
  autorefine 고도화 ←──── refs/에 저장
         ↑
         │
  새 스킬/에이전트 생성 시 참조
```

시간이 지날수록 레퍼런스 풀이 두꺼워지고, 새로 만드는 스킬/에이전트의 초기 품질이 올라간다.

---

## Agents

### prompt-tuner (Generator)

프롬프트 수정만 담당. 평가는 하지 않는다.

- 실패한 assertion/rubric 차원을 분석
- 가장 영향력 큰 변경 1개를 식별
- atomic 수정 실행 (Edit 도구)
- 기존 통과 항목을 깨뜨리지 않는 방향으로

### prompt-evaluator (Evaluator)

채점만 담당. 수정은 하지 않는다.

- Layer 1: binary assertion 참/거짓 판정
- Layer 2: rubric 채점 + 레퍼런스 비교
- 회의적 기본값: 긍정 편향 배제
- Generator가 무엇을 수정했는지 모른 채 결과만 판단

---

## Cost Estimates

```
                        /auto-improve      /auto-refine
                        (Layer 1)         (Layer 2)
────────────────────────────────────────────────────
초기 셋업               eval.json         refs/ 디렉토리
                        (자동생성 가능)    (사용자 적립)

rubric 생성             N/A               ~$0.20 (1회)

iteration당             ~$0.10-0.15       ~$0.20-0.30
                        (tuner+evaluator)  (tuner+evaluator
                                            +rubric 참조)

20회 기준               ~$2-3             ~$4-6
────────────────────────────────────────────────────
```

---

## Design Principles

1. **Generator-Evaluator 분리**: 자기 평가 금지. 항상 분리된 에이전트가 평가.
2. **Atomic change**: 한 번에 하나의 변경만. 여러 변경을 동시에 하지 않는다.
3. **Regression 방지**: 기존 통과 항목을 깨뜨리지 않는다.
4. **전략적 피벗**: 개선 추세면 정제, 정체면 완전히 다른 접근으로 전환.
5. **모델 발전 대응**: harness의 각 component는 "모델이 혼자 못하는 것"에 대한 가정. 모델 업그레이드 시 재검증.
6. **가장 단순한 구조에서 시작**: 필요할 때만 복잡도 증가.

---

## References

- [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Anthropic Engineering
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic Research
- [autoimprove-cc](https://github.com/VoidLight00/auto-improve-cc) — 이 프로젝트의 전신
