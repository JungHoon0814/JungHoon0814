# Ethan Kim (김정훈)

**Full-stack and machine learning engineer · Korea, UTC+9**

Before I write the code, I work out who will use it, where it has to run and what it will cost.
For three years I have built CPU diagnostic software and a drive failure prediction system, from data collection to models, servers and screens.

## What I check when building a product

| | |
|---|---|
| **Who uses it** | A 9-minute test is hard to use on site. I cut a CPU diagnostic's test to 4.6 minutes and split it into quick and precise modes. |
| **Whether the number holds** | My failure model scores AUC 0.976 on unseen drives and 0.756 on dates after training. Real use looks like the second, so I show both. |
| **Where it runs** | Closed networks, PCs with antivirus running, Windows, Linux and Arm. I plan for these before the first screen exists. |
| **Cost and upkeep** | My own AI tool stops a run before it can be billed to a paid API. I also write the plans, reports and handover documents that keep a product alive. |

## Work

### DeepSpec Auto · Soulphos, 2023–2026 · development team lead
A Windows program that diagnoses CPU performance. The same CPU gave different readings from run to run, so I redesigned the measurement: a fixed amount of work, pinned to each physical core, timed against the real clock.

- Full test time: **9.0 → 4.6 min**
- Spread between cores (CV): **9.35% → 2.6%** (one desktop PC)
- Also runs on Linux and Arm, checked on a 32-core server and Jetson boards

`C++` `Python` `Windows` `Linux`

### Drive failure prediction · DexOn, 2025–2026 · head of the lead company, hands-on development
Companies find out a drive is failing when it fails. I built and connected a collection agent, an ingest server, XGBoost and LSTM models and alerts, and took the system through a test by an outside lab.

- Trained on about **327,000** public drive records
- **3 of 3** project targets met in the outside lab test
- **32 days** of collection without a break on 11 drives, 0.015% errors
- AUC **0.976** on unseen drives, **0.756** on dates after training. An ensemble did not beat XGBoost on its own.

`XGBoost` `LSTM` `FastAPI` `TimescaleDB` `Zabbix` `Grafana`

### MAO Studio · personal project, since Sep 2026
A desktop app that runs AI coding tools such as Claude Code and Codex on the subscriptions I already have. It follows two rules: a run that would be billed to a paid API is stopped before it starts, and a document that must not leave the PC is read by a model on the PC. I decided the rules and the structure, and much of the code was written with AI coding tools.

`Python` `FastAPI` `Tauri 2` `React` `SQLite`

## Code you can read here

Most of my recent work lives in company or private repositories. These are public:

- [openusage-windows](https://github.com/JungHoon0814/openusage-windows): my Windows fork of an open-source usage meter for AI subscriptions, with added services and fixes to the limit calculation
- [nonotion](https://github.com/JungHoon0814/nonotion): a collaborative notes tool built with Next.js, Prisma and PostgreSQL
- [DearJ](https://github.com/JungHoon0814/DearJ), [Far-Away-Home](https://github.com/JungHoon0814/Far-Away-Home), [Bookpale](https://github.com/JungHoon0814/Bookpale): team projects from 2023, kept as they were

## Working with me

I am looking for a remote role in backend, ML platform or customer-facing engineering. I work from Korea (UTC+9), which is the same working day as Japan, and my morning overlaps the afternoon on the US West Coast.

---

<details>
<summary>한국어</summary>

**풀스택·머신러닝 엔지니어 · 한국, UTC+9**

코드를 짜기 전에, 누가 어디서 얼마를 들여 쓸지부터 따져 봅니다. 3년 동안 CPU 진단 소프트웨어와 저장장치 고장 예측 시스템을 데이터 수집부터 모델, 서버, 화면까지 만들었습니다.

**제품을 만들 때 따지는 네 가지**

- **누가 쓰는가:** 검사가 9분 걸리면 현장에서 쓰기 어렵습니다. CPU 진단의 측정 시간을 4.6분으로 줄이고 빠른 검사와 정밀 검사를 나눴습니다.
- **숫자가 버티는가:** 고장 예측 모델은 처음 보는 드라이브에서 AUC 0.976, 학습 이후 시점에서 0.756입니다. 실제 운영은 뒤쪽에 가까워서 두 값을 함께 밝힙니다.
- **어디서 돌아가는가:** 인터넷이 막힌 사내망, 백신이 도는 PC, Windows와 Linux와 Arm. 첫 화면을 만들기 전에 먼저 따집니다.
- **돈과 운영:** 직접 쓰는 AI 도구는 유료 API로 청구될 실행을 시작하기 전에 막습니다. 제품이 계속 돌아가게 하는 계획서, 보고서, 인수인계 문서도 직접 씁니다.

**작업**

- **DeepSpec Auto** (솔포스, 2023–2026, 개발팀장): 측정 방식을 다시 설계해 전체 측정 시간을 9.0분에서 4.6분으로, 코어별 편차를 9.35%에서 2.6%로 줄였습니다 (데스크톱 PC 한 대 기준).
- **저장장치 고장 예측** (덱스온, 2025–2026, 주관기관 대표·개발 실무): 수집 에이전트부터 서버, 모델, 경보까지 만들고 연결했습니다. 외부 시험기관 시험에서 과제 목표 3개를 모두 충족했습니다.
- **MAO Studio** (개인 프로젝트, 2026.09–): 구독 중인 AI 코딩 도구를 한 화면에서 쓰는 데스크톱 앱입니다. 규칙과 구조는 직접 정했고, 코드의 상당 부분은 AI 코딩 도구로 작성했습니다.

원격으로 일할 백엔드, ML 플랫폼, 고객 대면 엔지니어링 자리를 찾고 있습니다.

</details>
