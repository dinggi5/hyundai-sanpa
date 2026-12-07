<p align="center">
  <img src=".github/readme/emblem.svg" width="88" alt="산파 아이콘" />
</p>

<h1 align="center">산파 Sanpa</h1>

<p align="center">운전자와 동승자에게 질문을 건네는 현대자동차 Pleos Connect 차량용 앱</p>

<p align="center">
  <sub>현대자동차그룹 차량용 앱 개발 공모전 출품작 · 스코픽 스튜디오</sub>
</p>

<p align="center">
  <a href="https://github.com/dinggi5/hyundai-sanpa/raw/main/apk/%EC%8A%A4%EC%BD%94%ED%94%BD%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4_%EC%82%B0%ED%8C%8C_release.apk"><img src=".github/readme/btn-apk.svg" height="44" alt="Release APK 받기" /></a>&nbsp;
  <a href="질문_초벌.md"><img src=".github/readme/btn-questions.svg" height="44" alt="질문 120선 보기" /></a>&nbsp;
  <a href="기획서_초안.md"><img src=".github/readme/btn-spec.svg" height="44" alt="기획서 보기" /></a>
</p>

<br />

### 프로젝트 소개

> 1900년 무렵의 자동차 가운데에는 승객이 운전자와 마주 보고 앉는 것이 있었다. 마차의 좌석을 그대로 옮긴 이 형식은 프랑스어로 얼굴을 맞댄다는 뜻의 비자비(vis-à-vis)라는 이름으로 불렸는데, 앞에 앉은 사람이 운전자의 시야를 가린다는 이유로 오래가지 못했고 이후의 자동차는 탄 사람 모두가 같은 쪽을 보도록 만들어졌다. 그 뒤로 차 안의 대화는 서로의 얼굴 대신 앞유리 너머의 길을 보며 이루어진다. 마주 보지 않는다는 조건은 대화를 어렵게 할 것 같지만, 서로를 마주 보는 상태에서 꺼내지 못한 말이 차 안에서 나오는 일을 우리는 한 번쯤 겪는다. 한편, 사람과 사람 사이의 대화가 희미해진 지금의 시대에 우리는 서로에게 무엇을 물을 수 있는가? 묻고 생각하는 일의 대부분을 AI에게 넘긴 뒤에도 사람과 사람 사이에서 묻고 대화하는 일이 남는다면 그것은 분명한 답이 필요해서가 아닐 것이라는 생각은, 답하지 않고 질문을 던지는 기계를 만드는 구상으로 이어진다.
>
> 자신을 산파에 비유한 소크라테스에게서 이름을 가져온 프로젝트 〈산파〉는 대답의 정확함과 속도 같은 AI의 능력을 매끄럽게 구현하는 대신 대화의 침묵과 여백에 주목한다. 이 일을 준비하며 우리 팀은 묻는다는 것의 조건을 다시 적어 보았다. 질문은 정보를 습득하는 것에 앞서 발화 상대를 향해 있다는 것. 답을 아는 물음은 대화를 닫고, 답을 모르는 물음이 대화를 연다는 것. 그것이 〈산파〉의 목적이다.

<br />

### 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| **플랫폼** | 현대자동차 **Pleos Connect** (Android Automotive OS · API 34 · `2560×1440`) |
| **핵심 SDK** | `Pleos Vehicle SDK 2.3.2` (기어 · 동승석 착석) · `Pleos TextToSpeech SDK 3.3.1` (온디바이스 한국어) |
| **같이 탔을 때** | 출발 20초 뒤 120개 질문 은행에서 첫 물음 발화 · 대화 잦아듦 감지 후 다음 물음 진행 |
| **혼자일 때** | 기어 P 주차 시 물음 1개 발화 → 무접촉 음성 녹음(4초 무음 자동 종료) → QR로 연결된 가족 웹과 음성 왕복 |
| **안전 · 프라이버시** | 주행 중 화면엔 질문과 「다른 질문」 1개만 표시(`CarUxRestrictionsManager`) · 대화 감지 시 소리 크기만 재고 즉시 폐기 |
| **출품 산출물** | [`apk/스코픽스튜디오_산파_release.apk`](apk/%EC%8A%A4%EC%BD%94%ED%94%BD%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4_%EC%82%B0%ED%8C%8C_release.apk) · 질문/침묵 감지 검증 스크립트 2종 |

<br />

### 차가 고르는 때

