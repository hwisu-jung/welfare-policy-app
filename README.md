# 맞춤형 복지정책 추천 앱

전국 17개 시·도의 복지서비스를 찾아보고, 사용자 조건에 맞는 정책 후보와 추천 이유를 확인하는 Android 팀 프로젝트입니다.

**팀 비상구V2 · 정휘수(백엔드·데이터 연동) · 2025**  
[팀 원본 저장소](https://github.com/cjm0423/2025SW/tree/dev) · [프로필로 돌아가기](https://github.com/hwisu-jung)

## 시연 화면

<img src="docs/images/policy-recommendation-demo.png" alt="사용자 조건에 따른 정책 후보와 추천 이유" width="320">

경진대회 시연 화면입니다. 예시 조건을 입력하면 정책 후보와 추천 이유를 함께 보여줍니다.

## 제 역할과 변경 기록

제가 맡은 부분은 **공공 API에서 받아온 정책이 앱의 목록에 표시되도록 연결하는 일**이었습니다. [홈 화면 API 연동 커밋](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4)에서 실제 변경을 먼저 확인할 수 있습니다.

| 담당 | 작업 | 확인 링크 |
| --- | --- | --- |
| 공공 API 연동 | 복지정책 API 요청과 응답 파싱 오류 수정 | [API 연동 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/24f6052e8fc2b62bd69707e677f080ae1f4d1421) |
| Firestore | 정책 데이터를 저장하는 모델 개편 및 관련 오류 수정 | [Firestore 모델 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/a8c7342c39076d744a8eaa4f288c16cf1d45ee77) |
| 앱 데이터 연결 | 홈 화면에 API 결과를 연결하고, 지역별 목록의 데이터 흐름과 표시 상태 개선 | [홈 API 연동](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4) · [지역별 정책 흐름](https://github.com/hwisu-jung/welfare-policy-app/commit/9850b68f525aae12b553c520ed1d9eb48da8dc89) |

## 데이터는 어떻게 흐르나요?

1. 복지로 공공 API에서 정책을 읽고, 앱이 사용하는 정책 정보로 정리합니다.
2. 정책 데이터를 Firestore에 저장하고, 홈과 지역별 목록에서 조회합니다.
3. 연령·성별·지역·소득분위 등 사용자 조건과 정책 후보를 Gemini에 전달해 추천을 생성합니다. 추천은 탐색을 돕기 위한 것이고 실제 신청 자격은 원 공고에서 확인합니다.

## 설계에서 중요했던 선택

- **원문과 추천을 분리했습니다.** 정책의 출처는 공공데이터이고, AI는 정해진 후보를 설명하는 역할입니다. 새 정책이나 자격 판정을 만들어내는 구조로 소개하지 않습니다.
- **조회 실패와 결과 없음은 다른 상태입니다.** 데이터 표시를 따로 처리해 정책이 없는 상황과 요청에 실패한 상황을 구분하기 쉽게 했습니다.
- **캐시는 이전에 조회한 데이터를 다시 쓰는 용도입니다.** OkHttp 캐시를 적용했지만, 캐시가 없는 상태에서 처음부터 모든 기능이 오프라인으로 작동하는 것은 아닙니다.

## 결과와 소스

- **2025학년도 SW프로젝트 경진대회 최우수상**, 삼육대학교 SW중심대학사업단
- 기술: Retrofit, OkHttp, Firestore, Gemini API
- 위 링크는 원본 저장소의 실제 변경 기록입니다. 이 저장소는 팀 원본의 GitHub 포크입니다. 원본과 작성자 이력을 유지하며, 위 표는 정휘수가 담당한 변경만 정리합니다.

## 코드 둘러보기

- [공공 API 요청 정의](app/src/main/java/com/example/exitsw/network/WelfareApiService.kt)
- [정책 조회 저장소](app/src/main/java/com/example/exitsw/data/PolicyRepository.kt)
- [Firestore 저장소](app/src/main/java/com/example/exitsw/repository/FirebaseRepository.kt)

코드를 확인할 때는 위 파일과 기여 커밋부터 보는 것이 좋습니다. 팀의 서비스 설정으로 앱을 실행할 필요는 없습니다.
