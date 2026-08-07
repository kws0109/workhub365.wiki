# Architecture

## 전체 구조

```
브라우저 ──(Entra ID SSO)── Next.js App Router (Vercel)
                              ├─ Server Components / Server Actions
                              ├─ src/lib/graph/   ← app-only Graph 클라이언트 (서버 전용)
                              ├─ src/lib/*        ← 순수 비즈니스 로직 (단위 테스트 대상)
                              ├─ src/db/          ← Drizzle ORM ── Neon Postgres
                              └─ /api/assistant   ← Claude API tool use 루프
                                    └─ packages/mcp-server ← 관리 도구 MCP 서버
```

## 주요 설계 결정과 이유

### 1. 인증 2층 분리

| 층 | 용도 | 방식 |
|---|---|---|
| 사용자 SSO | 직원 로그인·역할 판별 | Auth.js + Entra ID (delegated) |
| 관리 액션 | Graph 관리 호출 | client credentials (app-only) |

**이유**: 직원 개인의 토큰으로 관리 액션을 수행하면 개인에게 과도한 Graph 권한을 부여해야 합니다. 관리 권한을 서버 전용 앱 자격 증명으로 격리하면, 사용자에게는 로그인용 최소 권한(User.Read)만 필요하고 관리 권한은 서버 밖으로 나가지 않습니다.

### 2. 승인 게이트 (human-in-the-loop)

되돌리기 어려운 액션(계정 차단, 라이선스 회수, 세션 철회, 그룹 제거, 계정 생성)은 AI 어시스턴트가 직접 실행할 수 없습니다. 도구가 `approval_required`를 반환 → DB에 요청 저장 → UI 승인 카드 → 사용자가 확인해야 실행됩니다.

**이유**: LLM의 도구 호출은 확률적입니다. 조회는 틀려도 다시 물으면 되지만, 파괴적 액션은 되돌릴 수 없습니다. "승인 없이 파괴 액션이 실행되는 코드 경로가 존재하지 않는다"를 아키텍처 불변식으로 두고 테스트로 강제합니다.

### 3. MCP 서버로 도구 분리

어시스턴트의 도구들을 Next.js 내부 함수가 아니라 독립 패키지(`packages/mcp-server`)로 구현합니다. 앱에서는 in-process로 쓰고, 외부에서는 stdio MCP 서버로도 실행할 수 있습니다.

**이유**: 도구 정의의 단일 소스 유지 + Claude Desktop 등 다른 MCP 클라이언트에서 재사용 가능한 독립 아티팩트가 됩니다.

### 4. 비즈니스 로직의 순수 함수화

낭비 금액 계산, 52시간 집계, 휴가 승인 상태머신은 UI/DB와 분리된 순수 함수로 작성합니다.

**이유**: 이 프로젝트에서 가장 틀리기 쉬운 부분(돈 계산, 날짜 경계, 상태 전이)을 단위 테스트 가능한 최소 단위로 고정합니다.

## 알려진 한계

- 공유 메일박스 전환: Graph API 미지원 (Exchange Online PowerShell 영역) — 오프보딩에서 제외
- `signInActivity`: Entra ID P1 필요 — 없으면 "마지막 로그인 알 수 없음"으로 강등
- Teams 채팅 본문(protected API): 사용하지 않음
