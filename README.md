# 기술본부 테마파크 🚢

현대중공업 기술본부 직무를 체험하는 3D 어드벤처 게임입니다.
주인공 **나현중**이 되어 여섯 명의 선배를 찾아가 직무 미니게임을 깨고, 마지막에 배를 출항시켜 보세요.

## 폰에서 꽉 찬 화면으로 플레이하기 (앱처럼 설치)

GitHub Pages 주소로 접속한 뒤 홈 화면에 추가하면, 주소창 없이 가로 전체화면 앱으로 실행됩니다.

| 기기 | 방법 |
|---|---|
| 아이폰 (Safari) | 공유 버튼 → **홈 화면에 추가** → 홈 화면의 「기술본부」 아이콘으로 실행 |
| 안드로이드 (Chrome) | 메뉴(⋮) → **앱 설치** 또는 **홈 화면에 추가** |
| PC (Chrome·Edge) | 주소창 오른쪽의 설치 아이콘 → 설치 |

한 번 접속하면 게임 파일이 저장돼서 인터넷이 없어도 실행됩니다.

## 배포 방법 (GitHub Pages)

1. 이 폴더의 파일을 GitHub 저장소의 `main` 브랜치에 올립니다.
2. 저장소 **Settings → Pages → Build and deployment → Source**를 **GitHub Actions**로 바꿉니다.
3. **Actions** 탭에서 「Deploy to GitHub Pages」가 끝나면 `https://<아이디>.github.io/<저장소이름>/`으로 접속할 수 있습니다.
4. 이후에는 `index.html`을 고쳐서 올릴 때마다 자동으로 다시 배포됩니다.

## 조작

| 동작 | 폰 | PC |
|---|---|---|
| 이동 | 왼쪽 조이스틱 | WASD / 방향키 |
| 시점 | 화면 드래그 | 마우스 드래그, 휠 |
| 말하기·조사 / 자전거 | A | E, R |
| 달리기 · 페달 | B 꾹 | Shift |
| 점프 · 활공 | X (공중에서 꾹 = 활공) | Space |
| 스패너 회전 공격 | Y (꾹 모았다 떼면 슈퍼 회전) | J |
| 장비 · 지도 · 도움말 | 오른쪽 위 버튼 | Tab · M · H |

## 파일 구성

```
index.html             게임 본체 (한 파일)
lib/three.min.js       3D 엔진 (three.js r128)
lib/qrcode.min.js      QR 코드 생성
manifest.webmanifest   앱 설치 정보 (가로 전체화면)
sw.js                  오프라인 실행용 서비스워커
icons/                 앱 아이콘
.github/workflows/     GitHub Pages 자동 배포
```
