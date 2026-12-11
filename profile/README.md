<p align="center">
  <img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/banner.png" alt="SnapSpot. 캡처해 둔 장소와 기프티콘을 그 근처를 걸을 때 알려 주는 앱">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-191F28?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Android%208.0%2B-191F28?style=flat-square&logo=android&logoColor=white" alt="Android 8.0 이상">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-191F28?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Gemini-191F28?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Kakao%20Map-191F28?style=flat-square&logo=kakao&logoColor=white" alt="카카오맵">
  <img src="https://img.shields.io/badge/GitHub%20Actions-191F28?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

## 어떤 앱인가요

인스타그램에서 본 카페, 친구가 보내 준 전시 소식, 선물받은 기프티콘. 나중에 쓰려고 캡처해 두지만 정작 그 앞을 지날 때는 떠오르지 않고, 기프티콘은 기한이 지나 버리기도 해요.

SnapSpot은 그 캡처를 읽어서 장소와 기프티콘으로 정리하고, 나중에 그 근처를 걸을 때 알려 주는 안드로이드 앱이에요. 앱을 켜 두지 않아도 알림이 와요.

1. **캡처를 넣어요.** 사진 속 글자를 읽어 가게 이름, 주소, 기프티콘 유효기간을 찾아요. 하나씩 직접 입력하지 않아도 돼요.
2. **지도에 모여요.** 저장한 장소와 기프티콘을 쓸 수 있는 매장이 한 지도에 보여요.
3. **근처를 걸으면 알려 줘요.** 기프티콘 알림을 누르면 바코드가 바로 열려서 그대로 쓸 수 있어요. 버스나 차로 지나갈 때는 알리지 않아요.
4. **한 번에 돌아봐요.** 가까이 모인 곳은 걷기 코스로 이어 주고, 코스는 QR로 친구에게 보낼 수 있어요.

중앙대학교 2026학년도 2학기 캡스톤디자인(1) 5분반 8조가 만들었어요.

## 화면

<table>
  <tr>
    <td width="33%" align="center"><b>홈 지도</b><br>저장한 곳과 쓸 매장을 한눈에<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/home.png" width="220" alt="저장한 장소와 기프티콘 매장이 보이는 홈 지도"></td>
    <td width="33%" align="center"><b>캡처 넣기</b><br>이름과 위치를 찾아서 저장<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/add.png" width="220" alt="빵집 게시물 캡처에서 장소를 찾은 화면"></td>
    <td width="33%" align="center"><b>기프티콘</b><br>알림을 누르면 바로 열림<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/coupon-open.png" width="220" alt="매장 근처에서 연 기프티콘 화면"></td>
  </tr>
  <tr>
    <td width="33%" align="center"><b>걷기 코스</b><br>들르는 순서와 도착 시각<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/route-gifticon.png" width="220" alt="저장한 장소와 기프티콘 매장을 이은 걷기 코스"></td>
    <td width="33%" align="center"><b>취향 추천</b><br>저장한 곳과 비슷한 근처 장소<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/taste-card.png" width="220" alt="저장한 카페와 비슷한 근처 카페를 추천한 화면"></td>
    <td width="33%" align="center"><b>QR 공유</b><br>앱이 없어도 코스 보기<br><br><img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/qr-share.png" width="220" alt="코스를 담은 공유 QR"></td>
  </tr>
</table>

홈 화면 위젯에서도 기프티콘과 코스를 바로 볼 수 있어요.

<p align="center">
  <img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/widget-gifticon-soon.png" width="40%" alt="곧 끝나는 기프티콘을 모은 위젯">
  <img src="https://raw.githubusercontent.com/CAU-2026-2-capstone-5-team-8/.github/main/profile/images/widget-neighborhood-course.png" width="40%" alt="걷기 코스를 보여 주는 위젯">
</p>

## 구조

