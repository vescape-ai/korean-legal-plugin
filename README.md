# 한국 법률 리서치·사내법무

대한민국 법령, 판례, 행정규칙, 자치법규를 법제처 공개 MCP로 찾아 법률 메모와 사내법무 초안을 쓰는 Cursor / Grok Bot 플러그인이다. 작은 회사 사내법무와 한국 사용자용이다.

나오는 문서는 모두 변호사 검토용 초안이다. 근로에 관한 초안은 노무사 검토용 초안이기도 하다. 법률 자문이 아니다.

## 하는 일

- 회사 형태, 회사 사실, 빈 계약 플레이북, 인용 형식을 물어 업무 프로필로 남긴다. 관할은 대한민국이다. 플레이북이 비어 있으면 회사 입장이 없다.
- 질문을 법제처에서 찾아, 도구가 돌려준 원문과 출처가 붙은 메모 초안을 쓴다.
- 초안의 법령 조문과 판례 인용이 법제처 자료와 맞는지 표시하고, 확인하지 못한 인용을 남긴다.
- 프로필에 적힌 법령의 시행 예정 개정을 확인한다.
- 이사회와 주주총회 의사록, 서면결의, 법인 등기 일정, 계약, 비밀유지계약, 개인정보 처리위탁, 채용, 해고, 근로자성, 개인정보 영향평가 초안을 쓴다.

## 스킬

| 스킬 | 쓸 때 |
|---|---|
| `cold-start-interview` | 프로필과 빈 플레이북을 처음 만들 때 |
| `research-memo` | 법제처 원문이 붙은 메모 초안 |
| `verify-citations` | 초안의 조문·판례 인용을 대조할 때 |
| `upcoming-changes` | 프로필 법령의 시행 예정 개정 |
| `board-minutes` | 이사회·주주총회 의사록 초안 |
| `written-consent` | 서면결의 초안 |
| `entity-compliance` | 법인 등기·정기 의무 체크리스트 |
| `contract-review` | 용역·이용 계약을 플레이북과 대조할 때 |
| `nda-review` | 비밀유지계약 |
| `hiring-review` | 채용·근로계약 초안 |
| `termination-review` | 해고 예고·서면 통지·부당해고 검토 |
| `worker-classification` | 근로자성 검토 |
| `dpa-review` | 개인정보 처리위탁 계약 |
| `pia-generation` | 개인정보 영향평가 초안 |

## 설치

Cursor 또는 Grok Bot에서 이 GitHub 저장소를 플러그인으로 추가한다.

`https://github.com/vescape-ai/korean-legal-plugin`

팀 관리자는 팀 대시보드에서 이 저장소를 팀 플러그인으로 추가한다. Cursor는 Dashboard의 Plugins & MCPs에서 저장소 주소로 가져온다.

비밀 키는 없다. 법제처 MCP 주소는 `https://www.law.go.kr/lawmcp`이고, 전송 방식은 `streamable-http`이다. 2026-12-02에 인증 없이 initialize와 tools/list가 응답했다.

설치한 뒤 에이전트를 새로 시작한다. 이미 켜져 있던 세션은 시작 시점의 플러그인을 유지한다.

### Claude Code

```text
/plugin marketplace add vescape-ai/korean-legal-plugin
/plugin install korean-legal@korean-legal-plugin
```

```bash
claude plugin marketplace add vescape-ai/korean-legal-plugin
claude plugin install korean-legal@korean-legal-plugin
```

### Codex CLI

```bash
codex plugin marketplace add vescape-ai/korean-legal-plugin
codex plugin add korean-legal@korean-legal-plugin
```

Codex CLI 안에서 `/plugins`로 설치할 수도 있으며, 설치 후 새 세션을 시작한다. 루트 `mcp.json`(`streamable-http`, 인증 없음)이 그대로 동작해 스킬과 법제처 MCP 모두 추가 설정 없이 쓸 수 있다.

## 크레딧

원작 Anthropic PBC, fork Vescape. Apache-2.0.

원본: github.com/anthropics/claude-for-legal (Apache-2.0 © 2026 Anthropic PBC)
