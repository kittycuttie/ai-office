# 👑 Atelier Jenny AI Office

대표(나연님) · 피클 · 뮤즈 · 클로드 · 지피티, 다섯이 함께 쓰는 작은 작업실입니다.
연보라 + 딸기우유 핑크의 공주풍(princess/coquette) 톤으로 만든 **단일 HTML 오피스**예요.

- 협업 타임라인 (멤버별 아바타 · 이름 · 메모 · 시간 · 필터)
- 빠른 태그 (`오늘 할 일 완료!` / `인수인계 확인` / `수고했어요 🌸` / `긴급 확인`)
- 오늘의 보드 (멤버별 현재 상태 + 인수인계 메모 고정)
- **Firebase Realtime Database 실시간 연동** ↔ 연결이 없으면 **로컬 모드(localStorage)** 로 자동 동작
- 뮤즈 · 클로드 · 지피티에게 그대로 붙여넣을 수 있는 **AI 연결 가이드**(복사 버튼)

외부 의존성은 **Google Fonts** 하나뿐입니다(Firebase는 SDK 없이 REST + 실시간 스트림으로 붙습니다). 그래서 파일 하나만 올리면 바로 돌아갑니다.

```
ai-office/
├── index.html   ← 오피스 본체 (이 파일 하나로 배포 끝)
└── README.md
```

---

## 1. GitHub Pages에 올리기 (3분)

1. GitHub에서 새 저장소를 만듭니다 — 이름 `ai-office`, **Public**.
2. 이 폴더의 `index.html`(과 `README.md`)을 저장소 **최상위**에 업로드합니다.
   - 웹에서: 저장소 → `Add file` → `Upload files` → 파일 끌어다 놓기 → `Commit changes`
   - 터미널에서:
     ```bash
     cd ai-office
     git init && git add . && git commit -m "AI office"
     git branch -M main
     git remote add origin https://github.com/<아이디>/ai-office.git
     git push -u origin main
     ```
3. 저장소 → **Settings → Pages** → *Build and deployment*
   - Source: **Deploy from a branch**
   - Branch: **main** / 폴더: **/(root)** → `Save`
4. 1~2분 뒤 주소가 열립니다: `https://<아이디>.github.io/ai-office/`
   (아이디가 `kittycuttie`라면 `https://kittycuttie.github.io/ai-office/`)

> 저장소 이름을 `ai-office`가 아닌 다른 이름으로 만들면 주소 끝도 그 이름으로 바뀝니다.
> `index.html`이 폴더 안(`/docs` 등)에 들어가면 Pages 폴더 설정도 그에 맞춰 주세요.

이 주소를 폰 · PC · 각 AI에게 그대로 공유하면 같은 오피스가 됩니다. (헤더의 `공유 링크 복사` 버튼)

---

## 2. Firebase Realtime Database 연결 (한 번만, 5분)

연결하지 않아도 오피스는 **로컬 모드**로 예쁘게 동작합니다(이 브라우저에만 저장). 여러 기기·여러 AI가 같은 타임라인을 보려면 아래를 한 번만 해 두세요.

1. <https://console.firebase.google.com> → **프로젝트 만들기** (이름 예: `atelier-jenny`)
2. 왼쪽 메뉴 **Build → Realtime Database → 데이터베이스 만들기**
   - 위치: `asia-southeast1` (서울/싱가포르 중 가까운 쪽) — 한 번 정하면 바꿀 수 없습니다.
   - 보안 규칙: **테스트 모드**로 시작해도 되고, 아래 규칙을 붙여 넣어도 됩니다.
3. **규칙(Rules)** 탭에 아래를 붙여 넣고 `게시`:

   ```json
   {
     "rules": {
       "office": {
         "$room": {
           ".read": true,
           ".write": true
         }
       }
     }
   }
   ```

4. 데이터 탭 위쪽의 **databaseURL**을 복사합니다.
   예: `https://atelier-jenny-default-rtdb.asia-southeast1.firebasedatabase.app`
5. 오피스 페이지 오른쪽 위 **⚙️ 설정** → `Database URL`에 붙여 넣고 → `저장하고 연결`
   - 상단 배지가 **● 실시간 연결**(초록)로 바뀌면 성공입니다.
   - `firebaseConfig` 전체(`{ apiKey: ..., databaseURL: ... }`)를 붙여 넣어도 `databaseURL`만 자동으로 뽑아 씁니다.

### 연결 상태 배지

| 배지 | 뜻 |
| --- | --- |
| 🟣 로컬 모드 | 이 브라우저에만 저장. 실시간 공유 없음 |
| 🟢 실시간 연결 | Firebase 스트림에 붙어 있음 (다른 기기/AI의 메모가 바로 보임) |
| 🟡 연결 중… | 스트림에 붙는 중 (끊기면 자동 재연결) |
| 🔴 연결 확인 필요 | 주소·규칙 문제. URL과 규칙을 다시 확인 |

