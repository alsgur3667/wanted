# Career Navi

Career Navi는 이력서에서 확인한 역량을 채용공고의 요구 역량과 비교해 커리어 경로를 보여 준다. 개인은 추천 경로 3개와 부족한 역량을 확인하고, 기업은 같은 매칭 자료에서 요구 역량을 충족하는 가상 지원자를 찾는다. 원티드 AI Championship 2026 출품작이다.

[공개 데모](https://wantedai-teal.vercel.app) · [시작하기](#시작하기) · [추천 방식](#추천-방식) · [데이터](#데이터) · [검증](#검증)

## 시작하기

Node.js와 npm이 필요하다. 데이터 검증 전체를 돌릴 때는 uv와 Python 3.11 이상도 사용한다.

```powershell
npm.cmd ci
Copy-Item .env.example .env.local
npm.cmd run dev
```

`http://localhost:3000`에서 개인 또는 기업 화면을 연다. 데모용 로그인 정보는 서비스 화면에서 확인한다. 개발 환경은 예시 설정의 `mock` 모드로 API 키 없이 확인할 수 있다.

| 화면 | 입력 | 결과 |
|---|---|---|
| 개인 | 경험을 적거나 PDF·DOCX·TXT 이력서에서 뽑은 내용을 확인한 뒤 분석을 누른다. | 역량 묶음, 추천 경로 3개, 부족한 역량, 시작 단계. 근거가 충분하면 다른 직군의 후보도 보여 준다. |
| 기업 | 공고 요구 사항을 직접 작성하거나 AI가 만든 초안을 검토한다. | 요구 역량별 근거를 붙인 가상 인재 추천과 기존 지원자 목록. |

실제 분석 모델을 쓰려면 `.env.local`의 `LLM_PROVIDER`를 `gemini` 또는 `anthropic`으로 바꾼다. `GEMINI_API_KEY`, `ANTHROPIC_API_KEY` 중 선택한 제공자의 키를 설정한다. 모델명은 `GEMINI_MODEL` 또는 `ANTHROPIC_MODEL`로 바꿀 수 있다. 일일 호출 상한 `DAILY_CALL_LIMIT`과 `POSTING_DRAFT_DAILY_LIMIT`는 서버 프로세스별로 센다.

## 추천 방식

1. [resume-file.ts](lib/resume-file.ts)가 브라우저 안에서 이력서 파일의 텍스트를 뽑는다.
2. 분석을 누르면 [분석 API](app/api/analyze/route.ts)가 텍스트를 받는다. [llm.ts](lib/llm.ts)가 고른 모델이 역량과 원문 근거를 뽑고, 추출 코드는 원문과 일치하는 근거를 검증한다.
3. [skill-index.ts](lib/skill-index.ts)와 [scoring.ts](lib/scoring.ts)가 필수·우대 역량의 커버율과 강점 반영 비율을 계산한다. 여기에 경력 적합도와 현재 직무 일치 보너스를 반영해 추천 순위를 정한다.
4. 기업용 [employer-index.ts](lib/employer-index.ts)는 공고의 요구 역량으로 후보를 찾는다. [공고 초안 API](app/api/employer/posting-draft/route.ts)는 문구를 생성하고 [posting-draft.ts](lib/posting-draft.ts)에서 계약과 표시 규칙을 확인한다.

앱은 Next.js 16, React 19, TypeScript, Tailwind CSS v4를 사용한다. 화면과 API는 [app](app/), 공통 계산과 입출력 검증은 [lib](lib/), 수집·가공 도구는 [scripts](scripts/)에서 찾는다.

## 데이터

| 직무 | 역량 | 직무–역량 매핑 | 분석 공고 |
|---:|---:|---:|---:|
| 24 | 294 | 1,505 | 1,435 |

직무·역량·매핑 수는 `npm run validate:data`가 표시하는 앱 데이터 기준이다. 해외 공개 공고에서 직무별로 해당 역량이 나온 비율을 센다. [데이터 계약](docs/DATA_SPEC.md)에서 공고 집계와 수동 보강을 구분한다. 표본은 개발 직군이 73%로 가장 많아 국내 공고나 총무·인사·재무 같은 사무 직군을 충분히 설명하기 어렵다. [수집 방법과 표본 한계](docs/DATA_COLLECTION.md)

회사 18개, 공고 48개, 지원자 72명, 지원 이력 288건은 화면 시연용 가상 데이터다. 공고 초안이나 전형 단계 변경은 현재 화면에서만 유지된다. 이력서 파일 자체는 브라우저에 남고, 실제 제공자를 선택한 경우 분석 버튼을 누르면 추출한 텍스트를 해당 제공자에게 보낸다. 앱 서버와 DB에 이력서나 분석 결과를 저장하지 않는다. [기업 화면 데이터 계약](docs/COMPANY_DATA.md) · [현재 기능 명세](docs/FUNCTIONAL_SPEC.md)

## 검증

```powershell
npm run verify
npm run eval:resumes
```

`verify`는 ESLint, Vitest, Python 수집 도구 테스트, 데이터 계약 검사, 프로덕션 빌드를 실행한다. `eval:resumes`는 API 키 없이 자가 작성 이력서 12건을 확인한다. 2026-09-11 기준 기록에서 채점 가능한 11건 중 11건의 1위 직무와 12건의 연차가 기대값과 일치했다. 기준선과 사례, 적용 범위는 [이력서 평가 기록](docs/RESUME_EVAL.md)에 있다.

## 기획과 남은 일

[서비스 기획](docs/SERVICE_PLAN.md) · [시연 순서](docs/FUNCTIONAL_SPEC_BRIEF.md) · [AI 활용 보고서](docs/AI_USAGE_REPORT.md) · [검증 근거](docs/AI_USAGE_EVIDENCE.md) · [초기 실행계획](docs/PLAN.md)

이력서 일괄 분석, 원티드 데이터 연동, 추천 결과를 활용한 재학습은 [로드맵](docs/ROADMAP.md)에 있다. [알려진 문제](docs/OPEN_PROBLEMS.md)에서 현재 제약과 미해결 사례를 확인한다.
