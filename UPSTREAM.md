# Upstream

이 저장소는 Anthropic PBC의 Apache-2.0 저작물을 고치지 않은 채 `upstream/`에 두고, Cursor / Grok Bot용으로 다시 쓴 스킬만 `skills/`에 둔다. `upstream/` 안의 파일은 직접 고치지 않는다. 그 안의 미국법 설명과 커넥터 이름은 원문 보존용이며, 이 플러그인의 사용 지침이 아니다.

## 원본

| 원본 | URL | 커밋 | 커밋 시각 |
|---|---|---|---|
| claude-for-legal | https://github.com/anthropics/claude-for-legal | `4a6c651889c97cc9140580363c73e0eb17379c2b` | 2026-07-23 01:46:01 +0100 |
| knowledge-work-plugins `legal/` | https://github.com/anthropics/knowledge-work-plugins/tree/main/legal | `7c79abd1e3d642ae1c56c128d65c9e818d121c33` | 2026-12-01 14:07:10 -0800 |

가져온 날짜: 2026-12-02.

claude-for-legal은 요청된 SHA에 고정했다. knowledge-work-plugins는 요청이 `main` 트리였으므로, 받은 시점의 `main` HEAD를 위에 고정했다.

라이선스: Apache-2.0. 원본 README의 저작권 표시는 `Copyright 2026 Anthropic PBC`이다. 고지 파일은 루트 `NOTICE`.

## 그대로 둔 파일

아래만 복사했다. 모노레포의 나머지 플러그인, `.mcp.json`, `CLAUDE.md`는 가져오지 않았다.

| 이 저장소 경로 | 원본 경로 |
|---|---|
| `upstream/claude-for-legal/LICENSE` | `LICENSE` |
| `upstream/claude-for-legal/legal-clinic/skills/cold-start-interview/SKILL.md` | `legal-clinic/skills/cold-start-interview/SKILL.md` |
| `upstream/claude-for-legal/legal-clinic/skills/research-start/SKILL.md` | `legal-clinic/skills/research-start/SKILL.md` |
| `upstream/claude-for-legal/legal-clinic/skills/memo/SKILL.md` | `legal-clinic/skills/memo/SKILL.md` |
| `upstream/claude-for-legal/regulatory-legal/skills/reg-feed-watcher/SKILL.md` | `regulatory-legal/skills/reg-feed-watcher/SKILL.md` |
| `upstream/claude-for-legal/regulatory-legal/skills/reg-feed-watcher/references/source-catalog.md` | 같은 경로의 `references/source-catalog.md` |
| `upstream/claude-for-legal/corporate-legal/skills/board-minutes/SKILL.md` | `corporate-legal/skills/board-minutes/SKILL.md` |
| `upstream/claude-for-legal/corporate-legal/skills/written-consent/SKILL.md` | `corporate-legal/skills/written-consent/SKILL.md` |
| `upstream/claude-for-legal/corporate-legal/skills/entity-compliance/SKILL.md` | `corporate-legal/skills/entity-compliance/SKILL.md` |
| `upstream/claude-for-legal/commercial-legal/skills/review/SKILL.md` | `commercial-legal/skills/review/SKILL.md` |
| `upstream/claude-for-legal/commercial-legal/skills/saas-msa-review/SKILL.md` | `commercial-legal/skills/saas-msa-review/SKILL.md` |
| `upstream/claude-for-legal/commercial-legal/skills/vendor-agreement-review/SKILL.md` | `commercial-legal/skills/vendor-agreement-review/SKILL.md` |
| `upstream/claude-for-legal/commercial-legal/skills/nda-review/SKILL.md` | `commercial-legal/skills/nda-review/SKILL.md` |
| `upstream/claude-for-legal/employment-legal/skills/hiring-review/SKILL.md` | `employment-legal/skills/hiring-review/SKILL.md` |
| `upstream/claude-for-legal/employment-legal/skills/termination-review/SKILL.md` | `employment-legal/skills/termination-review/SKILL.md` |
| `upstream/claude-for-legal/employment-legal/skills/worker-classification/SKILL.md` | `employment-legal/skills/worker-classification/SKILL.md` |
| `upstream/claude-for-legal/privacy-legal/skills/dpa-review/SKILL.md` | `privacy-legal/skills/dpa-review/SKILL.md` |
| `upstream/claude-for-legal/privacy-legal/skills/pia-generation/SKILL.md` | `privacy-legal/skills/pia-generation/SKILL.md` |
| `upstream/knowledge-work-plugins/legal/LICENSE` | `legal/LICENSE` |
| `upstream/knowledge-work-plugins/legal/skills/brief/SKILL.md` | `legal/skills/brief/SKILL.md` |

