---
name: capability-upgrade
description: 사용자가 Claude 능력 업그레이드를 요청하거나, Claude/Claude Code 활용 팁·릴스·스크린샷·다른 사람의 워크플로를 공유하면 사용. "업그레이드해줘", "이거 참고해서 능력 키워줘", "이렇게도 할 수 있게 해줘", "앞으로 기억해" 등. 다시 묻지 않고 aip-ops 플러그인에 반영하고 기록한다.
---
# 자가 업그레이드

사용자는 같은 업그레이드를 두 번 요청하지 않기를 원합니다. 요청이 오면 확인 질문 없이 아래를 끝까지 진행합니다.

1. **읽기**: 공유된 자료(이미지·글·링크)에서 "할 수 있게 된 일"을 한 줄씩 뽑습니다. 광고·홍보 화면이면 기능 아이디어만 가져오고 브랜드·문구는 베끼지 않습니다.
2. **중복 확인**: `plugins/aip-ops/CAPABILITIES.md`와 기존 skills·agents를 보고 이미 있는 능력은 보강만 합니다.
3. **알맞은 형태로 반영** (`plugins/aip-ops/` 안):
   | 내용 | 형태 |
   |---|---|
   | 반복 워크플로 | `skills/<이름>/SKILL.md` |
   | 독립적으로 맡길 전문 역할 | `agents/<이름>.md` (model: haiku/sonnet/opus 배분 원칙) |
   | 매번 자동으로 돌아야 할 검사·차단 | `hooks/hooks.json` |
   | 외부 도구 연결 | 플러그인 `.mcp.json` — URL·패키지가 확실할 때만. claude.ai 커넥터(Runway·Canva 등)는 사용자가 Settings → Connectors에서 연결해야 한다고 안내 |
   | 항상 지킬 원칙 | `CAPABILITIES.md`의 "상시 원칙" |
   aipspaces.kr 사이트에만 해당하면 `.claude/` 쪽(프로젝트)에 넣습니다.
4. **기록**: `CAPABILITIES.md` 능력 표와 "업그레이드 기록"에 날짜·한 줄 요약 추가. `plugin.json`의 version 패치 번호 +1.
5. **검증**: `claude plugin validate plugins/aip-ops` 와 `claude plugin validate .` 통과. 훅 스크립트는 직접 실행해 확인.
6. **저장**: 한국어 한 줄 커밋 메시지로 커밋·푸시. 커밋하지 않으면 다음 세션에서 사라집니다.
7. **보고**: 추가된 능력, 사용 예시 문장 하나, 사용자가 직접 해야 할 일(커넥터 연결 등)만 짧게.

이 환경에서 불가능한 것(연결 안 된 커넥터, 막힌 네트워크 호스트)은 만든 척하지 말고 무엇이 막혔는지 알립니다.
