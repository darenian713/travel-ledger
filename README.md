# 🧳 여행 가계부

여행 경비를 동행자와 **실시간으로 함께** 기록하고, **외화 환율 계산**과 **N분의 1 정산**까지 한 화면에서 끝내는 웹앱입니다.
설치할 것도, 빌드할 것도 없습니다. `index.html` 한 파일이 전부예요.

- **지출 내역** — 날짜·항목·카테고리·금액·통화·결제자·나눔 대상을 기록하고, 날짜별로 묶어 보고 검색·필터
- **정산** — 총 지출, 1인당 평균, 사람별 결제액/부담액/차액, **가장 적은 송금 횟수**로 "누가 누구에게 얼마" 계산, 카카오톡 붙여넣기용 텍스트 복사
- **요약** — 카테고리별 비율 막대, 날짜별 지출
- **설정·공유** — 여행 제목·기본 통화·환율, 동행자 관리, 공유 링크, Firebase 연결, JSON 백업

### 빠른 시작

1. `index.html`을 GitHub Pages에 올린다 → **2장**
2. Firebase Realtime Database를 만들고 설정값을 앱에 붙여 넣는다 → **3장**
3. `?trip=…` 링크를 동행자에게 보낸다 → **4장**

Firebase 없이도 1장만으로 바로 쓸 수 있습니다(이 기기에만 저장).

---

## 1. 파일 구성

```
travel-ledger/
├── index.html   ← 앱 전체 (HTML + CSS + JavaScript, 단일 파일)
└── README.md    ← 이 문서
```

인터넷이 없거나 Firebase를 아직 연결하지 않아도 **로컬 체험 모드**로 바로 쓸 수 있습니다.
이때 기록은 그 브라우저의 `localStorage`에만 저장되고, 화면 위쪽 배지에 `로컬 체험 모드`라고 표시됩니다.

---

## 2. GitHub Pages에 올리기

### 2-1. 저장소 만들기

1. <https://github.com/new> 에서 **New repository**
2. 이름 예: `travel-ledger`
3. 공개 범위: **Public** (무료 플랜에서는 Pages를 쓰려면 공개 저장소여야 합니다)
4. `Add a README file`은 체크하지 않아도 됩니다 → **Create repository**

### 2-2. 파일 올리기 (웹 화면에서, 가장 쉬운 방법)

1. 저장소 화면에서 **Add file → Upload files**
2. 이 폴더의 `index.html`과 `README.md`를 끌어다 놓기
3. **Commit changes**

> ⚠️ `index.html`은 저장소 **최상위**에 있어야 합니다. `travel-ledger/index.html`처럼 폴더 안에 넣으면 주소가 `…github.io/travel-ledger/travel-ledger/`가 됩니다. 폴더째 올렸다면 그 폴더 이름까지 주소에 포함하면 되니 동작에는 문제가 없습니다.

### 2-3. Pages 켜기

1. 저장소의 **Settings → Pages**
2. **Build and deployment → Source: Deploy from a branch**
3. **Branch: `main`**, 폴더: **`/ (root)`** → **Save**
4. 1~2분 뒤 `https://<아이디>.github.io/travel-ledger/` 에서 열립니다

### 2-4. 명령줄로 올리는 경우

```bash
git clone https://github.com/<아이디>/travel-ledger.git
cd travel-ledger
cp /path/to/index.html /path/to/README.md .
git add .
git commit -m "여행 가계부 추가"
git push origin main
```

> 기존에 만든 `receipt-one`처럼 저장소마다 Pages 주소가 하나씩 생깁니다. 이 앱은 별도 저장소를 권장합니다.

---

## 3. Firebase Realtime Database 준비 (동행자와 실시간 공유)

Firebase의 무료 **Spark 플랜**으로 충분합니다. 카드 등록이 필요 없습니다.

### 3-1. 프로젝트 만들기

1. <https://console.firebase.google.com> 접속 → **프로젝트 추가**
2. 이름 예: `travel-ledger` → Google Analytics는 꺼도 됩니다 → **프로젝트 만들기**

