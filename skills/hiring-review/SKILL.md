---
name: hiring-review
description: >
  한국 회사의 채용 제안, 근로계약, 경업금지 문안을 검토 초안으로 볼 때
  사용한다. 근로조건과 경업에 관한 조문과 판례는 법제처에서 받은 뒤에만
  인용한다. 채용을 확정할 때는 쓰지 않는다.
---

> **수정 고지 (Apache-2.0 §4(b)).** Vescape가 2026-12-02에 이 파일을 고쳤다. Anthropic PBC 원작 `employment-legal/skills/hiring-review`를 한국 채용 검토로 다시 썼고, 원문을 붙여 넣지 않았다. 고치지 않은 원본은 `upstream/claude-for-legal/employment-legal/skills/hiring-review/SKILL.md` (https://github.com/anthropics/claude-for-legal/commit/4a6c651889c97cc9140580363c73e0eb17379c2b). Apache-2.0 © 2026 Anthropic PBC.

# 채용 검토 초안

머리말:

> 변호사 또는 노무사 검토 전 초안이다. 채용 확정이나 교부본으로 쓰지 않는다.

관할은 대한민국이다. `legal-profile.md`에서 회사명, 취업규칙 위치, 경업금지, 근로자 수를 읽는다. 제안서나 계약 초안이 없으면 받는다.

## 사실

직무, 일하는 장소, 기간의 정함, 수습이라고 적은 기간, 보수, 계약서 제목을 사용자가 준 문서에서만 뽑는다. 문서에 없으면 `[확인 필요]`.

계약서 제목이 용역이나 위임이면 `worker-classification`의 사실 질문을 먼저 하고, 근로계약이라고 단정하지 않는다.

## 문서와 내규

취업규칙 파일이 있으면 제안서와 다른 문장만 나란히 인용한다. 파일이 없으면 취업규칙과 맞다고 쓰지 않는다.

`경업금지` 칸에 사용자 문장이 있으면 제안서의 경업 조항과 비교한다. 칸이 비어 있으면 `[플레이북 없음]`이다. 그 조항이 유효한지는 `law-go-kr`에서 `search_precedent`로 찾고 `get_precedent` 원문이 있을 때만 인용한다. 원문 없이 유효 또는 무효라고 쓰지 않는다.

근로조건의 서면 명시를 다루면 `search_law_name`으로 근로기준법을 찾고 `search_articles_in_law`의 `query`에 `근로조건`을 넣어 조를 고른 뒤 `get_article` 원문을 인용한다. 조를 받기 전에 빠진 항목 목록을 법정 필수 항목이라고 쓰지 않는다. 도구가 비면 `[확인 필요]`.

초안 끝에 사용자가 고쳐야 할 문장과, 확인하지 못한 항목 개수를 적는다.
