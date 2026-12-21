# JanitorAI Enhanced Importer — Termux(안드로이드) 버전

JanitorAI의 캐릭터 카드(PNG)와 로어북(Scripts)을 **폰의 Termux에서 돌리는 SillyTavern**으로 바로 가져오는 도구입니다.

> 💻 PC용은 별도 저장소입니다: https://github.com/Hati1004/Janitor-Enhanced-Import
> 이 저장소는 **Termux 전용**이며, 두 저장소를 같은 SillyTavern에 같이 설치하지 마세요(서로 충돌합니다).

## PC 버전과 다른 점
- **`sharp` 설치가 필요 없습니다.** (Termux에선 설치가 안 됨) webp→PNG 변환을 SillyTavern에 내장된 jimp(WASM)가 처리합니다.
- 플러그인 확장자가 **`.cjs`** 입니다. (`.js`면 Termux 환경에서 `require is not defined`로 로드에 실패할 수 있음)
- **JanitorAI 토큰을 자동으로 감지**합니다. 개발자도구(F12)가 없는 폰을 위한 기능입니다.
- `install-termux.sh` 한 번이면 플러그인 복사 + `config.yaml` 설정까지 끝납니다.
- PC 버전에는 있는 **채팅 저장 오류 자동 처리(채팅 가드)** 는 이 버전에 **넣지 않았습니다.** Termux 환경에서는 `Chat integrity check failed` 덮어쓰기 오류가 없어서 필요하지 않기 때문입니다. (그 외 가져오기 기능은 PC 2.6.8 과 같습니다)

## 구성
| 파일 | 역할 |
|---|---|
| `janitor-enhanced-import-termux.user.js` | 브라우저(Firefox)에서 janitorai.com 데이터를 읽어 ST로 전송하는 유저스크립트 **(필수)** |
| `janitor.cjs` | ST 서버 쪽 플러그인. 받은 데이터를 캐릭터 PNG / 로어북으로 저장 **(필수)** |
| `index.js` `manifest.json` `style.css` | ST 확장 탭 패널(안내 + "캐릭터 시트와 그리팅만 가져오기" 체크박스). `install-termux.sh`가 자동 설치 |
| `install-termux.sh` | 플러그인 설치 스크립트 |

## 준비물
- 폰에 **Termux** + **SillyTavern** (ST 1.13 이상 권장)
- **Firefox (안드로이드)** — 확장 프로그램을 지원하는 브라우저가 필요합니다. 크롬 안드로이드는 유저스크립트를 못 씁니다.
- Firefox에 **Tampermonkey** 설치

## 설치

### 1. 플러그인 (Termux)
```bash
pkg install git
cd ~
git clone https://github.com/Hati1004/Janitor-Enhanced-Import-Termux
cd Janitor-Enhanced-Import-Termux
bash install-termux.sh
```
- `pkg install git`은 git이 처음이라면 필요합니다. 이미 있으면 건너뛰세요.
- ST가 `~/SillyTavern`에 있으면 `bash install-termux.sh`만 실행하면 됩니다. 다른 위치라면 `bash install-termux.sh /실제/SillyTavern/경로`처럼 경로를 뒤에 붙이세요.

스크립트가 하는 일:
- `plugins/janitor.cjs` 복사
- 예전 방식으로 설치된 `janitor.js`가 있으면 제거
- `config.yaml`에서 **서버 플러그인 기능**(`enableServerPlugins`)을 켬 — 플러그인이 로드되려면 필요한 설정입니다.

보안 관련 설정(CSRF 보호, 접속 허용 목록 등)은 **건드리지 않습니다.**

그 다음 SillyTavern을 (재)시작하고 콘솔에 아래 문구가 뜨면 정상입니다.
```
[Janitor] 🟢 플러그인 로드 완료
```

**업데이트할 때:**
```bash
cd ~/Janitor-Enhanced-Import-Termux && git reset --hard && git pull && bash install-termux.sh
```

