# CLAUDE.md — optimizer-cc

> AI agent/skill prompt 자동 최적화 시스템.
> 이 파일을 읽고 작업 시작할 것.

## 프로젝트 개요

**optimizer-cc**는 Claude Code의 에이전트/스킬 프롬프트(.md)를 자동 개선하는 2-Layer 시스템이다.

- `/auto-improve`: Layer 1 — binary assertions 기반 구조 검증 루프
- `/auto-refine`: Layer 2 — 레퍼런스 기반 품질 고도화 루프
- 두 커맨드 모두 **Generator-Evaluator 분리** 원칙을 따른다

**GitHub:** https://github.com/m2nh0926/optimizer-cc (Public)

## 파일 구조

```
optimizer-cc/
├── CLAUDE.md                          이 파일
├── README.md                          사용자 문서
├── LICENSE
├── .claude/
│   ├── agents/
│   │   ├── prompt-tuner.md            Generator (수정만)
│   │   └── prompt-evaluator.md        Evaluator (채점만)
│   └── commands/
│       ├── auto-improve.md            /auto-improve 커맨드
│       └── auto-refine.md             /auto-refine 커맨드
├── docs/
│   └── architecture.md                전체 설계 문서
├── eval/
│   ├── schema.json                    eval.json 스키마
│   └── examples/                      eval.json 예시
└── examples/
    └── example-skill/                 테스트용 예시 스킬
```

## 핵심 원칙

1. **Generator-Evaluator 분리**: 수정하는 에이전트와 채점하는 에이전트는 항상 별개
2. **Atomic change**: 한 번에 하나의 변경만
3. **Regression 방지**: 기존 통과 항목을 깨뜨리지 않는다
4. **eval.json / refs 불변**: 루프 중 테스트 기준/레퍼런스 수정 금지
5. **improve-log.md 항상 최신**: 모든 iteration 기록

## 코딩 규칙

- 주석: 한국어
- 변수/함수명: 영어
- eval.json 스키마는 `eval/schema.json` 참조
- 에이전트 프롬프트는 영어로 작성 (글로벌 배포용)
- 커맨드 설명(description)은 영어
- 설계 문서(docs/)는 영어

## 로드맵

### Phase 1: Core (현재)
- [x] /auto-improve — 구조 검증 루프
- [x] /auto-refine — 레퍼런스 기반 품질 루프
- [x] prompt-tuner, prompt-evaluator 에이전트
- [x] eval.json 스키마 + 예시

### Phase 2: Creators
- [ ] /skill-create — 스킬 생성 + auto-improve + auto-refine 파이프라인
- [ ] /agent-create — 에이전트 생성 + auto-improve + auto-refine 파이프라인
- [ ] 기존 스킬/에이전트 유사도 탐색 → 자동 레퍼런스 매칭

### Phase 3: Ecosystem
- [ ] 레퍼런스 자동 적립 (세션 중 좋은 출력물 → refs/ 저장)
- [ ] 선순환 구조 검증 및 고도화
