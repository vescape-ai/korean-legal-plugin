# 어댑터

`skills/`는 원문을 번역하거나 붙여 넣지 않고, 한국 사내법무(관할 대한민국)와 공개 법제처 MCP에 맞게 다시 썼다. 원본은 `upstream/`에 그대로 있다.

공통으로 뺀 것:

- Cowork, Artifacts, Claude for Word, 슬래시 명령, `/plugin install`, `~/.claude/...`, `${CLAUDE_PLUGIN_ROOT}`
- 미국 주법, 로스쿨 클리닉, 학생 실무, Westlaw, CourtListener와 유료 커넥터
- 원본 `.mcp.json`에 있던 Ironclad, DocuSign, Definely, TopCounsel, iManage, Everlaw, Descrybe, Trellis, Solve, Aurora, Courtroom5, CoCounsel, Box, Egnyte, Atlassian, Asana, Linear
- 미국 연방관보, RSS, `references/source-catalog.md`의 사료 목록. 그 파일은 `upstream/`에만 있다

Slack과 Google Drive는 사용자가 이미 연결했고 그 자료를 보겠다고 한 경우에만 `research-memo`가 언급한다. `mcp.json`에는 넣지 않는다.

법제처 도구 이름은 2026-12-02에 `https://www.law.go.kr/lawmcp`의 `tools/list`로 확인한 이름만 적었다. 목록에 없는 도구는 만들지 않는다.

## cold-start-interview

원본은 로스쿨 클리닉 지도교수가 감독 방식, 윤리 전제, Clio와 문서 저장소를 설정하고 `~/.claude/plugins/config/.../CLAUDE.md`에 쓰는 긴 면접이다.

바꿈:

- 질문을 회사 형태, 회사명, 주로 보는 업무, 사용자가 이미 말한 법령명, 인용 형식까지로 줄였다.
- 관할은 대한민국(KR)으로 고정해 프로필에 적는다.
- 프로필에 「모든 출력은 변호사 검토용 초안이다」를 항상 넣는다.
- 저장 위치는 사용자 워크스페이스 또는 봇 파일이다. 기본으로 제안하는 파일명은 `legal-profile.md`이고, 확인 전에 덮어쓰지 않는다.
- 「들 주식회사」는 독자 예시로만 적고, 프로필 기본값으로 넣지 않는다.

## research-memo

원본 `research-start`는 검증되지 않은 검색 로드맵만 준다. `memo`는 IRAC 뼈대만 남기고 분석란을 비운다. `brief`의 topic brief는 연결된 메일, 채팅, CLM을 모아 주제 브리프를 만든다.

바꿈:

- 셋을 하나의 메모 초안 흐름으로 합쳤다. 질문을 받고, 법제처에서 법령, 판례, 필요하면 자치법규를 찾고, `get_article`과 `get_precedent`로 받은 원문만 인용한다.
- 사내 담당자가 읽는 초안이므로 분석 문단을 쓸 수 있다. 문장마다 출처 태그가 있거나 `[확인 필요]`가 있다.
- 목록 검색의 발췌는 인용이 아니다.
- 2026-12-02 `tools/list` 24개 안에 행정규칙 본문 검색 도구는 없었다. 행정규칙은 `get_law_hierarchy`가 법령에 연결해 준 이름만 적고, 본문이 없으면 `[확인 필요]`로 둔다.
- 도구가 비거나 실패하면 기억으로 조문을 채우지 않는다.
- topic brief의 「연결된 내부 자료가 없으면 그 공백을 밝힌다」는 점만 남겼다.

## verify-citations

원본에 이 이름의 스킬은 없다. `research-start`, `memo`, `brief`가 인용을 출처에 대조하기 전에는 쓰지 말라고 한 부분을, 법제처 `verify_citations`에 맞게 다시 썼다.

확인한 도구 계약:

- `verify_citations`의 인자는 `text` 하나다.
- 2026-12-02에 `text`로 `민법 제1조`를 보내자 응답 키는 `검증`과 `요약`이었다. `검증` 항목에는 `인용`, `실존`, `법령명_확인`, `조문제목`, `시행일자`, `원문`, `출처`가 있었다.
- 도구 설명은 조 단위 대조이고, 항·호·목과 판례는 이 도구가 보지 않는다고 한다. 항·호는 `get_article`, 판례는 `search_precedent`와 `get_precedent`로 따로 본다.
- 응답에 없는 상태 이름은 지어내지 않는다. 삭제, 숫자 불일치, 확인 불가는 응답 문장에 그 말이 있을 때만 그대로 적는다.

## upcoming-changes

원본 `reg-feed-watcher`는 미국 규제 피드와 중요도 등급으로 새 항목을 거른다.

바꿈:

- 피드를 가져오지 않는다. 프로필에 사용자가 적어 둔 법령명마다 `get_upcoming_changes`를 호출한다.
- 프로필에 법령명이 없으면 법령을 추측해 돌리지 않고, 어떤 법령을 볼지 묻는다.
- 시행 예정은 아직 시행 중인 조문이 아니다. 구문과 신문은 도구가 준 문장만 옮긴다.
- 결과를 채팅에 짧게 보여 주고, 파일을 원하면 워크스페이스에만 쓴다.

## plugin.json의 displayName

Agent Plugins 1.0.0 `plugin.schema.json`은 추가 필드를 거절하고, `author`는 객체다. 표시 이름 `한국 법률 리서치 (Anthropic claude-for-legal fork)`는 `extensions["com.cursor.plugin"].displayName`에 두었다. 저작자 문자열은 `author.name`에 두었다. 루트에 `displayName`을 두면 ajv 검증이 실패한다.
