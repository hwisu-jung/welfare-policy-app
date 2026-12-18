# 맞춤형 복지정책 추천 앱

전국 17개 시·도의 복지서비스 중 내 조건에 맞는 정책 후보와 추천 이유를 보여주는 Android 앱입니다.

**팀 비상구V2 · 정휘수(백엔드·데이터 연동) · 2025**  
[팀 원본 저장소](https://github.com/cjm0423/2025SW/tree/dev) · [프로필로 돌아가기](https://github.com/hwisu-jung)

## 시스템 아키텍처

홈은 사용자 조건으로 추천 점수를 계산하고, 챗봇은 정책 후보로 Gemini 추천 응답을 만듭니다.

![시스템 아키텍처 구조도](docs/images/architecture.png)

**코드 확인:** [정책 수집·저장](app/src/main/java/com/example/exitsw/WelfareApiToFirebase.kt) · [홈·지역 목록 및 추천 점수](app/src/main/java/com/example/exitsw/main/MainViewModel.kt) · [챗봇 추천](app/src/main/java/com/example/exitsw/fragment_chatbot.kt)

## 제 역할과 변경 기록

복지로 API에서 받아온 정책이 앱의 홈·지역별 목록에 표시되도록 연결했습니다.

| 담당 | 작업 | 확인 링크 |
| --- | --- | --- |
| 공공 API 연동 | 복지로 응답의 필드명 불일치로 정책 값이 비어 오던 파싱 오류 수정 | [API 연동 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/24f6052e8fc2b62bd69707e677f080ae1f4d1421) |
| Firestore | 정책 정보의 저장 형식과 관련 오류 수정 | [Firestore 모델 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/a8c7342c39076d744a8eaa4f288c16cf1d45ee77) |
| 앱 데이터 연결 | 홈 화면에 정책 데이터를 연결하고 지역별 목록에 결과가 표시되는 방식 개선 | [홈 API 연동](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4) · [지역별 정책 흐름](https://github.com/hwisu-jung/welfare-policy-app/commit/9850b68f525aae12b553c520ed1d9eb48da8dc89) |

### 트러블슈팅: 응답 필드명이 달라 목록이 비던 문제

- **문제** — 복지로 응답은 `servNm`·`servId`·`ctpvNm`처럼 줄인 필드명으로 내려오는데, 처음 만든 DTO는 `serviceName`·`region` 같은 읽기 쉬운 이름을 쓰고 있었습니다. 그대로 두면 정책 이름·지역·요약이 모두 비어 들어와 홈 카드가 빈 채로 나오고, 지역별 정책 개수도 전부 0으로 표시됩니다.
- **해결** — 응답에 실제로 내려오는 필드명을 코드와 대조해 `@SerializedName`으로 매핑을 맞추고, 한 번에 받아올 양을 정하는 `numOfRows`도 함께 넘기도록 고쳤습니다.
- **결과** — 정책 이름·지역·요약이 빈 값 없이 들어오고, 지역별 정책 개수도 0이 아닌 값으로 집계됩니다. ([변경 커밋](https://github.com/hwisu-jung/welfare-policy-app/commit/24f6052e8fc2b62bd69707e677f080ae1f4d1421))

## 시연 화면

<img src="docs/images/policy-recommendation-demo.png" alt="사용자 조건에 따른 정책 후보와 추천 이유" width="280">

## 성과와 소스

- 삼육대학교 **2025학년도 SW프로젝트 경진대회 최우수상**.
- 팀 원본을 포크한 저장소로, 작성자와 변경 이력을 보존했습니다. 앱의 추천과 실제 신청 자격은 별개입니다.
