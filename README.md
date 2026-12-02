# 한국 법률 리서치

대한민국 법령, 판례, 행정규칙, 자치법규를 법제처 공개 MCP로 찾아 사내 법률 메모 초안을 쓰는 Cursor / Grok Bot 플러그인이다. 작은 회사 사내법무와 한국 사용자용이다.

나오는 문서는 모두 변호사 검토용 초안이다. 법률 자문이 아니다.

## 하는 일

- 회사 형태, 주로 보는 업무, 인용 형식을 짧게 물어 업무 프로필로 남긴다. 관할은 대한민국이다.
- 질문을 법제처에서 찾아, 도구가 돌려준 원문과 출처가 붙은 메모 초안을 쓴다.
- 초안의 법령 조문과 판례 인용이 법제처 자료와 맞는지 표시하고, 확인하지 못한 인용을 남긴다.
- 프로필에 적힌 법령의 시행 예정 개정을 확인한다.

## 설치

Cursor 또는 Grok Bot에서 이 GitHub 저장소를 플러그인으로 추가한다.

`https://github.com/vescape-ai/korean-legal-plugin`

팀 관리자는 팀 대시보드에서 이 저장소를 팀 플러그인으로 추가한다. Cursor는 Dashboard의 Plugins & MCPs에서 저장소 주소로 가져온다.

비밀 키는 없다. 법제처 MCP 주소는 `https://www.law.go.kr/lawmcp`이고, 전송 방식은 `streamable-http`이다. 2026-12-02에 인증 없이 initialize와 tools/list가 응답했다.

설치한 뒤 에이전트를 새로 시작한다. 이미 켜져 있던 세션은 시작 시점의 플러그인을 유지한다.

## 크레딧

원작 Anthropic PBC, fork Vescape. Apache-2.0.

원본: github.com/anthropics/claude-for-legal (Apache-2.0 © 2026 Anthropic PBC)