| 때 | 차가 하는 일 | 쓰는 것 |
| :--- | :--- | :--- |
| **같이 출발하고 20초쯤** | 고른 칸에서 주제 하나를 뽑아 첫 물음을 읽습니다. 지난번에 이야기가 이어진 주제면 멈춘 다음 물음부터 이어 갑니다 | Pleos Vehicle SDK(기어·동승석 착석), Pleos TextToSpeech SDK |
| **같이 달리는 동안** | 말이 오가는지 소리 크기만 듣고, 잦아들면 다음 물음을 냅니다. 물은 뒤 내내 조용하면 접습니다 | 차 마이크(`AudioRecord`, 크기만 재고 버림) |
| **같이 탄 채 주차하거나 옆자리가 빌 때** | 그만둡니다 | Pleos Vehicle SDK |
| **혼자 주차했을 때 (기어 P)** | 물음 하나를 읽고, 한마디를 담아 가족에게 보냅니다 | Pleos Vehicle SDK(기어), Pleos TextToSpeech SDK, 차 마이크 |
| **혼자 차를 켤 때** | 가족의 답이 새로 와 있으면 틉니다 | 서버 조회, `MediaPlayer`(오디오 포커스) |
| **음악이 나올 때** | 끼어들지 않고 기다립니다. 같이 이야기하던 중에 누가 음악을 켜면 접습니다 | `AudioManager` |
| **달리는 동안** | 화면에는 물음 글자와 「다른 질문」 버튼 하나만 둡니다(옆자리 분이 누릅니다). 고르기·가족 연결은 세워 둔 때만 열립니다 | AAOS `CarUxRestrictionsManager`, 기어 |

> 시연에서 한 바퀴가 보이도록 때를 짧게 잡았습니다(잦아듦 20초, 앞 물음에서 45초). 실제로는 더 길게 둘 값입니다.
> 혼자일 때 담기는 손을 쓰지 않아도 끝납니다. 말한 뒤 4초쯤 조용하면 다 말한 것으로 보고 보냅니다. 처음부터 말이 없으면 보내지 않고 넘어갑니다.

<br />

### 아키텍처

<p align="center">
  <img src=".github/readme/architecture.svg" width="100%" alt="산파 아키텍처" />
</p>

```text
hyundai-sanpa/
├── app/                                    차량용 앱 (Kotlin · 단일 화면)
│   └── src/main/java/studio/scopic/sanpa/
│       ├── MainActivity.kt                 상황 판별 및 전체 흐름 제어
│       ├── CarGate.kt                      기어 · 동승석 착석 · 주행 제한 · 음악 상태
│       ├── Voice.kt                        묻기 · 담기 · 틀기 · 소리 크기 감지(Hearer · TalkMeter)
│       ├── Screen.kt                       어두운 바탕 단일 화면 · 가족 연결 QR
│       ├── Bank.kt · QuestionBank.kt       질문 뽑기 · 이어 묻기 · 차가 알아서 · 같이 탔을 때 질문 120문
│       ├── Questions.kt                    혼자일 때 물음
│       └── Server.kt                       가족 음성 쪽지 서버 왕복
├── server/                                 가족 연결 서버 (Vercel 함수 2종 · 비공개 Blob) + 가족용 웹(public/index.html)
├── scripts/                                Virtual Console 제어(vc.sh) · 질문 생성(gen-questions.py) · 검증 스크립트 2종
├── apk/                                    실행 가능한 Release APK (스코픽스튜디오_산파_release.apk)
└── 질문_초벌.md · 기획서_초안.md            질문 120선 원문 · 공모전 기획서
```

<br />

### 기술 스택 및 테스트 환경

| 구분 | 사양 |
| :--- | :--- |
| **차량 앱** | Kotlin · Android Automotive OS (`distractionOptimized`) · `compileSdk 36` · `minSdk 28` · `targetSdk 34` |
| **Pleos SDK** | `Pleos TextToSpeech 3.3.1` (`ON_DEVICE`, 한국어) · `Pleos Vehicle 2.3.2` |
| **에뮬레이터 · 규격** | Pleos Connect Emulator **v2.1.0** (`Pleos Connect v2.1.0 APIs arm64`, API 34) · `2560×1440, 160dpi` (우측 창 `1682×1210`, 짧은 변 비율 레이아웃) |
| **가족 서버 · 웹** | Vercel Serverless Functions · `@vercel/blob`(비공개 Blob) · Vanilla HTML/CSS/JS · ZXing `3.5.3` (QR) |
| **빌드 · 검증** | JDK 17 · Gradle 9.3.1 · AGP 9.0.1 · `scripts/bank-check.sh`(질문 뽑기) · `scripts/talkmeter-check.sh`(합성 음량으로 대화/잦아듦 판정 검증) |

<br />

### 실행 및 시연 방법

#### 1. APK 설치 및 실행

```bash
adb install apk/스코픽스튜디오_산파_release.apk
adb shell pm grant --user 10 studio.scopic.sanpa android.permission.RECORD_AUDIO
adb shell am start --user 10 -n studio.scopic.sanpa/.MainActivity
```

마이크 권한은 앱을 처음 켤 때 화면에서 허락해도 됩니다. 에뮬레이터는 `-allow-host-audio`로 띄우고, 부팅 뒤 `adb emu avd hostmicon`을 한 번 부릅니다(호스트 마이크가 차 마이크가 됩니다).

#### 2. 같이 탔을 때 돌려 보기