```mermaid
flowchart TB
    subgraph save["저장할 때"]
        direction LR
        read["캡처 읽기<br>ML Kit"] --> mask["개인정보 가리기"] --> gemini(["Gemini API<br>내용 정리"]) --> local(["카카오 로컬 API<br>위치 찾기"])
    end

    store[("폰 안에 저장<br>장소, 기프티콘")]

    subgraph alert["알릴 때"]
        direction TB
        slots["알림 자리 고르기<br>최대 90칸"] --> fence["지오펜스<br>근처에서 앱 깨우기"] --> walk["걷기 모드<br>걷는 중인지 확인"] --> notify["근처 알림"]
    end

    subgraph look["둘러볼 때"]
        direction TB
        widget["홈 화면 위젯<br>Glance"] --> ui["앱 화면<br>Jetpack Compose"]
        ui --> map(["카카오맵 SDK<br>지도"])
        ui --> tmap(["TMAP API<br>걷는 길"])
        ui --> web(["course 웹 페이지<br>QR로 공유한 코스"])
    end

    save --> store
    store --> alert
    store --> look

    classDef default fill:none,stroke:#8B95A1
    classDef ext fill:none,stroke:#8B95A1,stroke-dasharray:5 4
    classDef lime fill:#D9F99D,stroke:#84A63A,color:#191F28
    classDef group fill:#8B95A11A,stroke:#8B95A14D
    class gemini,local,map,tmap,web ext
    class notify lime
    class save,alert,look group
```

점선으로 그린 상자는 외부 서비스예요.

따로 운영하는 서버 없이 저장과 알림 판단을 모두 폰에서 해요. 저장한 장소와 기프티콘은 폰 안에만 있고, 외부 서비스는 캡처 내용을 정리하거나 장소와 길을 찾을 때만 불러요.

- **저장할 때:** 폰에서 캡처의 글자와 바코드를 읽고 개인정보를 가려요. Gemini가 내용을 정리하면 카카오에서 정확한 위치를 찾아요.
- **알릴 때:** 저장한 곳 근처에 들어서면 운영체제가 앱을 깨우고, 걷는 중인지 확인한 뒤 알려요.
- **둘러볼 때:** 지도, 걷기 코스, 추천, 위젯이 모두 같은 저장 데이터를 써요.

## 만들면서 푼 문제

### 알림을 걸 수 있는 곳이 100곳뿐이에요

앱이 꺼져 있을 때도 알리려면 안드로이드의 지오펜스를 써야 해요. 정해 둔 원 안에 들어오면 운영체제가 앱을 깨워 주는 기능인데, 앱 하나에 100개까지만 등록할 수 있어요. 스타벅스 기프티콘 한 장만 있어도 쓸 수 있는 매장이 서울에 수백 곳이라 전부 등록할 수는 없어요.

그래서 지금 내 주변에서 필요한 90칸만 골라 등록해요. 저장한 장소를 먼저 넣고, 남는 칸은 기한이 가까운 기프티콘의 매장부터 채워요. 1km를 벗어나면 그 자리에서 다시 골라요. 위치를 계속 확인하지 않아서 배터리도 아껴요.

서울의 실제 장소와 매장 위치에서 가상 사용자가 약 13,800km를 다니게 해 봤어요.

| 등록하는 방법 | 저장한 장소 알림 | 기프티콘 알림 |
|---|:---:|:---:|
| 출발할 때 가까운 90곳만 등록 | 100% | 56.2% |
| 1km를 벗어날 때마다 다시 등록 (SnapSpot) | 100% | **100%** |

<br>

### 화면이 꺼져 있으면 알림이 늦게 와요

실제 폰을 들고 걸어 보니 지오펜스 신호가 80초에서 10분까지 늦었어요. 그 사이 가게를 이미 지나쳐 버려요. 알림 반경을 넓히는 것만으로는 해결되지 않았어요.

그래서 일을 둘로 나눴어요. 지오펜스는 알림 반경보다 300m 넓게 걸어서 앱을 미리 깨우는 데만 써요. 깨어난 앱은 걷기 모드를 켜고 5초마다 위치를 받아 거리를 직접 재요. 근처를 벗어나거나 걷지 않으면 저절로 꺼져요.

고친 뒤 다시 걸었을 때는 알림 7개가 모두 가게 193~199m 앞에서 왔어요. 설정한 알림 반경이 200m이니, 반경에 들어서자마자 온 거예요.

<br>

### 버스로 지나갈 때는 알림이 필요 없어요

버스 안에서 알림이 와도 내릴 수가 없어요. 속도만 보면 정류장이나 신호에 선 버스가 걷는 사람처럼 보이고, 걸음 수만 보면 버스의 흔들림이 걸음으로 세어져요. 실제로 처음 버스를 타 봤을 때는 빨간불에 선 순간 알림 5개가 잘못 왔어요.

