# BLOCKFALL (Cloudflare)

순수 HTML/CSS/JS 정적 사이트 — 빌드 없음, 서버 코드 없음, 외부 리소스 없음.
Cloudflare 무료 플랜: 정적 파일 요청 무료·무제한, Worker 코드 실행 0회.

## 구조
- `public/` : 배포되는 사이트 파일
- `public/_headers` : 보안 헤더(CSP 등)
- `wrangler.jsonc` : Cloudflare 배포 설정 (`public` 폴더를 정적 에셋으로 배포)

## 배포 (GitHub 연동, 권장)
Cloudflare 대시보드 → Workers & Pages → Create → Import a repository
→ 이 저장소 선택 → Build command 비움, Deploy command `npx wrangler deploy` (기본값)
→ 이후 main 브랜치에 push 할 때마다 자동 배포

## 로컬 실행
python3 -m http.server -d public 8080