1. 동승석을 **Occupied**로 둡니다 (`scripts/vc.sh passenger true`).
2. 주차한 채로 **질문 고르기**를 누릅니다. 주제(여러 개)와 단계를 고르거나 **차가 알아서**를 고릅니다. 고르지 않으면 차가 알아서 고릅니다.
3. 기어를 D로 올립니다 (`scripts/vc.sh gear Drive`). 20초쯤 지나면 차가 고른 칸 안에서 주제 하나를 뽑아 첫 질문을 읽습니다.
4. 이야기를 하다가 20초쯤 조용히 두면 그 주제의 다음 질문이 나옵니다(주제마다 넷까지). 물은 뒤 아무 말이 없으면 45초 뒤 접고 «오늘 물음은 여기까지예요»가 뜹니다.
5. 달리는 중에도 **다른 질문**은 누를 수 있습니다(옆자리 분이). 다른 주제의 첫 질문을 바로 읽습니다.
6. 기어를 P로 내리거나 동승석을 비우면 그만둡니다. 이야기가 오래 이어진 주제는 다음에 같이 탈 때 멈춘 질문 다음부터 묻습니다.

> 질문 문장은 [`질문_초벌.md`](질문_초벌.md)에 있습니다. 고친 뒤 `python3 scripts/gen-questions.py`를 돌리면 앱의 `QuestionBank.kt`가 다시 만들어집니다.

#### 3. 혼자일 때 돌려 보기

1. 앱을 켜고 오른쪽 위 **가족 연결**을 누릅니다. 나온 그림(QR)을 휴대전화 카메라로 비추면 가족용 웹이 열립니다. 짝 코드는 차가 처음 켤 때 만듭니다.
2. Virtual Console(또는 `scripts/vc.sh passenger false`)에서 동승석을 **Empty**로 둡니다. Occupied로 두면 같이 탔을 때 자리가 됩니다.
3. 기어를 D로 올렸다가 P로 내립니다 (`scripts/vc.sh gear Drive` → `scripts/vc.sh gear Park`). 차가 물음을 읽고 듣기 시작합니다. 한마디 하고 잠깐 기다리면 보냅니다. 주차한 채로 **물음 듣기**를 눌러도 됩니다.
4. 휴대전화에서 차에서 온 한마디를 듣고 답을 녹음해 보냅니다.
5. 앱을 껐다 켭니다(차를 다시 켠 것). 가족의 답이 나옵니다.

> `scripts/vc.sh`는 에뮬레이터 안 Virtual Console(8088 포트)에 값을 넣습니다. 콘솔은 브라우저가 열려 있을 때만 값을 받아서, 스크립트가 브라우저 신호를 흉내 냅니다.

<details>
<summary><strong>소스에서 빌드 · 서버 배포 · 알아 둘 것</strong></summary>

<br />

#### 소스에서 빌드

저장소 루트에 `local.properties`를 만들고 서버 주소를 적습니다. 주소와 서명 열쇠는 저장소에 두지 않습니다.

```properties
sanpa.server=https://<서버 주소>
# 디버그 빌드에서 짝 코드를 고정하려면(영소문자·숫자 6~32자)
sanpa.pair=<짝 코드>
# release 서명(없으면 서명 없이 나옵니다)
sanpa.store=<keystore 경로>
sanpa.storePass=<암호>
sanpa.keyAlias=sanpa
```

```bash
export JAVA_HOME=<JDK 17> ANDROID_HOME=<Android SDK>
./gradlew :app:assembleDebug      # 또는 :app:assembleRelease
```

서버는 `server/`를 Vercel 프로젝트로 올리고 비공개 Blob 저장소를 하나 붙이면 됩니다.

#### 알아 둘 것

- 에뮬레이터 v2.1.0과 Vehicle SDK 2.3.2에서는 동승석 착석 값이 뒤집혀 옵니다(콘솔에서 Occupied로 두면 SDK는 `false`). 앱은 이를 뒤집어 읽습니다(`CarGate.SEAT_VALUE_INVERTED`).
- 시동 상태를 주는 공개 API가 없어 «차를 켤 때»는 앱이 화면에 뜰 때로 대신했습니다.
- 짝 코드 하나가 읽기·쓰기 열쇠입니다. 가족별 권한 나누기와 요청량 제한은 아직 없습니다.

</details>

<br />

### 오픈소스

- [ZXing](https://github.com/zxing/zxing) core 3.5.3 — Apache License 2.0 (가족 연결 QR)
- [@vercel/blob](https://github.com/vercel/storage) — Apache License 2.0 (서버)

<br />

<p align="center">
  <a href="https://github.com/dinggi5/hyundai-sanpa/raw/main/apk/%EC%8A%A4%EC%BD%94%ED%94%BD%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4_%EC%82%B0%ED%8C%8C_release.apk"><img src=".github/readme/btn-apk.svg" height="44" alt="Release APK 받기" /></a>&nbsp;
  <a href="질문_초벌.md"><img src=".github/readme/btn-questions.svg" height="44" alt="질문 120선 보기" /></a>&nbsp;
  <a href="기획서_초안.md"><img src=".github/readme/btn-spec.svg" height="44" alt="기획서 보기" /></a>
</p>