그래서 속도, 최근 1분 동안 움직인 거리, 걸음 수를 함께 봐요. 버스가 잠깐 서도 방금까지 달린 거리가 남아 있어서 차량으로 판단할 수 있어요.

고친 뒤 버스를 두 번 탄 기록에서는 저장한 곳의 반경에 13번 들어갔지만 한 번도 울리지 않았어요. 내려서 걷자 그때 알림이 왔어요.

<br>

### 기프티콘은 어느 매장에 들를지도 골라야 해요

걷기 코스에 기프티콘을 넣으면 들르는 순서만 정해서는 부족해요. 같은 브랜드 매장이 여러 곳이라, 어느 매장을 고르는지에 따라 걷는 거리가 달라져요.

이걸 일반화 외판원 문제로 보고 풀었어요. 들를 곳이 11곳까지면 Held-Karp로 가장 짧은 순서를 정확히 구하고, 12곳부터는 2-opt와 Or-opt로 빠르게 구해요. 2018년에 나온 폰에서도 11곳을 보통 2.5ms에 계산해요.

서울의 실제 매장으로 재 보니, 가장 가까운 매장을 미리 정해 두는 방법보다 동선이 평균 5.3%, 많게는 34.3% 짧았어요(평균은 브랜드 3개 기준).

<br>

### 곰탕을 좋아하면 국밥집을 추천해야 해요

카카오 지도는 곰탕집, 국밥집, 고깃집을 모두 같은 한식으로 나눠요. 분류만 보고 추천했더니 곰탕, 국밥, 설렁탕, 냉면을 저장한 사람에게 냉면집만 세 곳을 보여 줬어요.

그래서 메뉴 이름끼리 뜻이 얼마나 가까운지 Gemini 임베딩으로 미리 계산해 앱에 넣었어요. 여러 동네에서 추천한 39곳 가운데 국밥, 곰탕, 설렁탕 가게가 1곳에서 35곳으로 늘었어요. 미리 계산해 둔 표만 읽기 때문에 추천할 때는 AI를 부르지 않아요.

<br>

### 캡처에는 개인정보가 있어요

캡처에는 전화번호나 카드번호가 함께 찍혀 있기도 해요. 그대로 Gemini에 보내면 안 되기 때문에 폰에서 먼저 글자를 읽고 전화번호, 이메일, 주민등록번호, 카드번호, 바코드를 가려요.

보내는 양도 줄였어요. 폰에서 다 읽히는 기프티콘은 아무것도 보내지 않고, 글자가 충분하면 가린 글자만 보내요. 글자가 거의 없는 사진만 개인정보 자리를 검게 칠한 이미지로 보내요.

가짜 개인정보를 넣은 캡처 400장으로 시험했더니 모두 가려졌고, 글자를 잘못 읽은 상황을 흉내 냈을 때도 종류마다 96% 넘게 가려졌어요.

<br>

## 기술 스택

| 분야 | 사용한 기술 |
|---|---|
| 앱 | Kotlin, Jetpack Compose, Glance(위젯) |
| 알림 | Google Play 서비스 지오펜스, WorkManager, 포그라운드 서비스, 걸음 센서 |
| 캡처 읽기 | ML Kit(한국어 글자 인식, 바코드), Gemini API |
| 지도와 길 | 카카오맵 SDK, 카카오 로컬 API, TMAP 보행자 경로 API |
| 통신과 저장 | OkHttp, kotlinx.serialization |
| 테스트 | JUnit 5, GitHub Actions |

## 저장소

| 이름 | 내용 |
|---|---|
| [snapspot](https://github.com/CAU-2026-2-capstone-5-team-8/snapspot) | 앱 코드, 설계와 실측 기록 |
| [course](https://github.com/CAU-2026-2-capstone-5-team-8/course) | 공유 QR을 일반 카메라로 찍었을 때 열리는 웹 페이지 |

`_old`가 붙은 저장소와 `Docs`는 주제를 바꾸기 전에 만든 책 추천 프로젝트예요.

## 팀

| <img src="https://github.com/noir1458.png" width="90" alt="noir1458"> | <img src="https://github.com/saehunhun-up.png" width="90" alt="saehunhun-up"> | <img src="https://github.com/swha12123.png" width="90" alt="swha12123"> |
|:---:|:---:|:---:|
| [@noir1458](https://github.com/noir1458) | [@saehunhun-up](https://github.com/saehunhun-up) | [@swha12123](https://github.com/swha12123) |
