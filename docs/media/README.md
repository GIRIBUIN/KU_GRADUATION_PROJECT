# 앱 화면

2026-11-28 Galaxy S24에서 촬영한 화면이다. source `1995de4`, 설치 versionCode 9 / DB v7 기준이며 `output/presentation/실기기_20261128/발표사용_최신/`에서 내용 변경 없이 복사했다.

| 홈 | 폴더·과목 목록 | 캘린더 |
| --- | --- | --- |
| <img src="s24/home.png" alt="마감 지남 상태의 홈" width="220" /> | <img src="s24/drawer.png" alt="Drawer 폴더와 목록" width="220" /> | <img src="s24/calendar.png" alt="가져온 일정이 있는 캘린더" width="220" /> |

| 빠른 추가 | eCampus 가져오기 검토 |
| --- | --- |
| <img src="s24/quick-add.png" alt="빠른 할 일 추가" width="220" /> | <img src="s24/import-preview.png" alt="신규 항목의 가져오기 검토" width="220" /> |

홈 이미지는 ‘마감 지남’을 선택한 상태다. 캘린더는 사용자가 선택 반영을 완료한 뒤의 화면이다. 학교 계정·로그인 화면·세션·원본 HTML·개인 DB는 공개 자료에 넣지 않는다.

[팀 통합 발표 자료](../materials/final/README.md) · [통합 검증 요약](../evidence/integration/latest-main-20261128.json)

## 영상 썸네일

| 이미지 | 용도·출처 |
| --- | --- |
| [최종 발표 가로형](thumbnails/presentation.png) | 포트폴리오의 KUTODO `thumbnail.png`를 내용 변경 없이 복사 |
| [UI 시연 세로형](thumbnails/ui-demo.png) | 기존 썸네일의 색감·S24 홈 캡처와 포트폴리오의 원형 오리 아이콘을 참고해 내장 imagegen으로 생성. 재생 버튼 제거 |

생성한 표지는 홍보용 이미지이며 실제 UI의 원본 캡처는 위 `s24/` 이미지를 기준으로 한다. README에서 썸네일을 누르면 각각 최종 발표·UI 시연 YouTube 영상으로 이동한다.

앱 아이콘 원본은 [assets/images/icon.png](../../assets/images/icon.png)이며 포트폴리오의 원형 오리 아이콘과 같다. `pubspec.yaml`의 기존 `flutter_launcher_icons`로 Android·iOS·웹 아이콘을 생성한다. 아이콘 파일 생성은 해당 플랫폼의 실행·배포 검증과 구분한다.

Android는 전경·아이보리 배경을 분리한 adaptive icon을 사용한다. 원본의 불투명 로고 폭은 전체의 약 77%이므로 전경 inset을 11%로 지정해 로고가 108dp 레이어의 약 65dp를 차지하도록 했다. 투명 PNG만 등록했을 때의 런처 축소를 피하면서 로고를 안전 영역 안에 둔다.