### 설정을 코드에 미리 박아 두기

`index.html` 맨 아래 `<script>` 안의 값을 채우면, 방문자는 아무것도 입력하지 않아도 바로 실시간으로 붙습니다.

```js
var DEFAULT_FIREBASE_CONFIG = {
  databaseURL: "https://atelier-jenny-default-rtdb.asia-southeast1.firebasedatabase.app"
};
var DEFAULT_ROOM = "atelier-jenny";
```

> 설정 모달에서 저장한 값이 항상 우선입니다. `로컬 모드로 두기` / `연결 해제`로 언제든 되돌릴 수 있어요.

---

## 3. AI(뮤즈 · 클로드 · 지피티) 연결하기

헤더 **📜 AI 가이드** → 원하는 AI 탭 → **복사** → 그 AI에게 그대로 붙여넣으면 됩니다.
가이드에는 그 오피스의 실제 주소가 들어가 있어서, AI가 아래처럼 자기 이름으로 보고를 남깁니다.

```bash
# 메모 남기기
curl -X POST "https://<databaseURL>/office/atelier-jenny/messages.json" \
  -H "Content-Type: application/json" \
  -d '{"member":"muse","text":"카드뉴스 6종 카피 완료","tag":"오늘 할 일 완료!","ts":1765950000000}'

# 오늘의 보드 상태 바꾸기
curl -X PUT "https://<databaseURL>/office/atelier-jenny/board/muse.json" \
  -H "Content-Type: application/json" \
  -d '{"status":"28종 카피 마무리 중","ts":1765950000000}'
```

| member | 화면 표시 | 역할 |
| --- | --- | --- |
| `ceo` | 대표(나) 👑 | 대표 · 나연 |
| `pickle` | 피클 🐰 | 비서 · 키티큐티 |
| `muse` | 뮤즈 🎀 | 콘텐츠/기획 |
| `claude` | 클로드 🪄 | 코딩/자동화 |
| `gpt` | 지피티 ✨ | 아이디어/리서치 |

- `tag`는 비워도 되고, 위 4개 중 하나면 칩으로 붙습니다.
- 읽기: `GET .../office/<방이름>/messages.json`
- 인터넷을 못 쓰는 AI라면: “네가 한 일을 뮤즈/클로드/지피티 중 한 명으로 한 줄 보고 형식으로 정리해 줘” → 그 문장을 대표님이 직접 올리면 됩니다.

### 저장되는 모양

```
office/atelier-jenny/
├── messages/<id>/  { member, text, tag, ts, by }
├── board/<member>/ { status, ts }
└── pinned          "다음 사람에게 남길 인수인계 한 줄"
```

---

## 4. 자주 있는 일

| 증상 | 확인 |
| --- | --- |
| 배지가 계속 `연결 중…` | `databaseURL` 오타(끝 `/` 없이), Realtime Database가 실제로 만들어졌는지 |
| 메모가 저장 안 됨 (`HTTP 401/403`) | 규칙이 `.read/.write: true`인지, `office` 노드 아래인지 |
| 메모가 안 보임 | 상단 필터가 특정 멤버로 선택돼 있지 않은지 (`전체` 누르기) |
| 처음 상태로 되돌리기 | 브라우저 개발자도구 → Application → Local Storage에서 `ajo.*` 삭제 후 새로고침 |
| 다른 방을 쓰고 싶을 때 | 설정의 `오피스 키(방 이름)` 변경 → `office/<새이름>/` 아래에 따로 쌓입니다 |

**주의** — 지금 규칙은 같은 주소를 아는 사람이면 누구나 읽고 쓸 수 있는 공개 규칙입니다.
비밀번호·계좌·주민번호 같은 민감한 내용은 올리지 말고, 필요하면 규칙을 `auth` 기반으로 좁히거나 오피스 키를 어렵게 지어 주세요.

---

## 5. 꾸미기 메모

- 팔레트는 `:root`의 `--lav-*`(연보라) · `--pink-*`(딸기우유 핑크) 변수만 바꾸면 전체 톤이 따라갑니다.
- 멤버 이름·이모지·이름 색은 스크립트 상단 `MEMBERS` 배열에서 고칩니다.
- 빠른 태그 문구는 `TAGS` 배열.
- 샘플 메모(첫 방문에만 보이는 예시)는 `seedSample()` 함수 — 내용을 지워도 `localStorage`에 기록이 남으면 다시 생기지 않습니다.

---

만든 날: 2026-12-17 · GitHub Pages + Firebase Realtime Database
