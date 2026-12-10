# 두쿡 (docook)

요리 레시피를 정해진 어휘로 정리해 두고, 먹은 기록을 달력과 사진으로 남기는 레시피 PWA. 레시피 등록은 Claude Code 가 API 로 한다.

## 구조

```
 브라우저(PWA)        Claude Code (API 토큰)
        \               /
 gateway Caddy (TLS, dogroo 저장소의 gateway/)
      |                     |
     /api                  나머지
      |                     |
 backend  Rust(axum, rusqlite)   frontend  Lit 3 + Vite, Caddy 정적 서빙
   '-- SQLite (레시피, 재료, 먹은 기록, 사진)
```

| 폴더 | 내용 |
|---|---|
| `backend/` | API 서버, 등록 입력 검증과 재료 표준명 해석 |
| `frontend/` | 화면, 시트, 서비스 워커 |
| `deploy/` | docker compose, 배포 스크립트 |
| `docs/` | 구조, 레시피 등록 절차, 정규화 규칙 |
| `assets/` | 로고와 아이콘 원본 |
