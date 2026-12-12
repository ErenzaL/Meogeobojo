<p align="center"><img src="assets/icon/app_icon.png" width="105" alt="먹어보조 앱 아이콘"></p>

# 먹어보조 (Meogeobojo)

**대학생을 위한 맞춤형 맛집 추천 및 학식 정보 서비스**

천안·아산 지역 대학생이 예산, 거리, 음식 취향과 식사 상황에 맞는 식당을 쉽게 찾도록 돕는 캡스톤디자인 프로젝트입니다. 학생용 Flutter 앱과 운영자용 React 관리자 페이지로 구성되어 있습니다.

[학생용 웹 앱](https://meogeobojo.onrender.com) · [관리자 페이지](https://meogeobojo-admin.onrender.com) (관리자 계정 필요)

## 1. 주요 기능 및 서비스 화면

| 기능 | 설명 |
| --- | --- |
| 홈 및 맞춤 추천 | 선호 음식, 거리, 예산 등 사용자 조건에 따른 추천 |
| 지도 및 검색 | 대학 주변 식당·카페 검색 및 위치 확인 |
| 학식 | 식당별 일일 학식 메뉴 확인 |
| AI 챗봇 | 자연어로 식사 조건을 입력하고 추천 결과 확인 |
| 즐겨찾기·식사 기록 | 방문 기록, 즐겨찾기 및 학생 리뷰 |
| 다국어 | 한국어·영어·중국어 지원 |
| 관리자 | 대학·식당·메뉴·학식·공지·리뷰 관리 |

<!-- 실제 화면 캡처를 docs/screenshots/에 추가한 후 아래 예시를 활성화하세요.
<table>
<tr><th>홈</th><th>지도</th><th>맞춤 추천</th></tr>
<tr>
<td><img src="docs/screenshots/home.png" width="220" alt="홈"></td>
<td><img src="docs/screenshots/map.png" width="220" alt="지도"></td>
<td><img src="docs/screenshots/recommendation.png" width="220" alt="맞춤 추천"></td>
</tr>
<tr><th>AI 챗봇</th><th>학식</th><th>식당 상세</th></tr>
<tr>
<td><img src="docs/screenshots/chat.png" width="220" alt="AI 챗봇"></td>
<td><img src="docs/screenshots/cafeteria.png" width="220" alt="학식"></td>
<td><img src="docs/screenshots/restaurant.png" width="220" alt="식당 상세"></td>
</tr>
</table>
<img src="docs/screenshots/admin.png" width="850" alt="관리자 대시보드">
-->
실제 서비스 화면은 위 웹 앱 링크에서 확인할 수 있습니다.

## 2. 기술 스택 및 시스템 구성

| 구분 | 기술 |
| --- | --- |
| 학생용 앱 | Flutter / Dart (^3.13.7), Riverpod |
| 관리자 | React, TypeScript |
| 백엔드·DB | Supabase, PostgreSQL, Auth, RLS, Edge Functions (Deno) |
| 추천 | Dart 기반 규칙·점수 기반 랭킹, Python FastAPI (실험용 API) |
| AI | Google Gemini API (서버 환경변수로 모델 선택) |
| 위치·검색 | Kakao Maps SDK, Kakao Local API |
| 배포 | Render Static Sites |

```mermaid
flowchart TD
    A["Flutter 학생 앱"] --> B["Supabase Auth / PostgreSQL / RLS"]
    C["React 관리자"] --> B
    A --> D["Dart 추천 필터·랭킹"]
    B --> D
    A --> E["Supabase Edge Functions"]
    C --> E
    E --> F["Kakao Local API"]
    E --> G["Gemini API"]
    G --> E
    E --> A
    H["FastAPI 추천 API: 실험용 mock"] 
```

FastAPI는 별도의 실험용 인터페이스이며 실제 학습 모델이 연결된 운영 추천 서버가 아닙니다.

## 3. 데이터 수집 및 추천 방식

| 데이터 | 출처 및 처리 |
| --- | --- |
| 식당·카페 | Kakao Local API 실시간 검색. 관리자 수집은 대학 중심 좌표 및 반경 기반의 적응형 격자 탐색, 페이지 조회, 거리 필터링, 장소 ID 중복 제거 수행 |
| 대학·식당·메뉴 정보 | Supabase 및 관리자 등록·관리 |
| 학식 | CSV 양식 기반 입력 및 가져오기 |
| 사용자 선호·리뷰 | 서비스 내 사용자 입력, DB 접근은 RLS 정책 적용 |

수집 코드: [kakaoScan.ts](admin/src/features/restaurants/kakaoScan.ts), [admin_kakao_search](supabase/functions/admin_kakao_search/), [학식 CSV importer](supabase/cafeteria/import_cafeteria_csv.py). Kakao 검색 결과의 영구 저장·재배포는 제한하며, 즐겨찾기는 Kakao 장소 ID를 사용합니다.

**추천 알고리즘:** 사용자 조건으로 후보를 필터링하고 음식 선호(C), 정규화된 거리(D), 리뷰 신호(R)를 이용하여 순위를 계산합니다.

- V1 = 0.5 × C + 0.5 × D (음식 선호 미선택 시 D)
- V3 = clip(V1 + 0.2 × R, 0, 1)
- 리뷰 신호는 시간 감쇠 및 전체 평균으로의 보정을 적용합니다. 리뷰가 없는 경우 R = 0.

[추천 점수 구현](lib/features/recommendation/recommendation_score.dart) · [추천 모듈](lib/features/recommendation/)

**AI 챗봇:** Gemini로 자연어 요청을 구조화된 선호 조건으로 해석하고 추천 결과를 설명합니다. 실제 후보 식당과 확인된 정보를 바탕으로 설명하며, 추천 순위 자체는 별도의 규칙 기반 로직으로 계산합니다. 모델명은 `GEMINI_MODEL`로 설정하며 저장소에서 운영 모델의 정확한 버전은 확인할 수 없습니다. 프롬프트와 응답 스키마는 [core.ts](supabase/functions/ai-restaurant-chat/core.ts)에 포함되어 있습니다.

## 4. 소스코드 구성

```text
Meogeobojo/
├── lib/                 # Flutter 앱, 추천·챗봇·지도·학식
├── assets/              # 앱 이미지 및 리소스
├── admin/               # React 관리자 및 테스트 fixture
├── recommendation-api/  # FastAPI 실험용 추천 API
├── supabase/
│   ├── migrations/      # DB 스키마, RLS, RPC
│   ├── functions/       # Edge Functions
│   ├── cafeteria/       # 학식 CSV 양식·예제·importer
│   └── tests/           # DB 테스트
├── scripts/             # 빌드·배포·검증 및 데이터 처리 도구
├── test/                # Flutter 테스트
├── .env.example         # 클라이언트 환경변수 예시
└── render.yaml           # Render 배포 설정
```

DB 설정과 마이그레이션: [supabase/README.md](supabase/README.md). 학식 데이터 예제와 사용법: [supabase/cafeteria/README.md](supabase/cafeteria/README.md).

## 5. 설치 및 실행 방법

필요 환경: Flutter SDK (Dart ^3.13.7 호환), Node.js 22, Supabase 프로젝트, Kakao Developers 앱. 실험용 API 실행에는 Python 환경이 추가로 필요합니다.

```bash
git clone https://github.com/ErenzaL/Meogeobojo.git
cd Meogeobojo
cp .env.example .env
flutter pub get
```

루트 `.env`에 Supabase URL 및 publishable key, 플랫폼에 맞는 Kakao native/JavaScript key를 설정합니다. 웹 지도는 Kakao에 도메인을 등록해야 합니다.

**백엔드:** [Supabase 설정 안내](supabase/README.md)에 따라 SQL 마이그레이션을 순서대로 적용하고 필요한 Edge Functions 및 인증 설정을 구성합니다. 기존 `search_restaurants` 함수는 저장소 밖에서 배포되어 해당 소스가 별도로 필요합니다. 학식은 [CSV import 안내](supabase/cafeteria/README.md)를 참고합니다.

```bash
# 학생 앱
flutter run

# 관리자 (별도 터미널)
cd admin
cp .env.example .env
# VITE_SUPABASE_URL 및 VITE_SUPABASE_ANON_KEY 설정
npm ci
npm run dev
```

<details>
<summary>실험용 FastAPI 실행 (실제 학습 모델 미연결)</summary>

```bash
cd recommendation-api
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

`/health`로 상태를 확인할 수 있습니다. `/v1/recommend`는 기본 503을 반환하며, 테스트 목적으로만 `ENABLE_MOCK_MODEL=true`를 설정하면 입력 후보 순서를 그대로 반환합니다.

</details>

## 6. 환경변수 및 보안

- Flutter: [환경변수 예시](.env.example), React: [admin/.env.example](admin/.env.example). 클라이언트에 공개 가능한 키만 사용합니다.
- 서버 전용: `KAKAO_REST_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL` 등은 Supabase Edge Function Secrets에서 관리합니다. Service Role 키는 서버에만 사용합니다.
- 실제 `.env`, 사용자 정보, 운영 DB 덤프와 비밀 키는 제출물에서 제외합니다. Git 이력도 별도 점검이 필요합니다.

## 7. 테스트

```bash
flutter test
flutter analyze
cd admin && npm ci && npm test
```

DB 테스트는 [supabase/tests/run_local.sh](supabase/tests/run_local.sh), Edge Function 테스트는 각 함수의 `core_test.ts`를 참고합니다. 테스트 파일은 저장소에 포함되어 있으며 현재 환경에서의 전체 테스트 통과를 보장하는 것은 아닙니다.

## 8. 한계 및 후속 고도화

| 현재 한계 | 개선 방향 |
| --- | --- |
| 규칙 기반 추천, FastAPI 학습 모델 미연결 | 실제 사용자 피드백을 활용한 랭킹 모델 학습·평가 |
| 기존 학생용 검색 함수 소스 미포함, 페이지·반경 제어 제한 | 서버 함수 소스 관리 및 검색 개선 |
| Gemini 사용량 및 응답 지연 의존 | 응답 품질 평가, 비용 및 장애 대응 |
| 커뮤니티(밥수다) 미완성 | 커뮤니티 기능 및 운영 정책 개발 |
| 대학별 메뉴·리뷰 데이터 품질 차이 | 데이터 검증 및 업데이트 체계 강화 |

## License

[MIT License](LICENSE).
