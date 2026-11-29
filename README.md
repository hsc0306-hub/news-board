# 엘리베이터 뉴스보드 (웹앱)

로그인 없이 주소만으로 열리는 뉴스보드입니다. 휴대폰·태블릿·PC·스마트 TV 브라우저에서 열 수 있고, 홈 화면에 추가하면 앱처럼 전체화면으로 실행됩니다. 인터넷이 끊겨도 마지막으로 받은 내용이 표시됩니다.

## 들어 있는 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 보드 화면 (가로/세로 자동 전환, 시계, 슬라이드, 티커) |
| `data.json` | 화면에 표시되는 뉴스·검색어·지수·날씨 데이터 |
| `manifest.webmanifest`, `icons/` | 홈 화면 설치용 앱 정보와 아이콘 |
| `sw.js` | 오프라인 표시용 서비스 워커 |

화면은 5분마다 `data.json`을 다시 읽어서, 바뀐 내용이 있으면 새로고침 없이 갱신합니다.

## 1. GitHub Pages에 올리기 (무료)

1. github.com 에서 새 저장소를 만듭니다. 예: `news-board`, **Public**.
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 이 폴더의 파일과 `icons` 폴더를 모두 끌어다 놓은 뒤 **Commit changes**.
3. 저장소 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 정하고 Save.
4. 1~2분 뒤 `https://<GitHub아이디>.github.io/news-board/` 주소로 열립니다.

> Public 저장소의 내용과 페이지는 누구나 볼 수 있습니다. 뉴스 요약만 들어 있지만 알고 계세요.

## 2. 홈 화면에 설치

- **안드로이드(크롬)**: 주소를 열고 메뉴 → **앱 설치** 또는 **홈 화면에 추가**
- **아이폰(사파리)**: 공유 버튼 → **홈 화면에 추가**
- **PC(크롬·엣지)**: 주소창 오른쪽의 설치 아이콘
- **엘리베이터·매장 모니터**: 주소를 연 뒤 **전체화면** 버튼

## 3. 매시 자동 업데이트 연결

`data.json`만 바뀌면 화면이 따라 바뀝니다. 저장소를 만든 뒤 claude.ai에서 **새 채팅**을 열고, 그 채팅에 이 저장소를 연결한 다음 아래처럼 부탁하세요.

> GitHub 저장소 `<아이디>/news-board`의 `data.json`을 매시 최신 뉴스·구글 인기 검색어·국내 지수·수원 날씨로 갱신해서 main에 커밋하는 예약 작업을 만들어 줘. 형식은 지금 `data.json`과 똑같이.

`data.json` 형식(필드 이름은 바꾸지 마세요):

- `updatedAt` (ISO 시각), `asofLabel` (예: "11/28 오후 11:20")
- `headline` { `title`, `lede` }
- `market` { `label`, `items`: [{ `name`, `value`, `change`, `detail`, `dir`: up|down|flat }] }
- `sections`: [{ `kicker`, `title`, `items`: [{ `t`, `b`, `src` }] }] — 정치·경제·사회·국제·IT·과학 순
- `rank` { `source`, `asof`, `items`: [{ `kw`, `why` }] } — 10개
- `weather` { `place`, `asof`, `now` { `temp`, `cond`, `icon` }, `today` { `hi`, `lo`, `pop` }, `days`: [{ `label`, `hi`, `lo`, `icon` }] }
  - `icon`: sun · moon · cloud · partly · rain · snow
- `ticker`: 한 줄 소식 문자열 배열

손으로 고칠 때는 GitHub에서 `data.json`을 열고 연필 아이콘으로 수정한 뒤 커밋하면 5분 안에 화면에 반영됩니다.
