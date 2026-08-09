# Architecture

설계의 진실의 원천은 리포의 [design.md](https://github.com/kws0109/workhub365/blob/main/docs/specs/design.md)입니다. 이 페이지는 구조와 "왜"를 요약합니다.

## 전체 구조

```mermaid
flowchart LR
    B["브라우저<br/>(RSC + 최소 클라이언트 컴포넌트)"]

    subgraph N["Next.js App Router (TS)"]
        P["Server Components<br/>+ Server Actions"]
        A["/api/assistant<br/>tool use 루프 (NDJSON)"]
        L["/api/lifecycle<br/>온·오프보딩 파이프라인 (NDJSON)"]
        M["packages/mcp-server<br/>도구 10종 + 승인 게이트"]
        G["src/lib/graph<br/>app-only 클라이언트"]
        D["delegated.ts<br/>위임 토큰 (암호화 쿠키 전용)"]
        PURE["src/lib/*<br/>순수 비즈니스 로직 (Vitest 96)"]
    end

    DB[("Neon Postgres<br/>Drizzle ORM")]
    MS["Microsoft Graph API"]
    CL["Claude API"]

    B --> P & A & L
    P --> DB & G & D
    A --> CL & M
    L --> G
    M --> G & DB
    G --> MS
    D --> MS
```

## 주요 설계 결정과 이유

### 1. 인증 2층 분리

| 층 | 용도 | 방식 |
|---|---|---|
| 사용자 SSO | 직원 로그인·역할 판별·내 메일/일정 위젯 | Auth.js + Entra ID (delegated) |
| 관리 액션 | Graph 관리 호출 | client credentials (app-only, 서버 전용) |

**이유**: 직원 개인의 토큰으로 관리 액션을 수행하면 개인에게 과도한 Graph 권한을 부여해야 합니다. 관리 권한을 서버 전용 앱 자격 증명으로 격리하면 사용자에게는 최소 위임 권한만 필요합니다. 두 층은 절대 섞지 않습니다 — app-only 토큰으로 개인 메일을 읽는 우회도 금지.

**위임 토큰의 보관**: Auth.js JWT(암호화 쿠키)에만 두고 session 콜백에 싣지 않습니다 — session에 실으면 `/api/auth/session`으로 브라우저에 노출됩니다. 서버 전용 헬퍼가 쿠키를 복호화해 읽고, 만료 시 리프레시 토큰으로 갱신합니다.

**계정 식별은 불변 클레임 `oid`**: 이메일은 변경·재활용 가능해서 매칭 키로 쓰면 퇴사자 이메일을 재활용한 새 입사자가 전임자의 역할을 상속받는 nOAuth 패턴이 생깁니다. 테넌트 ID도 코드에서 재검증(fail-closed)합니다.

### 2. 승인 게이트 (human-in-the-loop)

되돌리기 어려운 액션(계정 생성·차단, 라이선스 회수, 세션 철회, 그룹 제거)은 AI 어시스턴트가 직접 실행할 수 없습니다.

```mermaid
sequenceDiagram
    actor U as 관리자
    participant A as /api/assistant
    participant T as executeTool (유일한 실행 진입점)
    participant DB as approval_requests
    participant G as Graph API

    A->>T: tool_use (approvalGranted 없음)
    T-->>A: approval_required — 실행 안 함
    A->>DB: pending 저장 (멱등 키=tool_use id, 만료 15분)
    U->>DB: 승인 → UPDATE pending→executing (CAS)
    Note over DB: 동시 승인 중 정확히 1건만 클레임 성공
    U->>T: 실행 (approvalGranted — 이 경로가 유일)
    T->>G: 관리 액션 수행
    U->>DB: executed + 감사 로그(actorType: assistant)
```

**이유와 구조**: LLM의 도구 호출은 확률적입니다. 게이트를 도구별 if문이 아니라 **실행 진입점 하나에 구조로** 두면, 도구가 늘어도 불변식이 유지되고 시나리오 테스트 한 벌("승인 없이 파괴 액션이 실행되는 경로가 존재하지 않는다")로 전체를 감시할 수 있습니다.

**"정확히 1회"의 실패 모드 4가지를 각각 방어**: 이중 실행(CAS 클레임) · 재시도 중복 생성(멱등 키) · 뒤늦은 실행(만료 15분) · 실행 후 기록 실패(개별 재시도 + 경고). 임시 비밀번호는 DB·감사 로그·모델 컨텍스트에 저장하지 않고 승인 응답에서 1회만 표시합니다.

### 3. MCP 서버로 도구 분리

도구 10종(조회 5·변경 5)을 `packages/mcp-server`에 단일 소스로 정의합니다. Next.js는 in-process로 import하고, `npm run mcp:stdio`로 stdio MCP 서버(Claude Desktop 등)로도 실행됩니다.

**이유**: 정의의 단일 소스 + 재사용 가능한 독립 아티팩트. stdio 경로에는 승인 UI가 없으므로 변경형 도구는 항상 안내만 반환합니다 — 외부 MCP 클라이언트가 게이트를 우회할 수 없습니다.

### 4. 동시성 불변식은 DB에서

결재 이중 처리·휴가 기간 겹침·중복 체크인·승인 이중 실행 같은 불변식은 앱 레벨 락이 아니라 **조건부 UPDATE(CAS)와 DB 제약(유니크·EXCLUDE)**으로 강제합니다.

**이유**: 서버리스 다중 인스턴스에서 앱 메모리 락은 성립하지 않습니다. "상태 조건이 곧 불변식"이 되도록 설계하면 조건부 UPDATE 한 줄이 경합을 봉쇄합니다.

### 5. 비즈니스 로직의 순수 함수화

낭비 금액 계산, 52시간 집계(KST 주 경계), 휴가·기안·승인 상태머신은 DB/Graph 없는 순수 함수로 두고 Vitest 96개로 고정합니다. 외부 부수효과는 인터페이스 주입(LifecycleOps, ToolContext)으로 분리해 mock 테스트합니다.

### 6. 스냅샷 렌더링 (기안)

기안 문서는 제출 시점의 jsonb 스냅샷으로 렌더링합니다. 코드 템플릿은 라벨 메타데이터로만 사용 — 템플릿이 진화해도 기존 문서가 보존됩니다.

## 알려진 한계

- 공유 메일박스 전환: Graph API 미지원 (Exchange Online PowerShell 영역) — 오프보딩에서 제외
- `signInActivity`: Entra ID P1 필요 — 없으면 "마지막 로그인 알 수 없음"으로 강등
- Teams 채팅 본문(protected API): 사용하지 않음
- 어시스턴트 대화는 서버 미저장(무상태) — 새로고침 시 초기화
- 승인 실행 도중 프로세스 사망 시 요청이 `executing`으로 잔류 가능 — 이중 실행 방지를 우선한 트레이드오프
