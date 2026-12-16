# Legal Judgment Wiki

`아이디어 시안 · Idea prototype`

계약·자문·회의에서 내린 판단을 모아, 판단·계약·부서별로 보고 AI로 검색합니다.

Collects the calls made in contracts, legal advice and meetings, and lets you browse them by decision, contract or department, with AI search.

- **데모 · Demo:** https://wikitree-three.vercel.app
- **만든 도구 · Built with:** React, Vite
- **다른 시안 · More prototypes:** [zerosong0613-design](https://github.com/zerosong0613-design)

## 왜 만들었나 · Why

계약·자문·회의에서 내린 판단이 문서 더미 속에 흩어지고, 누가 언제 왜 그렇게 정했는지가 남지 않습니다. 판단 하나하나를 저작자와 이력이 붙은 기록으로 쌓아 두고 여러 기준으로 다시 꺼내 보려고 만들었습니다.

Calls made in contracts, legal advice and meetings get lost in piles of documents, and nobody records who decided what, when or why. This keeps each call as a record with its author and history, so it can be pulled up again from several angles.

## 화면 · Screens

- **판단 찾기:** 왼쪽 목차에서 판단을 고르고 가운데 페이지에서 바로 고치며, [역사]로 편집 이력을 봅니다 · Pick a call from the left index, edit it in place in the middle page, and open [역사] for its edit history.
- **목차 (판단별 · 계약서별 · 부서별 · 원천별):** 같은 판단 목록을 기준만 바꿔 다시 묶어 봅니다 · Regroups the same list of calls by decision, contract, department or source.
- **AI 찾기:** 질문하면 저장된 판단 안에서 답하고 근거가 된 판단과 저작자를 보여 줍니다 · Ask a question and get an answer drawn only from saved calls, with the source calls and their authors.
- **지식 넣기:** 새 판단을 쓰고 분류를 고르며, AI에게 분류 초안을 제안받을 수 있습니다 · Write a new call and pick its categories, with an optional AI suggestion for them.
- **카테고리 설정:** 판단·원천·의뢰부서 세 가지 분류 목록을 정하고 기본 목록을 불러옵니다 · Set the three category lists (decision, source, requesting department), starting from a preset if you like.
- **…더보기 (계약 마이닝):** 표준안과 서명된 계약 여러 건을 붙여 넣으면 AI가 판단 후보를 한꺼번에 뽑습니다 · Paste a standard form and several signed contracts and the AI drafts candidate calls in bulk.
- **⚙ 설정:** Anthropic API 키와 내 이름(저작자)을 넣습니다 · Enter your Anthropic API key and your name as author.

## 써 보는 순서 · How it works

1. ⚙ 설정에서 API 키와 내 이름을 넣고, 카테고리 설정에서 분류 목록을 정합니다 · Enter your API key and name in ⚙ 설정, then set the category lists in 카테고리 설정.
2. 지식 넣기로 판단을 하나씩 쓰거나, …더보기의 계약 마이닝으로 여러 건을 한꺼번에 넣습니다 · Add calls one by one in 지식 넣기, or in bulk with 계약 마이닝 under …더보기.
3. 목차 기준을 바꿔 가며 찾아보고, AI 찾기로 묻고, md 저장으로 한 장짜리 문서를 내려받습니다 · Browse with different index groupings, ask in AI 찾기, and download everything as one Markdown file with md 저장.

## 시안 범위 · Prototype scope

- **되는 것 · Works:** 판단·분류·API 키·이름은 브라우저 localStorage에 저장되고, AI 찾기·분류 제안·계약 마이닝은 브라우저에서 Claude API를 직접 부르며, md 저장으로 사람용 위키와 기계용 JSON을 한 파일로 내보냅니다 · Calls, categories, the API key and your name are saved in browser localStorage; AI search, category suggestions and contract mining call the Claude API straight from the browser; md 저장 exports a readable wiki plus machine-readable JSON in one file.
- **예시·미완성 · Sample or not built:** 처음에는 판단이 하나도 없고(분류 기본 목록만 있음), AI 기능은 본인 Anthropic API 키가 있어야 하며, …더보기의 검토 추출 4단계·검토 렌즈·인터뷰 채굴 탭은 아직 비활성입니다 · Starts with no calls (only preset category lists), AI features need your own Anthropic API key, and the 검토 추출 4단계, 검토 렌즈 and 인터뷰 채굴 tabs under …더보기 are disabled placeholders.

설계 메모와 작업지시서는 [`docs/`](docs/)에, 프로젝트 계획은 [`CLAUDE.md`](CLAUDE.md)에 있습니다.

Design notes and work orders are in [`docs/`](docs/). The project plan is in [`CLAUDE.md`](CLAUDE.md).
