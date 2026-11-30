# YW_KNHANES — 국민건강영양조사 건강지표 대시보드

국민건강영양조사 공개 통계를 기반으로 노인의 근력운동 실천율과 신체활동 관련 건강행태를 시각화하는 프로젝트입니다.

- GitHub Pages 대시보드: 배포 후 Settings → Pages에 표시되는 주소
- 기본 지표: 65세 이상 근력운동 실천율(2015–2024), 2023년 연령집단별 활동 비교, 2025년 19세 이상 전체 최신 요약
- 데이터 출처: 질병관리청 국민건강영양조사 통계플러스, 고령자 통계, 공공데이터포털 OpenAPI

## 배포
Settings → Pages → Build and deployment → Source를 GitHub Actions로 설정하세요. 이후 main 브랜치에 push되면 `.github/workflows/pages.yml`이 대시보드를 배포합니다.

## 중요
65세 이상 지표와 19세 이상 전체 지표는 모집단이 다르므로 별도 표시합니다. 악력·보행 등 신체기능 수치는 검증된 공식 자료를 확보하기 전까지 임의로 표시하지 않습니다. OpenAPI 연동은 공공데이터포털 활용 신청 및 API 명세 확인 후 추가할 수 있습니다.

자세한 안내는 저장소의 `README.md`와 `docs/DATA_DICTIONARY.md`를 확인하세요.