### 2. 유저스크립트 (Firefox)
1. Firefox에서 아래 Raw 링크를 열면 Tampermonkey의 **설치 화면**이 뜹니다.
   ```
   https://raw.githubusercontent.com/Hati1004/Janitor-Enhanced-Import-Termux/main/janitor-enhanced-import-termux.user.js
   ```
2. 설치를 누르면 끝. (ST 주소 기본값 `http://127.0.0.1:8000` 그대로 사용)

### 3. ST 확장 탭 패널
`install-termux.sh`가 **"🎭 JanitorAI → ST 자동 추출기"** 패널을 ST 확장 탭에 함께 설치합니다.
- 패널에는 **"캐릭터 시트와 그리팅만 가져오기"** 체크박스가 있습니다. (기본: 켜짐) 켜면 제작자 · 제작자의 메모 · 캐릭터 버전 · 태그 · 성격 요약(재니터 소개글)을 비우고, 캐릭터 설명(시트) · 첫/대체 인사말 · 시나리오 · 예시 대화는 그대로 넣습니다.
- 설정은 서버 플러그인이 `plugins/janitor-settings.json` 에 저장합니다. 패널이 없어도 가져오기는 동작하며, 이 경우 기본값으로 동작합니다.
설치 후 ST를 재시작하고 브라우저에서 ST 페이지를 **새로고침**하면 Extensions 메뉴에 나타납니다.

## 사용법
1. Termux에서 SillyTavern 실행 (`cd ~/SillyTavern && node server.js`)
   - 백그라운드에서 꺼지지 않게 Termux 알림창의 **Acquire wakelock**을 켜 두세요.
2. Firefox로 janitorai.com 접속 → **로그인**
3. **캐릭터 페이지**에서 `📤 ST로 보내기` → ST 캐릭터 목록에 저장됩니다. (안 보이면 새로고침)
4. **캐릭터 + 로어북을 같이** 보내려면 캐릭터 페이지 왼쪽 아래 `🧩 캐릭터+로어북 연결 전송` → 같이 보낼 로어북을 고르면 됩니다.
   - 고른 로어북은 **하나로 합쳐서** 캐릭터 이름의 World Info 로 저장되고, ST 캐릭터의 **주 로어북** 으로 자동 연결됩니다.
   - 로어북 목록의 **Clone script** 옆 `📚 ST로 보내기` 로 한 권씩 보낼 수도 있습니다. (대신 클론을 눌러 내용을 읽고 → World Info 로 저장 → 캐릭터 페이지로 돌아옵니다. 복제본은 내 재니터 계정에 `(clone)` 으로 남으니 필요 없으면 My scripts 에서 지우세요.)
5. **로어북(Scripts) 편집 페이지**에서 `📚 로어북 ST로 보내기` → 이름을 확인하면 World Info에 추가됩니다. (원래 로어북 이름이 미리 들어 있습니다)

## 가져올 때 자동으로 해 주는 것
- **캐릭터 이름 정리**: 시트의 `Name:` 줄 우선, 없으면 제목의 `이름 | 설정` 앞부분, 그다음 재니터 이름 칸. 풀네임이 아니라 이름만 씁니다. (`KOA | THE VAULT` → `Koa`, `Ares Darkh` → `Ares`)
  - 다인캐는 멤버별 첫 이름을 `&`로 이어서 유지합니다. (`Not Your Birthday Party ✰ Arthur & Gunnar` → `Arthur & Gunnar`)
  - 시트에 캐릭터가 2명 이상인 다중 봇(맨션/시나리오 봇 등)은 시트 첫 캐릭터가 아니라 제목의 대표 이름을 씁니다. (`Helcrest Manor | SUNCREST [FULL VER.]` → `Helcrest Manor`)
