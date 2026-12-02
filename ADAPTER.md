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

- 1회전은 회사 형태, 회사명, 주로 보는 업무, 사용자가 이미 말한 법령명, 인용 형식이다.
- 2회전은 본점, 자본금, 주주, 임원, 이사회 여부, 근로자 수, 개인정보 처리 여부, 정관과 내규 경로, 회사가 이미 적어 둔 입장이다. 모르는 칸은 `[보류]`이다.
- 관할은 대한민국(KR)으로 고정해 프로필에 적는다.
- 프로필에 「모든 출력은 변호사 검토용 초안이다. 근로에 관한 출력은 노무사 검토용 초안이기도 하다」를 항상 넣는다.
- 계약 플레이북 칸은 비어 있는 채로 저장한다. 미국법 기본 입장을 넣지 않는다. 빈 칸은 입장이 없다는 뜻이다.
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

## board-minutes

원본은 미국 회사 이사회 의사록을 하우스 형식과 캘린더로 쓴다.

바꿈:

- 이사회와 주주총회만 다룬다. 회의 종류, 참석자, 안건은 사용자가 준 사실만 적는다.
- 소집 기간과 정족수는 사용자 정관 문장 또는 상법을 `search_articles_in_law`로 찾은 뒤 `get_article`한 원문만 쓴다.
- 기존 의사록 파일이 있으면 그 형식을 따른다. 없으면 빈 골격이다.

## written-consent

원본은 미국 서면 동의의 만장일치와 같은 날 서명을 다룬다.

바꿈:

- 이사회 서면결의와 주주 서면결의는 상법에서 조를 따로 받아 원문을 인용한 뒤에만 가능하다고 쓴다.
- 「자본금 10억 미만」은 검색 힌트다. 그 숫자가 `get_article` 원문에 있을 때만 요건으로 적는다.
- 프로필의 자본금은 사용자 사실이다. 정관 제한은 사용자가 준 정관 문장만 인용한다.
- 합병, 분할, 주식 발행, 해산, 영업양도는 같은 날 서명을 요구해도 초안으로만 둔다.

## entity-compliance

원본은 델라웨어 등기 기한을 yaml로 `~/.claude`에 추적한다.

바꿈:

- 워크스페이스 `entity-compliance.md`에 둔다. 확인 전에 쓰지 않는다.
- 시작 행은 확인할 항목 이름이다. 그 줄에 법정 기한을 미리 넣지 않는다.
- 기한은 사용자가 적은 날짜이거나, `get_article` 원문의 기간과 사용자가 말한 기산일로 계산한 날짜이다.

## contract-review

원본 `review`는 제목으로 NDA, MSA, SaaS를 나누고, `vendor-agreement-review`는 플레이북 조항을 대조하고, `saas-msa-review`는 이용 계약 덧붙임이다.

바꿈:

- 셋을 하나의 스킬로 합쳤다. 본 계약이 비밀유지이면 `nda-review`, 처리위탁 별첨이면 `dpa-review`로 넘긴다.
- 통과는 플레이북에 사용자가 적은 문장이 있고 계약과 같을 때만 쓴다. 빈 칸은 `[플레이북 없음]`이다.
- 레드라인 문장은 플레이북에 대체 문장이 있을 때만 쓴다. DocuSign과 CLM은 넣지 않는다.

## nda-review

원본은 GREEN, YELLOW, RED와 미국 기본 입장이다.

바꿈:

- 통과, 검토, 중단으로 적는다. 통과는 준거법, 재판관할, 비밀유지 기간, NDA 상호성, NDA 예외, NDA에서 받지 않을 조항이 모두 채워지고 계약이 그 문장과 같을 때만 쓴다.
- 비밀 범위를 넘는 전속, 실시 허락, 경업, 지식재산 양도가 있으면 검토로 둔다.
- 경업의 유효 여부는 `search_precedent`와 `get_precedent` 원문만 인용한다.

## hiring-review

원본은 관할별 오퍼 요건과 제한 약정을 리서치한다.

바꿈:

- 사실과 취업규칙 차이만 뽑는다. 계약서 제목이 용역이면 `worker-classification`의 사실 질문을 먼저 한다.
- 근로조건 서면 명시는 `search_articles_in_law`로 `근로조건`을 찾은 뒤 `get_article`한다. 조 번호를 미리 단정하지 않는다.
- 경업 유효 여부는 판례 원문이 있을 때만 인용한다.

## termination-review

원본은 미국 주의 최종 임금, 고지, WARN, 면책 합의를 다룬다.

바꿈:

- 사실 질문은 사용자가 말한 진정, 휴직, 내부 문제 제기, 징계 기록, 취업규칙과의 차이를 예 또는 아니오로만 적는다. 그 표지를 법적 결론으로 쓰지 않는다.
- 해고 예고와 서면 통지는 `search_law_name`으로 고른 근로기준법 행의 MST와 `ef_yd`로 `get_article` 제26조와 제27조를 받아, 돌아온 제목과 본문만 인용한다.
- 부당해고와 금품 지급 시기는 `search_articles_in_law`로 조를 찾은 뒤에만 인용한다. 금액을 계산하지 않는다.

## worker-classification

원본은 FLSA와 ABC 테스트를 관할별로 적용한다.

바꿈:

- 사실 질문만 미리 적는다. 판단 요소의 이름은 `get_precedent` 원문에 있는 말만 쓴다.
- `search_precedent`는 `full_text`를 true로 둔다. 하급심만으로 입장을 정하지 않고, `court`에 `대법원`을 넣어 다시 찾는다.
- 계약서 제목만으로 근로자가 아니라고 쓰지 않는다.

## dpa-review

원본은 처리자 방향과 GLBA, HIPAA 같은 미국 연방법 덧붙임을 본다.

바꿈:

- 위탁자와 수탁자를 먼저 가린다.
- 처리위탁, 재위탁, 안전조치, 유출 통지, 국외 이전, 파기는 `개인정보 보호법`에서 `search_articles_in_law`로 조를 찾은 뒤 `get_article` 원문만 법정 기준으로 쓴다.
- 플레이북과 사용자가 준 처리방침이 있을 때만 회사 입장과 비교한다.

## pia-generation

원본은 하우스 기준과 리서치한 법정 기준으로 PIA 필요 여부를 가른 뒤 초안 절을 쓴다.

바꿈:

- `개인정보 보호법`에서 `영향평가`를 찾아 `get_article`하고, 본문이 시행령을 가리키면 그 시행령도 받는다.
- 인원수나 민감정보 기준은 원문에 있을 때만 적는다.
- 제출본으로 표시하지 않는다.

## plugin.json의 displayName

Agent Plugins 1.0.0 `plugin.schema.json`은 추가 필드를 거절하고, `author`는 객체다. 표시 이름 `한국 법률 리서치·사내법무 (Anthropic claude-for-legal fork)`는 `extensions["com.cursor.plugin"].displayName`에 두었다. 저작자 문자열은 `author.name`에 두었다. 루트에 `displayName`을 두면 ajv 검증이 실패한다. 버전은 0.2.0이다.
