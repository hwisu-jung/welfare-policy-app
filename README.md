# 맞춤형 복지정책 추천 앱

전국 17개 시·도의 복지서비스 중 내 조건에 맞는 정책 후보와 추천 이유를 보여주는 Android 앱입니다.

**팀 비상구V2 · 정휘수(백엔드·데이터 연동) · 2025**  
[팀 원본 저장소](https://github.com/cjm0423/2025SW/tree/dev) · [프로필로 돌아가기](https://github.com/hwisu-jung)

## 시연 화면

<img src="docs/images/policy-recommendation-demo.png" alt="사용자 조건에 따른 정책 후보와 추천 이유" width="320">

경진대회 시연 화면입니다. 예시 조건을 입력하면 정책 후보와 추천 이유를 함께 보여줍니다.

## 제 역할과 변경 기록

제가 맡은 부분은 **공공 API에서 받아온 정책이 앱의 목록에 표시되도록 연결하는 일**이었습니다. [홈 화면에 정책 데이터를 연결한 코드 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4)에서 실제 변경을 먼저 확인할 수 있습니다.

| 담당 | 작업 | 확인 링크 |
| --- | --- | --- |
| 공공 API 연동 | 복지로 API에서 정책을 불러오고 응답을 읽는 과정의 오류 수정 | [API 연동 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/24f6052e8fc2b62bd69707e677f080ae1f4d1421) |
| Firestore | 정책 정보의 저장 형식과 관련 오류 수정 | [Firestore 모델 변경](https://github.com/hwisu-jung/welfare-policy-app/commit/a8c7342c39076d744a8eaa4f288c16cf1d45ee77) |
| 앱 데이터 연결 | 홈 화면에 정책 데이터를 연결하고 지역별 목록에 결과가 표시되는 방식 개선 | [홈 API 연동](https://github.com/hwisu-jung/welfare-policy-app/commit/0851f541e48aa373f104dd47ba3a6cf2981c66a4) · [지역별 정책 흐름](https://github.com/hwisu-jung/welfare-policy-app/commit/9850b68f525aae12b553c520ed1d9eb48da8dc89) |

## 시스템 아키텍처

정책을 가져와 저장하는 흐름은 공통이고, **홈 추천과 챗봇 추천은 서로 다른 방식**으로 동작합니다.

```mermaid
flowchart TD
    API["복지로 공공데이터 기반 정책 API"]
    SYNC["Android · Retrofit으로 지역별 정책 수집"]
    STORE[("Firestore · 정책 데이터")]
    HOME["홈 · 사용자 조건에 따라 정책 점수 계산"]
    REGION["지역별 목록 · 정책 조회"]
    CHAT["챗봇 · 사용자 질문과 정책 후보"]
    AI["Gemini API · 챗봇 추천 응답 생성"]
    RESULT["챗봇 · 추천 카드와 정책 상세 연결"]

    API --> SYNC
    SYNC -->|"정책 정보 변환 후 저장"| STORE
    STORE --> HOME
    STORE --> REGION
    STORE --> CHAT
    CHAT --> AI
    AI --> RESULT
```

**코드 확인:** [정책 수집·저장](app/src/main/java/com/example/exitsw/WelfareApiToFirebase.kt) · [홈·지역 목록 및 추천 점수](app/src/main/java/com/example/exitsw/main/MainViewModel.kt) · [챗봇 추천](app/src/main/java/com/example/exitsw/fragment_chatbot.kt)

## 정책을 가져와 추천하기까지

1. 복지로 공공 API에서 정책을 읽고, 앱이 사용하는 정책 정보로 정리합니다.
2. 정책 데이터를 Firestore에 저장하고, 홈과 지역별 목록에서 조회합니다.
3. 연령·성별·지역·소득분위 등 사용자 조건과 정책 후보를 Gemini에 전달해 추천을 생성합니다. 추천은 탐색을 돕기 위한 것이고 실제 신청 자격은 원 공고에서 확인합니다.

## 설계에서 중요했던 선택

- **원문과 추천을 분리했습니다.** 정책의 출처는 공공데이터이고, AI는 가져온 정책 중에서 후보와 추천 이유를 설명합니다. 실제 신청 자격을 판정하지는 않습니다.
- **정책을 불러오지 못한 경우와 조건에 맞는 정책이 없는 경우를 구분했습니다.** 화면에서 두 상황이 다르게 표시되도록 했습니다.
- **캐시는 이전에 조회한 데이터를 다시 쓰는 용도입니다.** OkHttp 캐시를 적용했지만, 캐시가 없는 상태에서 처음부터 모든 기능이 오프라인으로 작동하는 것은 아닙니다.

## 결과와 소스

- **2025학년도 SW프로젝트 경진대회 최우수상**, 삼육대학교 SW중심대학사업단
- 기술: Retrofit, OkHttp, Firestore, Gemini API
- 이 저장소는 팀 원본을 복제한 GitHub 포크로, 작성자와 변경 이력을 그대로 보존합니다. 위 표에는 제가 맡았던 변경만 정리했습니다.

## 코드 둘러보기

- [공공 API 요청 정의](app/src/main/java/com/example/exitsw/network/WelfareApiService.kt)
- [정책 목록을 불러오는 코드](app/src/main/java/com/example/exitsw/data/PolicyRepository.kt)
- [Firestore에 정책을 저장하는 코드](app/src/main/java/com/example/exitsw/repository/FirebaseRepository.kt)

앱을 실행하지 않아도 위 파일과 변경 기록에서 제가 맡은 작업을 확인할 수 있습니다.