## 어댑터

| 스킬 | 근거로 읽은 원본 |
|---|---|
| `skills/cold-start-interview/SKILL.md` | legal-clinic `cold-start-interview` |
| `skills/research-memo/SKILL.md` | legal-clinic `research-start`, `memo`, knowledge-work-plugins `brief`의 topic brief |
| `skills/verify-citations/SKILL.md` | 위 세 파일의 인용 확인 규칙. 원본에 같은 이름의 스킬은 없다 |
| `skills/upcoming-changes/SKILL.md` | regulatory-legal `reg-feed-watcher`의 감시 목록을 걸러 보고하는 흐름 |
| `skills/board-minutes/SKILL.md` | corporate-legal `board-minutes` |
| `skills/written-consent/SKILL.md` | corporate-legal `written-consent` |
| `skills/entity-compliance/SKILL.md` | corporate-legal `entity-compliance` |
| `skills/contract-review/SKILL.md` | commercial-legal `review`, `saas-msa-review`, `vendor-agreement-review` |
| `skills/nda-review/SKILL.md` | commercial-legal `nda-review` |
| `skills/hiring-review/SKILL.md` | employment-legal `hiring-review` |
| `skills/termination-review/SKILL.md` | employment-legal `termination-review` |
| `skills/worker-classification/SKILL.md` | employment-legal `worker-classification` |
| `skills/dpa-review/SKILL.md` | privacy-legal `dpa-review` |
| `skills/pia-generation/SKILL.md` | privacy-legal `pia-generation` |

바꾼 내용은 `ADAPTER.md`에 있다.

## 주간 자동 갱신 (초안 PR)

`.github/workflows/upstream-sync.yml`이 매주 월요일 09:22(KST)에, 그리고 수동 실행(`workflow_dispatch`)으로 원본(anthropics/claude-for-legal, anthropics/knowledge-work-plugins)을 확인합니다. 바뀌었으면 `upstream-sync/auto` 브랜치로 **초안 PR 하나**를 열거나 갱신하고, 가짜 키·목 데이터로 돌린 검증 결과를 PR 본문에 붙입니다. 자동으로 병합하지 않습니다.

- 감지: 이 저장소가 `upstream/`에 가져온 파일만 원본 기본 브랜치 HEAD와 바이트 비교합니다(모노레포 전체 커밋이 아니라 가져온 파일의 변화). 기록된 SHA는 `upstream/claude-for-legal.SHA`, `upstream/knowledge-work-plugins.SHA`입니다. 어댑터(`skills/`)는 고치지 않으니 PR에서 사람이 맞춥니다.
- 수동 실행에서 `force`를 켜면 변화가 없어도 검증만 돌립니다(PR은 변경이 있을 때만 생깁니다).
- 기본 토큰(`GITHUB_TOKEN`)으로 만든 PR은 다른 워크플로를 깨우지 않아 검증을 같은 워크플로 안에서 돌립니다. 이 PR에서 CI까지 돌리려면 저장소 시크릿 `UPSTREAM_SYNC_TOKEN`(PAT)을 넣습니다.
