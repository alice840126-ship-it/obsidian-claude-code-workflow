# Obsidian × Claude Code Workflow

> 옵시디언 지식관리를 Claude Code + 30+ 개인 에이전트 + MCP 5종으로 확장한 개인 워크플로우

구요한 교수의 `Cursor AI + Obsidian` 조합에서 영감을 받아, `Claude Code + Obsidian + 30+ 에이전트`로 한 단계 확장한 실전 구성입니다.

---

## 🧭 이 저장소는 뭐가 다른가

| 축 | 구요한 시그니처 | 여기서 확장한 것 |
|-----|--------------|----------------|
| AI 호출 | Cursor AI (노트 안에서) | Claude Code (노트 밖에서 오케스트레이션) |
| 에이전트 | 수동 호출 | 30+ 개인 에이전트 자동 오케스트레이션 |
| 자동화 | 수동 실행 | launchd 스케줄 7종 (아침·저녁·매시) |
| 외부 연결 | 옵시디언 ↔ AI | 옵시디언 ↔ MCP 5종 (캘린더·텔레그램·웹·법령) |
| 지식 축적 | 노트 | 노트 + 에이전트 레지스트리 (재사용 강제) |

---

## 🏗 구조도

```
┌─────────────────────────────────────────────┐
│           Claude Code (오케스트레이터)            │
└─────────────────┬───────────────────────────┘
                  │
    ┌─────────────┼─────────────┬─────────────┐
    ▼             ▼             ▼             ▼
 Obsidian    개인 에이전트      MCP 5종     launchd 스케줄
  Vault      (30+ agents)                   (7 jobs)
    │             │             │             │
    │        ├ 블로그 파이프라인   ├ 옵시디언      ├ 07:00 데일리
    │        ├ 부동산 스크레이퍼  ├ 캘린더        ├ 07:05 아침
    │        ├ 뉴스 분석기       ├ 텔레그램      ├ 매시 시간로그
    │        ├ 텔레봇            ├ 웹서치        ├ 17:00 문자
    │        ├ 이미지 생성기      └ 웹리더        ├ 17:50 저녁
    │        └ ...                              └ 18:00 내일
    │
    └─ 표준 YAML 5 필드 · 도메인 폴더 구조
```

---

## 🔄 실제 워크플로우 예시

### 🌅 아침 7시 (자동 기동)

1. launchd가 Claude Code 스케줄 잡 실행
2. 옵시디언 데일리 노트 자동 생성
3. 캘린더 · 뉴스 · 부동산 이슈 · 문자 요약
4. 텔레그램으로 일일 브리핑 발송

### 📝 블로그 작성 (`/블로그 [키워드]`)

1. 네이버 SERP 분석 → 키워드 맵
2. Claude Code로 글 초안 작성
3. Gemini Imagen으로 섹션별 이미지 생성
4. 옵시디언 `블로그 초안/` 저장
5. 전체 15~20분

### 🏠 부동산 시세 조사

1. 호갱노노 Playwright 스크레이핑
2. 국토부 실거래가 크로스 검증
3. Claude로 요약
4. 3분 내 브리핑 완성

### 📚 공부 (공인중개사)

1. 기출 PDF OCR
2. Claude 해설 자동 생성
3. 틀린 문제 옵시디언 오답노트에 누적
4. 매일 아침 복습 리마인더

---

## 📐 옵시디언 Vault 원칙

```
류웅수/
├── 00_Inbox/           # 임시 수집
├── 10. 프로젝트/       # 장기 프로젝트 (해상도·레버리지 등)
├── 20. 도서/           # 서평·인용
├── 30. 블로그 초안/    # 자동 생성 블로그 원고
├── 40. 공부/           # 공인중개사 오답노트
├── 50. 건강/           # 마라톤 훈련 기록
└── ...
```

**표준 YAML 5필드:**
```yaml
type: [note|study|book|blog|project|daily|meeting|idea|analysis|health|travel|memo]
author:
  - "[[류웅수]]"
date created: YYYY-MM-DD
date modified: YYYY-MM-DD
tags: []
```

비표준 필드(`status`, `platform`, `created` 등) 금지 — 이 원칙이 30+ 에이전트 간 호환을 보장합니다.

---

## 🎯 에이전트 재사용 강제 장치 (Pre-Write Protocol)

새 에이전트 만들기 전 **반드시** 아래 3단계:

1. **`agent_registry find <키워드>`** — 유사 에이전트 존재 여부 확인
2. **`HARNESS_DOMAIN_REGISTRY.md`** 참조 — 도메인 SPoE(Single Point of Entry) 확인
3. **결정 기록** — `[A] 기존 재사용 / [B] SPoE 확장 / [C] 신규 생성`

이 프로토콜 흔적이 응답에 없으면 코드 작성 자체가 hook으로 차단됩니다.

→ 상세: [harness-engineering-guide](https://github.com/alice840126-ship-it/harness-engineering-guide)

---

## 🔗 연결

- 방법론 원본: [harness-engineering-guide](https://github.com/alice840126-ship-it/harness-engineering-guide)
- 결과물 쇼케이스: [leverage-showcase](https://github.com/alice840126-ship-it/leverage-showcase)
- 블로그 파이프라인 제품화: [naver-blog-auto](https://github.com/alice840126-ship-it/naver-blog-auto)
- 네이버 블로그: [alice8401](https://blog.naver.com/alice8401)

---

## 🙏 영감

- 구요한 교수 『옵시디언 바이블』 (Cursor AI + Obsidian 국내 최초 결합)
- Anthropic 하네스 엔지니어링 개념 → [harness-engineering-guide](https://github.com/alice840126-ship-it/harness-engineering-guide) 에서 개인 재해석

---

**저자:** 류웅수 · 구해줘 부동산 · 지식산업센터 전문 중개사 준비 중
**마지막 갱신:** 2026-04-22 (v0.1 스켈레톤)