- `{{obj}}` `{{sub}}` → `{{user}}`, `{{poss}}` → `{{user}}'s` 치환 (캐릭터·로어북 모두)
- 재니터 크레딧 문구 제거, 중복/빈 **대체 인사말** 제거
- **로어북은 읽은 엔트리를 그대로 모두 저장합니다.** (중복 제거 없음)
  - 한 스크립트에 엔트리 배열이 여러 개여도 전부 합치고, 키/본문 필드 이름이 조금 달라도 읽습니다. 본문이 없어 건너뛴 엔트리는 알림에 개수가 표시됩니다.
- **Termux 콘솔 한 줄 요약**: 가져올 때마다 한 줄만 나옵니다.
  `✅ "Ares" 가져오기 완료 → Ares.png (이름 "Ares | stalker × stalker" → "Ares" · 로어북 "Ares" 41개 · 3/3권 [NPCs 20, Places 1(−2), Rules 20⚠])`
  - `3/3권`: 고른 로어북 중 읽은 권 수 / `(−2)`: 본문이 없어 건너뛴 엔트리 / `⚠`: 화면에 보이는 부분만 읽혔을 수 있음. 읽지 못한 권이 있으면 `⚠️ 로어북 1/3권을 읽지 못함: …` 이 따로 나옵니다.
  - 자세한 단계 로그가 필요하면 `~/SillyTavern/plugins/janitor-settings.json` 에 `"verboseLog": true` 를 넣거나, `JANITOR_VERBOSE=1 node server.js` 로 실행하세요.

---

**업데이트할 때:**
```bash
cd ~/Janitor-Enhanced-Import-Termux && git reset --hard && git pull && bash install-termux.sh
```
그 다음 ① ST 재시작 ② ST 페이지 새로고침 ③ **유저스크립트도 새 버전으로 교체**(위 Raw 링크를 다시 열어 Tampermonkey 에서 업데이트)해야 새 기능이 모두 적용됩니다.

---

## 삭제
Termux에서 아래를 실행한 뒤 ST를 재시작하세요.
```bash
rm -f ~/SillyTavern/plugins/janitor.cjs
rm -rf ~/SillyTavern/public/scripts/extensions/third-party/Janitor-Enhanced-Import
cd ~ && rm -rf ~/Janitor-Enhanced-Import-Termux
```

- **유저스크립트:** Firefox → Tampermonkey 대시보드 → "Janitor Enhanced Import (Termux)" 삭제. 저장된 토큰과 ST 주소도 함께 지워집니다.
- 설치 스크립트가 켠 `enableServerPlugins`는 다른 서버 플러그인이 쓸 수 있어 그대로 둡니다. 다른 플러그인을 쓰지 않는다면 아래로 끌 수 있습니다.
  ```bash
  sed -i 's/^enableServerPlugins:.*/enableServerPlugins: false/' ~/SillyTavern/config.yaml
  ```

  ---

  ### 정의가 비공개인 캐릭터
