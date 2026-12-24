# Ethan Kim (김정훈)

Engineer in Korea (UTC+9). I build measurement software and ML systems, and I usually end up doing the whole thing: collecting the data, the model, the server and the screens.

Open to remote work in backend, ML platform or customer-facing engineering.

## Recent work

**DeepSpec Auto** · Soulphos, 2023–2026

A CPU diagnostic for Windows. Readings for the same CPU used to change from one run to the next. I rebuilt the measurement (fixed workload, one physical core at a time, real clock readings) and the full test went from 9.0 to 4.6 minutes, with core-to-core spread down from 9.35% to 2.6%. Those numbers are from a single desktop PC. Later I took the engine to Linux and Arm.

C++, Python

**Drive failure prediction** · DexOn, 2025–2026

Predicts drive failure and remaining life. I wrote the collection agent, the ingest server, the models and the alerting, trained on about 327,000 public drive records, and took it through a test at an outside lab, where it met all 3 project targets.

The part I always mention: AUC is 0.976 on drives the model has not seen, but 0.756 on dates after training. The second is closer to real use. An ensemble did not beat plain XGBoost either.

Python, XGBoost, LSTM, FastAPI, TimescaleDB

**MAO Studio** · personal, since Sep 2026

A desktop app for running Claude Code, Codex and similar tools on subscriptions I already pay for. It has two hard rules. A run that would be billed to a paid API does not start, and a document marked as private is only read by a model on my PC. The rules and the structure are mine. A lot of the code was written with AI coding tools. The repository is private for now.

Python, FastAPI, Tauri 2, React, SQLite

## Public code

Most of the above sits in company or private repositories. What you can read here:

- [openusage-windows](https://github.com/JungHoon0814/openusage-windows), my Windows fork of an open-source usage meter for AI subscriptions
- [nonotion](https://github.com/JungHoon0814/nonotion), a notes tool with Next.js, Prisma and PostgreSQL
- [DearJ](https://github.com/JungHoon0814/DearJ), [Far-Away-Home](https://github.com/JungHoon0814/Far-Away-Home) and [Bookpale](https://github.com/JungHoon0814/Bookpale), team projects from 2023, left as they were

## 한국어

한국에서 일하는 엔지니어입니다. 측정 소프트웨어와 머신러닝 시스템을 만들고, 보통 데이터 수집부터 모델, 서버, 화면까지 직접 합니다.

- **DeepSpec Auto** (솔포스, 2023–2026): CPU 진단 프로그램의 측정 방식을 다시 만들었습니다. 전체 측정이 9.0분에서 4.6분으로, 코어별 편차가 9.35%에서 2.6%로 줄었습니다. PC 한 대에서 잰 값입니다.
- **저장장치 고장 예측** (덱스온, 2025–2026): 수집 에이전트, 서버, 모델, 경보를 만들었고 외부 시험기관 시험에서 목표 3개를 모두 채웠습니다. AUC는 처음 보는 드라이브에서 0.976, 학습 이후 시점에서 0.756입니다.
- **MAO Studio** (개인, 2026.09–): 구독 중인 AI 코딩 도구를 한 화면에서 쓰는 데스크톱 앱입니다. 규칙과 구조는 제가 정했고 코드는 AI 코딩 도구로 많이 썼습니다.

원격으로 일할 자리를 찾고 있습니다.