### 3-2. Realtime Database 만들기

1. 왼쪽 메뉴 **빌드 → Realtime Database** → **데이터베이스 만들기**
2. 위치: **asia-southeast1 (싱가포르)** 등 가까운 곳
3. 보안 규칙: 처음에는 **테스트 모드로 시작** 선택
   - 테스트 모드는 **30일 뒤 자동으로 잠깁니다.** 그때는 아래 3-4의 규칙을 직접 게시해야 합니다.
4. 완료되면 데이터베이스 주소가 보입니다:
   `https://travel-ledger-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app`

### 3-3. 웹 앱 설정값 복사

1. 프로젝트 설정(⚙️) → **일반** → 아래 **내 앱** → **웹 앱 추가(</>)**
2. 앱 닉네임 입력 → **앱 등록**
3. 표시되는 `firebaseConfig` 객체를 통째로 복사:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "travel-ledger-xxxx.firebaseapp.com",
  databaseURL: "https://travel-ledger-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "travel-ledger-xxxx",
  storageBucket: "travel-ledger-xxxx.firebasestorage.app",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcd1234"
};
```

> `databaseURL`이 없으면 연결되지 않습니다. Realtime Database를 만든 뒤 다시 확인하세요.

### 3-4. 보안 규칙 (여행 끝날 때까지)

**테스트 모드**는 만든 날부터 30일 동안만 열립니다. 그 뒤에도 쓰려면 **Realtime Database → 규칙**에서 아래를 게시하세요.

```json
{
  "rules": {
    "trips": {
      "$trip": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

이 앱은 로그인 없이 접속하므로 규칙이 `true`여야 동작합니다. 대신 **여행 코드를 아는 사람은 누구나 읽고 고칠 수 있습니다.**

조금 더 좁히고 싶다면 여행 코드를 고정해 그 방만 여세요(코드는 앱의 설정·공유 탭에 표시됩니다):

```json
{
  "rules": {
    "trips": {
      "abc12345": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

> 더 강한 보호가 필요하면 Firebase **익명 인증**을 켜고 `auth != null` 규칙을 쓰는 방법이 있지만, 이 앱은 로그인을 붙이지 않았습니다. 그 규칙을 쓰면 연결이 거부됩니다.

### 3-5. 앱에 연결하기

두 가지 방법 중 하나만 하면 됩니다.

**방법 A — 앱 화면에서 (추천, 파일 수정 없음)**

1. 앱 → **설정·공유 → 실시간 동기화**
2. `Firebase 설정` 칸에 복사한 `firebaseConfig` JSON을 붙여 넣기
3. **연결하기** → 상단 배지가 `실시간 동기화 중`으로 바뀌면 성공

설정값은 이 브라우저에 저장되므로, 동행자는 각자 한 번씩 붙여 넣어야 합니다.
(같은 설정을 모두에게 알려 주면 됩니다.)

**방법 B — `index.html`에 기본값으로 넣기**

`index.html` 맨 위 `<script>` 안의 `DEFAULT_FIREBASE_CONFIG`를 채우고 저장한 뒤 다시 올리면,
링크를 연 사람은 따로 설정할 필요가 없습니다.

```html
<script>
window.DEFAULT_FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "travel-ledger-xxxx.firebaseapp.com",
  databaseURL: "https://travel-ledger-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "travel-ledger-xxxx",
  appId: "1:1234567890:web:abcd1234"
};
</script>
```

> `apiKey`는 웹에서 공개되는 값입니다. 이 앱은 Realtime Database 규칙으로 접근을 통제합니다.

### 3-6. 무료 한도 (Spark 플랜, 2026년 12월 기준)

| 항목 | 무료 한도 |
|---|---|
| 동시 접속 | 100 |
| 저장 용량 | 1 GB |
| 다운로드 | 월 10 GB |

여행 한 번에 쓰는 양은 수 MB 수준이라 한도에 닿을 일이 거의 없습니다.

---

## 4. 동행자에게 공유하기

1. 앱 → **설정·공유** → **동행자와 공유**
2. **복사**를 눌러 링크를 카카오톡으로 보내기:

```
https://<아이디>.github.io/travel-ledger/?trip=abc12345
```

3. 링크를 연 동행자는 **같은 여행 방**에 들어갑니다. 한 사람이 지출을 추가하면 다른 사람 화면에 바로 반영됩니다.

**여행 코드**(`?trip=` 뒤의 값)가 방 이름입니다. 코드가 다르면 다른 여행이에요.
코드를 모르면 접근할 수 없으니, 추측하기 어려운 기본 코드를 그대로 쓰는 것을 권합니다.
다른 코드로 들어가려면 설정의 `여행 코드로 이동` 칸을 쓰세요.

> ⚠️ 각자 **자기 기기에서 한 번은 Firebase 설정을 넣어야** 실시간 동기화가 됩니다(방법 A). 링크만으로는 로컬 모드로 열립니다.
> 방법 B로 `index.html`에 설정을 넣어 두면 링크만으로 바로 연결됩니다.

---

## 5. 사용법

### 지출 기록

1. 오른쪽 아래 **＋ 지출 추가**
2. 날짜, 카테고리(식비·교통·숙소·쇼핑·관광·기타), 항목명 입력
3. 금액과 통화 선택 → **원화 환산액이 바로 표시**됩니다
4. **결제한 사람**과 **함께 쓴 사람** 선택
   - `전체 선택 / 해제`로 한 번에 고를 수 있어요
   - 일부만 골랐다면 그 사람들끼리만 나눕니다
5. **저장**

목록에서 ✎(수정), 🗑(삭제)를 누르면 됩니다. 날짜별로 묶여서 보이고, 위쪽에서 항목명 검색·결제자·카테고리 필터를 쓸 수 있어요.

### 환율

- **설정·공유 → 환율**에서 통화별 `1단위 = 몇 원`을 직접 입력하거나 **최신 환율 불러오기**를 누르세요.
- 환율은 **지출을 저장한 시점의 값으로 고정**됩니다. 나중에 환율이 바뀌어도 지난 기록의 원화 금액은 그대로예요.
- 지난 기록까지 새 환율로 다시 계산하려면 `기존 지출에도 이 환율 적용`을 체크하고 저장하세요.
- 기본값은 2026-12-02 기준 참고값입니다. 여행 전에 한 번 새로 불러오는 걸 권합니다.

### 정산

- **정산** 탭에서 사람별 `결제 / 부담 / 차액`을 확인합니다. `+`는 받을 돈, `-`는 보낼 돈이에요.
- 아래 **이렇게 보내면 끝나요**에 최소 횟수의 송금 목록이 나옵니다.
- **정산 결과 복사**를 누르면 카카오톡에 그대로 붙여넣을 수 있는 글이 복사됩니다.

### 백업

- **설정·공유 → 데이터 → JSON으로 내보내기**: 여행 전체를 파일로 저장
- **JSON 가져오기**: 내보낸 파일로 복원(같은 여행 코드·다른 기기에서도 가능)

---

## 6. 정산은 이렇게 계산합니다

1. 지출마다 원화 금액을 구합니다: `금액 × 기록 당시 환율` (원 단위 반올림)
2. 나눔 대상에게 **1원 단위까지 정확히** 배분합니다 (나머지는 앞사람부터 1원씩)
3. 사람별 `차액 = 결제한 금액 − 부담해야 할 금액`
4. 차액이 `+`인 사람(받을 돈)과 `−`인 사람(보낼 돈)을 큰 금액부터 짝지어 **최소 송금 횟수**로 정리합니다

예: 나 9,956원 결제(2명이 나눔), 동행자 5,000원 결제(2명이 나눔)
→ 부담액: 나 4,978 + 2,500 = 7,478원, 동행자 4,978 + 2,500 = 7,478원
→ 결제액: 나 9,956원, 동행자 5,000원 → 차액: 나 +2,478원, 동행자 −2,478원
→ **동행자 → 나 2,478원** 한 건으로 끝납니다.

---

## 7. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| 배지가 `로컬 체험 모드` | 설정에서 Firebase `databaseURL`이 들어간 설정을 넣고 **연결하기**. 링크만 연 경우 각자 설정 필요 |
| `권한이 거부됐어요` | Realtime Database → 규칙이 `trips/$trip: read/write true`인지. 테스트 모드 30일이 지났는지 |
| `Firebase 스크립트를 불러오지 못했어요` | 인터넷 연결, 광고 차단기, 사내망 차단. 새로고침해 보세요 |
| 동행자 화면이 안 바뀜 | 두 사람의 `?trip=` 코드가 같은지. 같은 Firebase 프로젝트인지 |
| 환율을 못 불러옴 | `open.er-api.com`이 일시적으로 막혔거나 호출이 잦을 수 있어요(429). 환율을 직접 입력하면 됩니다 |
| 화면이 이상하게 보임 | 브라우저 새로고침(Ctrl+Shift+R), 최신 Chrome/Edge/Safari에서 열기 |
| 기록이 사라짐 | 브라우저 시크릿 모드·저장 공간 정리·다른 기기에서는 `localStorage`가 공유되지 않습니다. JSON 내보내기로 백업하세요 |

### 데이터가 저장되는 곳

- **로컬 모드**: 이 브라우저 `localStorage`의 `tl_state_<여행코드>` (여행 코드는 `tl_last_trip`에도 저장)
- **실시간 모드**: 위 로컬 저장 + Firebase `trips/<여행코드>`
- 서버에는 여행 설정(`trip`)과 지출이 **항목별로 나뉘어** 저장됩니다. 서로 다른 지출을 동시에 추가하면 둘 다 남고, 같은 지출을 동시에 고치면 마지막에 저장된 쪽이 이깁니다.
- 여행이 끝나면 Firebase 콘솔에서 `trips/<여행코드>`를 지우거나, 앱에서 `지출 기록 모두 지우기`를 누르세요.

---

## 8. 개발자 메모

- 외부 라이브러리: Firebase compat SDK(CDN)만 사용. 빌드 도구 없음.
- 환율: [ExchangeRate-API](https://www.exchangerate-api.com)의 무료 Open Access 엔드포인트 `https://open.er-api.com/v6/latest/KRW`
  - 출처 표기가 필요해 앱 설정 화면에 링크를 넣어 두었습니다. 이 문구를 지우지 마세요.
  - 하루 1회 갱신, 호출이 잦으면 429로 잠시 막힙니다(20분).
- 통화를 추가하려면 `index.html`의 `CURRENCIES` 배열에 `{code, symbol, name, decimals}`를 넣고 `DEFAULT_RATES`에 기본 환율을 추가하세요.
- 카테고리를 바꾸려면 `CATEGORIES` 배열을 고치면 됩니다.
- 보안: 사용자 입력은 모두 `escapeHtml()`을 거쳐 `innerHTML`에 들어가고, 값 입력은 `textContent`를 씁니다. 새 화면을 추가할 때도 같은 규칙을 지켜 주세요.
- 검증: 이 파일은 `node --check`로 문법을 확인했고, 별도 스크립트로 정산·환율·데이터 정규화 74개, 화면 흐름 78개, 실시간 동기화·병합 33개(총 185개)를 검사해 모두 통과했습니다. 검사 스크립트는 배포 파일에 넣지 않았습니다. 직접 돌려 보려면 `index.html`의 `CORE START`~`CORE END` 블록을 떼어내 Node에서 실행하면 됩니다.

---

## 9. 라이선스 · 개인정보

- 이 앱은 개인 사용을 위해 만들었습니다. 자유롭게 고쳐 쓰세요.
- 앱은 분석 도구를 넣지 않았고, 입력한 기록을 개발자에게 보내지 않습니다.
- 기록은 사용자가 연결한 Firebase 프로젝트와 각자의 브라우저에만 저장됩니다.
- 환율 데이터 저작권은 ExchangeRate-API에 있습니다.