작가가 "character definition is hidden"으로 정의를 숨긴 캐릭터는 사이트가 설명/첫 인사말을 내려주지 않습니다. 이 경우:
- 사이트의 **공개 소개글은 ST의 캐릭터 설명칸이 아니라 제작자 메모(Creator's Notes)** 에 들어갑니다.
- datacat/JannyAI에 저장본이 있으면 그것으로 빈칸을 채우려고 시도합니다.
- 채우지 못하면 설명/첫 인사말이 빈 카드로 저장되고, 화면에 경고가 뜹니다.

### 로어북과 "모든 채팅에 활성화" 목록
이 도구는 로어북을 **파일로 저장만** 하며, ST의 활성화 설정은 건드리지 않습니다. ST 소스에서도 새 월드 파일을 자동으로 활성화하는 부분은 없습니다. 가져온 로어북은 World Info 메뉴에서 직접 켜야 적용됩니다.
만약 가져오자마자 "Active World(s) for all chats"에 선택돼 있다면, 같은 이름이 이전 설정에 남아 있는 경우일 수 있으니 아래로 확인해 보세요.
```bash
grep -n -A8 globalSelect ~/SillyTavern/data/default-user/settings.json
```
그 목록에서 빼고 싶으면 ST 화면에서 해당 항목의 선택을 해제하면 됩니다.

## JanitorAI 토큰
**대부분 신경 쓸 필요 없습니다.** 로그인한 상태로 janitorai.com을 한두 페이지 둘러보면 스크립트가 알아서 토큰을 저장합니다. 자동 감지가 안 되면 전송 버튼을 눌렀을 때 수동 입력 창이 뜹니다.
Tampermonkey 메뉴의 **🔍 저장된 토큰 상태 확인**으로 저장 여부를 볼 수 있습니다. 토큰은 **비밀번호와 같으니 남에게 공유하지 마세요.**

## 문제 해결
| 증상 | 해결 |
|---|---|
| 콘솔에 플러그인 로드 문구가 안 뜸 | `plugins/janitor.cjs`가 있는지, `config.yaml`의 `enableServerPlugins`가 켜져 있는지 확인 후 ST 재시작 (`install-termux.sh`를 다시 실행해도 됩니다) |
| `require is not defined` | `plugins`에 `.js` 버전이 남아 있는지 확인. `install-termux.sh`를 다시 실행 |
| `이미지를 PNG로 변환하지 못했습니다` | 움직이는 webp 아바타이거나 ST 버전이 낮음(1.13+ 권장) |
| 캐릭터는 들어오는데 설명/첫 인사말이 비어 있음 | 1) janitorai.com에 **로그인**되어 있는지 확인 후 새로고침하고 다시 보내기 2) Tampermonkey 메뉴 **🔍 저장된 토큰 상태 확인**에서 role이 `anon`/익명이면 로그인이 안 된 토큰이니 로그아웃→재로그인 후 재시도 3) 그래도 비면 `JANITOR_VERBOSE=1 node server.js` 로 ST 를 실행하고 콘솔의 `[Janitor][DEBUG] 네이티브 응답 필드(길이)` 줄을 확인 (작가가 정의를 비공개로 한 캐릭터일 수 있음). 비어 있으면 JannyAI/datacat 저장본으로 자동 보충을 시도하고, 그래도 안 되면 화면에 경고가 뜹니다. |
| 버튼은 뜨는데 `ST 서버 연결 실패` | Termux에서 ST가 켜져 있는지, 주소/포트(기본 8000) 확인 |
| `CSRF 토큰` 에러가 나옴 | 기본 상태(보호 켜짐)에서 먼저 시도하세요. 에러가 날 때만 아래 "CSRF 에러가 날 때"를 참고하세요. |
| `worlds 디렉토리를 찾을 수 없습니다` | ST 버전이 너무 낮음(1.12+ 필요) |
| 로어북 엔트리를 못 찾음 / 개수가 기대와 다름 | 로어북 소스 창이 끝까지 보이는지 확인. 코드 복사 허용이 꺼진 스크립트는 읽을 수 없습니다. 개수가 다르면 Termux 콘솔의 `로어북 …` 요약줄을 알려 주세요. (어느 권에서 몇 개가 빠졌는지 보입니다) |

## CSRF 에러가 날 때
ST의 CSRF 보호는 **다른 웹사이트가 내 로컬 ST에 몰래 요청을 보내는 것을 막는 보안 장치**입니다. 기본 설정(`disableCsrfProtection: false`)이 보호가 켜진 상태이고, 대부분은 그대로 잘 동작합니다.


## 주의사항
JanitorAI의 비공식 API/페이지 구조에 의존합니다. 사이트 구조가 바뀌면 일부 기능이 동작하지 않을 수 있습니다.

## 변경 이력
- 2.6.8 PC 버전 2.6.8 의 가져오기 기능을 반영: 이름 정리(다인캐·다중 봇), 캐릭터+로어북 연결 전송, 로어북 읽기 보강(여러 배열 합치기 등), 콘솔 한 줄 요약, 패널 체크박스(시트·그리팅만). **채팅 가드(저장 오류 자동 처리)는 제외.**
- 2.0.0 Termux 첫 버전 (`.cjs` 플러그인, 토큰 자동 감지, 설치 스크립트)
