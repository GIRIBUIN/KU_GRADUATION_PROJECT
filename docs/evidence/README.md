# 검증 원본 안내

DB 측정, 기능 테스트와 통합 과정에서 남긴 원본 자료다. [검증 및 측정](../검증%20및%20측정.md)에 주요 결과와 실행 조건을 정리했다.

| 폴더 | 내용 |
| --- | --- |
| [db](db/README.md) | v5 기준 측정·오류 재현·v6 이관/변경 후 측정·기준 harness |
| [db-v7](db-v7/README.md) | v7 목록·상위 폴더·미지정·이관 당시 검증 |
| [ecampus](ecampus/README.md) | 가져오기 검토·원자성·MISSING·알림·세션 및 응답 판정 보완 |
| [home-ui](home-ui/README.md) | 홈/Drawer/캘린더/설정/공통 행·서브 작업, 테스트 캡처 |
| [integration](integration/README.md) | 최신 위젯 통합·실기기 설치·브랜치 보관 및 main 단일화 |
| [commits](commits/README.md) | 2026-10-31 분할 커밋 당시 검증 |
| [documentation](documentation/README.md) | 2026-11-15 문서 정리의 링크·원본 보존·스키마 문서 점검 |

각 파일은 생성 당시의 결과다. 실패 후 재실행한 기록과 커밋 전 상태도 포함한다. 테스트 수는 회차별로 겹칠 수 있으며, 테스트에서 렌더링한 화면과 실기기 캡처는 각 기록의 실행 환경으로 구분한다.
