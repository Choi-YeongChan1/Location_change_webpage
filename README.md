# 위치 변경 (Location Change) — 랜딩 페이지

"위치 변경" 안드로이드 앱의 소개 웹페이지입니다. 순수 HTML/CSS로 만들어져 별도 빌드 없이 GitHub Pages로 바로 배포할 수 있습니다.

## GitHub Pages로 배포하기

1. GitHub 저장소 **Settings > Pages**로 이동합니다.
2. **Source**를 `Deploy from a branch`로 설정하고, 브랜치는 `main`, 폴더는 `/(root)`를 선택 후 저장합니다.
3. 몇 분 후 `https://choi-yeongchan1.github.io/Location_change_webpage/` 주소로 접속됩니다.

## 스크린샷 추가하기

`assets/screenshots/` 폴더에 아래 5개 파일명으로 실제 앱 스크린샷(PNG, 세로 비율 권장)을 넣으면 페이지에 자동으로 반영됩니다.

| 파일명 | 내용 |
|---|---|
| `01-location-mode.png` | 지도에서 위치를 선택하는 "위치 변경 모드" 화면 |
| `02-mock-active.png` | 상태바에 "Mock location 사용 중"이 표시된 화면 |
| `03-route-mode.png` | 여러 지점을 연결한 "경로 이동 모드" 화면 |
| `04-route-speed.png` | 이동 속도를 조절하는 화면 |
| `05-favorites.png` | 저장된 경로 즐겨찾기 목록 화면 |

## Google Play 링크

`index.html`의 `id="play-store-link"` 버튼은 `https://play.google.com/store/apps/details?id=com.locationchange.app`로 이미 연결되어 있습니다. 상품 ID가 바뀌면 이 주소도 함께 수정하세요.

## 로컬에서 미리보기

별도 서버 없이 `index.html`을 브라우저로 열어도 되고, VS Code의 Live Server 확장 등을 사용해도 됩니다.
