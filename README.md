# BLOCKFALL (Cloudflare)

순수 HTML/CSS/JS 정적 사이트 — 빌드 없음, 서버 코드 없음, 외부 리소스 없음.
Cloudflare 무료 플랜: 정적 파일 요청 무료·무제한, Worker 코드 실행 0회.

## 구조
- `public/` : 배포되는 사이트 파일
- `public/_headers` : 보안 헤더(CSP 등)
- `wrangler.jsonc` : Cloudflare 배포 설정 (`public` 폴더를 정적 에셋으로 배포)

## 배포 (GitHub 연동) — 같은 저장소로 두 곳에 동시 배포 가능
main 브랜치에 push 하면 연결된 두 곳 모두 자동 재배포된다.

### A. Workers → `cf-webgame-tetris.<계정>.workers.dev`
Workers & Pages → Create → Import a repository → 이 저장소
→ Build command 비움, Deploy command `npx wrangler deploy` (기본값)
→ `wrangler.jsonc` 설정 사용

### B. Pages → `<프로젝트명>.pages.dev`
Workers & Pages → Create → Pages 탭 → Connect to Git → 이 저장소
→ Framework preset `None`, Build command 비움, Build output directory `public`
→ `wrangler.jsonc`는 Pages 설정이 아니므로 무시됨 (정상)

두 방식 모두 `public/_headers`(보안 헤더)와 `public/404.html`이 적용된다.

## 로컬 실행
python3 -m http.server -d public 8080
