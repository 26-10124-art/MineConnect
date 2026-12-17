[README.md](https://github.com/user-attachments/files/36476611/README.md)# MineConnect (prototype site)

마인크래프트 제작자를 작품 중심으로 찾는 크리에이터 네트워크의 **프런트엔드 프로토타입**입니다.
`index.html` 한 파일로 동작하며 빌드 도구가 필요 없습니다.

## 포함된 것

- 영어 / 한국어 전환 (브라우저 언어를 기본값으로 추천)
- 한영 교차 검색 (예: `건축가` 검색 시 Builder 프로필 표시)
- 스킬 필터, 협업 가능 필터, 결과 없음 화면
- 스킬과 증거 작품 연결 표시, 자기 평가 수준 표기

샘플 제작자와 작품은 모두 가상의 데이터입니다.

## 아직 없는 것

가입·로그인, 프로필 편집, 이미지 업로드, 연결 요청, 신고·차단, 광고는 구현되어 있지 않습니다.
이 기능들은 PRD v1.1의 Next.js + Supabase 구성으로 개발하며, 서버가 필요하므로 GitHub Pages에서는 동작하지 않습니다.

## GitHub Pages로 배포하기

1. GitHub에서 새 저장소를 만듭니다. (예: `mineconnect`, Public)
2. 이 폴더의 `index.html`과 `README.md`를 저장소 루트에 업로드합니다. (Add file → Upload files)
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 선택하고 Save를 누릅니다.
5. 1~2분 뒤 `https://<GitHub 사용자명>.github.io/mineconnect/` 에서 사이트가 열립니다.

## 라이선스·상표 고지

Minecraft는 Mojang Studios / Microsoft의 상표입니다. 이 프로젝트는 공식 서비스가 아니며 Mojang 또는 Microsoft와 관련이 없습니다.
서비스 이름과 로고는 출시 전 상표 가이드라인 검토가 필요합니다. (PRD 15.5)

