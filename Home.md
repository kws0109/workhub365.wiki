# WorkHub365 Wiki

**M365 위에 얹히는 경량 그룹웨어 + 관리 자동화 (오픈소스)**

직원은 M365 계정으로 로그인해 휴가·근태·전자결재를 쓰고, IT 관리자는 온보딩/오프보딩·라이선스를 자동화하며, AI 어시스턴트가 자연어로 이 액션들을 대행합니다(위험 액션은 승인 게이트). Phase 0~5 완료 — 실제 M365 테넌트(E3 25석)로 개발·검증했습니다.

이 Wiki는 제품 문서이자 **개발 과정의 투명한 기록**입니다. 이 프로젝트는 AI 코딩 에이전트(Claude Code) 주도의 spec-driven development로 개발되며, 설계 결정·실패·개선 과정을 그대로 남깁니다.

## 페이지

| 페이지 | 내용 |
|---|---|
| [[Architecture]] | 시스템 구조, 2층 인증, 승인 게이트 설계와 그 이유 |
| [[Development Log]] | 개발 일지 — AI 에이전트 협업 과정, 의사결정, 실패→개선 기록 |
| [[Setup Guide]] | M365 테넌트 준비, Entra 앱 등록, 로컬 실행 |
| [[Roadmap]] | Phase 0~6 로드맵과 진행 상황 |

## 핵심 링크

- 리포: https://github.com/kws0109/workhub365
- 스펙(진실의 원천): [requirements](https://github.com/kws0109/workhub365/blob/main/docs/specs/requirements.md) · [design](https://github.com/kws0109/workhub365/blob/main/docs/specs/design.md) · [tasks](https://github.com/kws0109/workhub365/blob/main/docs/specs/tasks.md)
