<img src="assets/images/icon.png" alt="KUTODO icon" width="80" height="80" />

# KUTODO

**본 프로젝트는 건국대학교 컴퓨터공학부 졸업프로젝트1 결과물임**

eCampus에서 가져온 학업 할 일과 개인 할 일을 함께 관리하는 Flutter 앱입니다.
건국대학교 컴퓨터공학부 졸업프로젝트로, **2026년 1·2학기**에 이의빈·이유환·최정길이 개발했습니다.

[최종 발표 PDF](docs/materials/final/KUTODO_2026_최종발표.pdf) · [통합 발표 PPTX](docs/materials/final/README.md) · [학기별 성과와 역할](docs/학기별%20개발%20성과와%20역할.md) · [개발 문서](docs/README.md)

**Android 설치:** [v0.1.1 APK 다운로드](https://github.com/GIRIBUIN/KU_GRADUATION_PROJECT/releases/download/v0.1.1/KUTODO-0.1.1-android.apk) · [릴리스 안내](https://github.com/GIRIBUIN/KU_GRADUATION_PROJECT/releases/tag/v0.1.1)

## 발표 및 시연

<table>
  <tr><th>최종 발표</th><th>UI 시연</th></tr>
  <tr>
    <td align="center"><a href="https://youtu.be/gma9HP5-IUY"><img src="docs/media/thumbnails/presentation.png" alt="KUTODO 최종 발표 영상 보기" height="280" /></a></td>
    <td align="center"><a href="https://youtu.be/w-3K3oa7_xM"><img src="docs/media/thumbnails/ui-demo.png" alt="KUTODO UI 시연 영상 보기" height="280" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://youtu.be/gma9HP5-IUY"><img src="docs/media/icons/youtube.svg" alt="" width="20" height="14" /> YouTube</a></td>
    <td align="center"><a href="https://youtu.be/w-3K3oa7_xM"><img src="docs/media/icons/youtube.svg" alt="" width="20" height="14" /> YouTube</a></td>
  </tr>
</table>

## 주요 화면

<table>
  <tr><th>홈</th><th>폴더·과목 목록</th><th>캘린더</th></tr>
  <tr>
    <td><img src="docs/media/s24/home.png" alt="기간과 상태별 할 일을 조회하는 홈" width="240" /></td>
    <td><img src="docs/media/s24/drawer.png" alt="eCampus 폴더 아래 과목별 목록" width="240" /></td>
    <td><img src="docs/media/s24/calendar.png" alt="가져온 할 일을 확인하는 주간 캘린더" width="240" /></td>
  </tr>
</table>

Galaxy S24 실행 화면입니다. [가져오기 검토·빠른 추가 화면](docs/media/README.md)도 확인할 수 있습니다.

## 주요 기능

- **할 일 관리**: 생성·수정·완료·휴지통·복원, 메모·우선순위·알림·서브 작업
- **폴더 → 목록 → 할 일**: 폴더 한 단계로 목록을 묶고, 모든 할 일은 목록 하나에 소속. 태그는 별도로 복수 연결
- **홈**: Drawer로 조회 범위를 선택하고 날짜/기간·정렬·필터 적용. 마지막 조회 기간 저장
- **캘린더**: 월/주 보기와 선택 날짜의 할 일. 홈과 같은 상세·완료 처리 사용
- **eCampus 가져오기**: WebView 로그인 → HTML 파싱 → 기존 원본과 비교 → 사용자 검토 → 선택 반영
- **Android 홈 위젯**: 오늘·이번 주·월간 달력, 일정 조회·갱신. 오늘/주간 위젯에서 완료·해제·빠른 추가

eCampus에서 읽어 온 항목을 검토한 뒤 로컬 할 일에 반영합니다. 학교 원본은 수정하지 않고, 사용자가 작성한 메모·목록·태그를 보존합니다. 로그인 정보는 저장하지 않으며 가져오기가 끝나면 세션을 정리합니다.

## 학기별 개발

| 기간  | 진행 내용                                                                                             | 결과·자료                                                                                                                                   |
| ----- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 1학기 | 학업·개인 일정 통합 요구 정의, 역할 분담, Flutter 기본 화면과 eCampus 수집·가공·로컬 저장 연결        | [연구계획서](docs/materials/KUTODO_2026_1학기_연구계획서.pdf), 기본 앱 구현                                                                 |
| 2학기 | DB v5→v6→v7 개선·이관, 가져오기 검토와 사용자 데이터 보존, 폴더·목록·태그 재정리, 홈·캘린더·위젯 개선 | [2학기 미팅](docs/materials/KUTODO_2026_2학기_미팅.pdf), [측정·검증](docs/검증%20및%20측정.md), [최종 발표](docs/materials/final/README.md) |

2학기에는 담당 역할을 구체화하고 DB 개선·검증과 위젯 사용성을 보완했습니다. 학교의 공식 연동은 제공되지 않아 WebView 가져오기를 사용하며, 기기 간 동기화는 후속 과제로 남겼습니다. [학기별 작업 내용](docs/학기별%20개발%20성과와%20역할.md)

## 역할 분담

| 팀원   | 주요 담당               | 실제 작업                                                                                                 |
| ------ | ----------------------- | --------------------------------------------------------------------------------------------------------- |
| 이의빈 | 홈 UI/UX·오늘/주간 위젯 | 홈 화면 시각 구성·상태 칩·빈 화면, 위젯 페이지·상태 갱신·빠른 등록, 전용 Flutter 엔진 사전 준비           |
| 이유환 | 캘린더·월간 위젯        | 앱 월/주 캘린더, Android 위젯 오프라인 처리, 월간 달력 위젯·크기 조절                                     |
| 최정길 | 데이터·eCampus·통합     | DB 재설계·이관·측정, 원본 비교·검토·반영·세션 정책, 분류와 공통 할 일 흐름, 위젯 DB 호환·main 통합·문서화 |

학기별 담당 내용과 작업 이력은 [역할 기록](docs/학기별%20개발%20성과와%20역할.md)에 정리했습니다.

## 개선 결과와 검증

DB v5→v6의 목록 조회에서 Task별 관계 조회를 줄였습니다.

| 합성 할 일 수 | 조회 중앙값: 변경 전 → 후 | 조회당 SELECT: 변경 전 → 후 |
| ------------- | -------------------------:| ---------------------------:|
| 100           | 16.204 → 4.3145 ms        | 201 → 3                     |
| 1,000         | 96.2755 → 20.5745 ms      | 2,001 → 5                   |

같은 Windows 환경의 Drift 메모리 DB에서 예열 3회·반복 10회로 측정했습니다. 1,000개 기준 중앙값은 약 **78.6% 감소**했습니다. 이 수치는 Android 전체 앱이나 DB v7의 성능 측정이 아닙니다. [조건·원본·한계](docs/검증%20및%20측정.md)를 함께 남겼습니다.

11월 28일 통합 시 Flutter 316건·Android 위젯 23건이 통과했습니다. 상단 버튼 복원 후 홈 테스트 61건을 추가로 실행했고, S24에서 로그인·미리보기·선택 반영을 확인했습니다. [검증 결과와 범위](docs/evidence/integration/latest-main-20261128.json)

## 기술 구성

| 영역         | 기술                                         |
| ------------ | -------------------------------------------- |
| 앱           | Flutter / Dart, StatefulWidget·FutureBuilder |
| 저장         | Drift / SQLite, Repository·Service           |
| 가져오기     | flutter_inappwebview, http / html            |
| 알림         | flutter_local_notifications                  |
| Android 위젯 | home_widget, Kotlin / RemoteViews            |

## 실행

```powershell
flutter pub get
flutter devices
flutter run -d <device-id>
```

APK 빌드: `flutter build apk --debug`. 환경·설치·위젯 등록·검증 명령은 [실행 및 개발 안내](docs/실행%20및%20개발%20안내.md)를 참고하세요.

실기기 확인 기준은 **Android / Galaxy S24**입니다. iOS·웹, 기기 간 동기화, OCR, 장기 로그인·주기적 조회는 완료 범위에 포함하지 않습니다. 학교 연동·배포 관련 조건은 [보안 정책](docs/보안%20정책.md), 후속 확인은 [다음 작업](docs/다음%20작업.md)에 정리했습니다.

## 저장소 구성

```text
lib/data/local/                 DB v7·migration·Mapper
lib/data/repositories/          저장소 계약과 Drift 구현
lib/data/services/              조회·파싱·비교·반영·알림·위젯 처리
lib/presentation/              홈·Drawer·캘린더·상세·가져오기 화면
android/app/src/main/kotlin/   Android 네이티브 위젯
test/                          Flutter 테스트
docs/materials/                학기별 계획서·미팅·팀 통합 최종 발표
docs/media/                    README·발표용 실기기 화면
docs/evidence/                 측정·검증 기록
docs/history/                  당시 작업·통합·보관 태그 기록
```

현재 개발 기준은 **main / DB v7**이며, 설치용 APK는 **v0.1.1** 릴리스에 있습니다. 이전 앱 통합본도 `v0.1.0-integrated-20261128` 태그로 보존했습니다. [브랜치 통합·복구 기록](docs/history/main%20통합%20및%20브랜치%20정리%202026-11-28.md)
