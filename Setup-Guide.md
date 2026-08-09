# Setup Guide

전체 셋업 절차는 리포의 [docs/setup-guide.md](https://github.com/kws0109/workhub365/blob/main/docs/setup-guide.md)에서 관리합니다 (코드와 함께 버전 관리하기 위해 리포가 단일 소스).

## 요약

1. **M365 테넌트** — E5 30일 평가판 생성 (또는 기존 테넌트), 데모 사용자 5~10명 구성
2. **Entra ID 앱 등록 2개**
   - `WorkHub365-SSO`: 사용자 로그인용 (delegated: User.Read, Mail.Read, Calendars.Read, offline_access — 뒤 세 개는 홈 M365 위젯용)
   - `WorkHub365-Admin`: 관리 액션용 (application: User.ReadWrite.All, Group.ReadWrite.All, Organization.Read.All, Directory.Read.All, AuditLog.Read.All, Reports.Read.All) + 관리자 동의
3. **Neon Postgres** 무료 프로젝트 + **Anthropic API 키**
4. `.env.example` → `.env.local` 채우고 `npm install && npm run dev`

Vercel 프로덕션 배포는 [docs/deploy.md](https://github.com/kws0109/workhub365/blob/main/docs/deploy.md) 참조.
