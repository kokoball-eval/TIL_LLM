# TIL — QA 엔지니어의 LLM 학습 기록

> 8년 차 게임 개발 QA 엔지니어가 **SW QA · SDET · LLM Evaluation** 포지션을 목표로 LLM을 공부하며 남기는 기록입니다.

- **현재**: KANT AI 부트캠프 Private LLM 트랙 (2026.08 ~ 2027.05)
- **배경**: 게임 개발 QA 8년 — TQA(기술·기능 검증), FQA(UX·재미 검증) 리딩
- **LinkedIn**: https://www.linkedin.com/in/kyungmin-kim-qa

---

## 저장소 구조

부트캠프 강의를 따라가며 매일 남기는 **학습 로그**와, 목표 직무에 맞춰 따로 정리하는 **주제 노트**로 나뉩니다.

| 폴더 | 내용 | 목표 직무 |
|---|---|---|
| [00-Career](00-Career/) | 취업 세션, 커리어 고민 | — |
| [10-Course-Log](10-Course-Log/) | 부트캠프 과목별 일일 TIL | 공통 |
| [20-QA-Engineering](20-QA-Engineering/) | 테스트 기초, 테스트 자동화 *(준비 중)* | SW QA · SDET |
| [30-LLM-Evaluation](30-LLM-Evaluation/) | LLM 평가 설계와 지표 *(준비 중)* | LLM Evaluation |
| [40-Projects](40-Projects/) | 부트캠프 프로젝트 기록 | 공통 |

---

## 프로젝트

| 프로젝트 | 내용 |
|---|---|
| [game-bug-triage-llm-eval](40-Projects/game-bug-triage-llm-eval/) | 게임 버그 리포트 트리아지에 쓸 로컬 LLM 비교·선정 (오픈소스 활용 프로젝트) → 회귀 게이트·테스트·CI를 갖춘 LLM 평가 체계로 고도화 중 ([저장소](https://github.com/kokoball-eval/game-bug-triage-llm-eval)) |
| [Project3-LLMOps](40-Projects/Project3-LLMOps/) | KANT 3차 팀 프로젝트: 해운 PDF 기반 RAG 질의응답 서비스와 세 검색 방식 비교. **judge(LLM 평가) 담당** — RAGAS Faithfulness·LLM-as-a-Judge 4항목 채점, 0점과 빈칸 규칙, 대표 사례 원문 대조 ([팀 저장소](https://github.com/C-Designer/kant_project_3)) |
| [Project4-FineTuning](40-Projects/Project4-FineTuning/) | KANT 4차 팀 프로젝트: FinDart 기업 공시 질의응답, Qwen3.5-9B 파인튜닝(SFT) 전후 비교. **평가·검증 쪽 작업** — 개발 문항 선정, 두 모델 같은 조건 호출, 답변 전에 정한 판정 기준으로 모델을 가린 채 원문 대조 채점 *(진행 중)* |

---

## 학습 방식

강의 하나를 다섯 단계로 소화합니다.

```
예습 → 강의 → 개념 복습 → 복습 퀴즈 → 실습
```

학습 보조 도구로 **Claude, ChatGPT, Gemini**를 함께 사용합니다.

---

## 기록 방식

- 파일명은 `YYMMDD요일_TIL.md` 형식입니다. (예: `260929화_TIL.md`)
- 강의 TIL에는 **핵심 개념**과 함께, 같은 내용을 QA·테스트 관점에서 다시 본 **QA 체크포인트**를 남깁니다.
- `20-QA-Engineering`, `30-LLM-Evaluation`에는 **직접 설명할 수 있게 된 내용만** 옮깁니다.
