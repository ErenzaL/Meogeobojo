<div align="center">

<img src="assets/icon/app_icon.png" width="110" alt="먹어보조 앱 아이콘">

# 먹어보조

**"오늘 뭐 먹지?"를 예산과 걸어갈 거리로 바로 답해 주는 대학생 맛집 가이드**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?logo=googlegemini&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

[**웹에서 바로 써 보기**](https://meogeobojo.onrender.com) · [관리자 대시보드](https://meogeobojo-admin.onrender.com)

</div>

## 소개

먹어보조는 한 끼 예산, 걸어갈 시간, 음식 종류를 고르면 **그 조건을 실제로 만족하는 학교 앞 식당만** 골라 순위를 매겨 주는 서비스입니다. 말로 물어보면 AI 챗봇이 같은 기준으로 추천합니다.

- 예산은 평균가가 아니라 **실제 메뉴 가격**으로 판단하고, 모르는 정보는 추측하지 않습니다.
- 메뉴·가격·학식은 운영진이 확인한 뒤 게시합니다.
- 현재 순천향대학교 주변 식당을 제공하며, 한국어·영어·중국어를 지원합니다.

## 화면

<table>
<tr>
<td align="center" valign="top"><img src="docs/screenshots/mobile/home.png" width="230" alt="홈"><br><b>홈</b><br>음식 종류·예산·거리를 고르고 바로 추천</td>
<td align="center" valign="top"><img src="docs/screenshots/mobile/recommendation.png" width="230" alt="맞춤 추천"><br><b>맞춤 추천</b><br>조건에 맞는 Top 3와 추천 근거</td>
<td align="center" valign="top"><img src="docs/screenshots/mobile/chatbot.png" width="230" alt="AI 챗봇"><br><b>AI 챗봇</b><br>말로 묻고 실제 식당 카드로 답변</td>
</tr>
<tr>
<td align="center" valign="top"><img src="docs/screenshots/mobile/map.png" width="230" alt="지도"><br><b>지도</b><br>주변 식당과 예상 도보 시간</td>
<td align="center" valign="top"><img src="docs/screenshots/mobile/restaurant-detail.png" width="230" alt="식당 상세"><br><b>식당 상세</b><br>메뉴·가격·리뷰·길찾기</td>
<td align="center" valign="top"><img src="docs/screenshots/mobile/cafeteria.png" width="230" alt="학식"><br><b>학식</b><br>요일·식사별 메뉴와 가격</td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><img src="docs/screenshots/highlights/budget-filter.png" width="400" alt="예산 필터"><br><b>예산 필터</b>: 고르는 즉시 조건에 맞는 식당 수를 보여 줍니다.</td>
<td align="center" valign="top"><img src="docs/screenshots/highlights/chatbot-result.png" width="400" alt="챗봇 답변"><br><b>AI 챗봇</b>: 첫 문장에서 바로 답하고, 가격·거리는 DB와 대조한 값만 씁니다.</td>
</tr>
</table>

그 밖에 즐겨찾기, 리뷰, 사진 제보, 미션·포인트, 식사 기록, 다크 모드를 제공합니다.

## 관리자 대시보드

운영진은 식당·메뉴·사진·학식·공지·리뷰·미션을 관리합니다. 모든 변경은 **초안 → 미리보기 → 게시(또는 예약 게시)** 순서를 거치고, 이력과 감사 로그가 남습니다.

<img src="docs/screenshots/admin/restaurants.png" width="100%" alt="관리자 식당 관리">

<sub>샘플 데이터로 실행한 화면입니다.</sub>

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 앱 | Flutter 3.47, Riverpod, Kakao Maps SDK |
| 관리자 | React 19, TypeScript, Vite, TanStack Query, Tailwind CSS |
| 백엔드 · DB | Supabase (PostgreSQL, RLS, Auth, Storage, Realtime, Edge Functions) |
| AI | Google Gemini API |
| 외부 API | Kakao Local API, 카카오 로그인 |
| 배포 | Render (웹·관리자), Supabase |

## 구조

```mermaid
flowchart LR
    APP["Flutter 앱<br/>추천 엔진 내장"] --> SB[("Supabase<br/>PostgreSQL · RLS · Auth<br/>Realtime · Storage")]
    ADMIN["React 관리자"] --> SB
    APP --> EF["Edge Functions"]
    ADMIN --> EF
    EF --> KL["Kakao Local API"]
    EF --> GM["Gemini API"]
    APP --> KM["Kakao Maps SDK"]
```

- 별도 서버 없이 Supabase를 씁니다. 권한은 DB의 **RLS 정책**이 검사하고, 비밀 키가 필요한 호출(카카오 검색, Gemini)만 Edge Function이 맡습니다.
- 관리자가 게시하면 **Realtime**으로 실행 중인 앱에 바로 반영됩니다.

## 추천과 AI

**추천 엔진 (규칙 기반, 앱 안에서 계산)**

1. 조건을 어기는 식당은 제외합니다 (반경 밖, 예산 초과, 영업 종료).
2. 남은 식당에 점수를 매깁니다.

```
V1 = 0.5 × 음식 취향 일치 + 0.5 × 거리 점수
V3 = V1 + 0.2 × 리뷰 신호   (0~1로 제한)
```

리뷰 신호는 최근 리뷰를 더 반영하고, 리뷰가 적은 식당은 전체 평균 쪽으로 보정합니다. 같은 조건이면 항상 같은 순서가 나옵니다.

**AI 챗봇 (Gemini)**

- Gemini는 질문을 조건(예: 예산 10,000원, 국물 요리)으로 바꾸고 답변 문장을 씁니다. **식당 선택은 위 추천 엔진이** 합니다.
- 답변 속 가격·거리가 DB와 다르면 그 문장은 버립니다.
- 프롬프트와 모델 설정: `supabase/functions/ai-restaurant-chat/core.ts`. 모델명은 서버 환경변수 `GEMINI_MODEL`로 지정합니다.

학습된 머신러닝 모델은 아직 없습니다. `recommendation-api/`(FastAPI)는 앞으로를 위한 실험용 골격입니다.

## 데이터

- **식당:** 관리자 화면에서 캠퍼스 반경을 격자로 나눠 Kakao Local API로 검색하고, 거리·중복을 걸러 후보를 고릅니다. DB에는 카카오 장소 ID와 이름만 저장하고, 메뉴·가격·사진은 운영진이 직접 입력합니다.
- **학식:** 확인된 식단을 CSV로 가져옵니다 (`supabase/cafeteria/`).
- **리뷰:** 학생 리뷰와, CSV로 가져온 외부 리뷰를 함께 사용합니다.

## 실행 방법

필요한 것: Flutter 3.47, Node.js 22, Supabase CLI, 카카오 앱 키, Gemini API 키

```bash
git clone https://github.com/ErenzaL/Meogeobojo.git && cd Meogeobojo

# 1. Supabase: DB 스키마 적용, 서버 비밀 값, Edge Function 배포
supabase link --project-ref <project-ref>
supabase db push
cp supabase/functions/.env.example supabase/functions/.env   # 값 입력 (커밋 금지)
supabase secrets set --env-file supabase/functions/.env
supabase functions deploy ai-restaurant-chat --no-verify-jwt
supabase functions deploy resolve_places --no-verify-jwt
supabase functions deploy admin_kakao_search

# 2. 앱
cp .env.example .env          # SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, KAKAO_NATIVE_APP_KEY
flutter pub get && flutter run

# 3. 관리자
cd admin && cp .env.example .env && npm ci && npm run dev
```

<details>
<summary>테스트 · 배포 빌드</summary>

```bash
flutter test                                   # 앱
cd admin && npm test                           # 관리자
cd supabase/functions/ai-restaurant-chat && deno task test   # Edge Function
bash scripts/render_build.sh                   # 웹 배포 빌드 (Render)
bash scripts/build_android_release.sh          # Android 릴리스 APK
```

첫 최고 관리자는 SQL 에디터에서 지정합니다: `insert into public.admin_roles (user_id, role) select id, 'super_admin' from auth.users where email = 'you@example.com';`

</details>

## 외부 API · 환경변수

| 서비스 | 용도 | 설정 |
| --- | --- | --- |
| Supabase | DB, 인증, 저장소 | 앱 `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` / 관리자 `VITE_SUPABASE_*` |
| Kakao Maps SDK | 지도 | `KAKAO_NATIVE_APP_KEY`(앱), `KAKAO_JAVASCRIPT_KEY`(웹) |
| Kakao Local API | 식당 검색 | `KAKAO_REST_API_KEY` (서버 전용) |
| Google Gemini | AI 챗봇 | `GEMINI_API_KEY`, `GEMINI_MODEL` (서버 전용) |

앱과 관리자에는 공개 키만 들어갑니다. 서버 전용 키는 Supabase 비밀 값으로만 보관합니다. 템플릿: [`.env.example`](.env.example), [`admin/.env.example`](admin/.env.example), [`supabase/functions/.env.example`](supabase/functions/.env.example)

## 프로젝트 구조

```text
lib/                  Flutter 앱 (기능별 모듈)
admin/                React 관리자
supabase/migrations/  DB 스키마 · RLS · SQL 함수
supabase/functions/   Edge Functions (AI 챗봇, 카카오 검색)
supabase/cafeteria/   학식 CSV 가져오기
recommendation-api/   FastAPI 추천 API (실험용)
scripts/              빌드 · 점검 스크립트
test/                 Flutter 테스트
```

## 알려진 한계와 로드맵

| 현재 | 다음 단계 |
| --- | --- |
| 추천 가중치를 사용자 데이터로 검증하지 않았고, 거리는 직선거리 기준 | 사용 로그로 순위 평가, 도보 경로 반영 |
| 학습된 추천 모델 없음 (FastAPI는 모의 응답) | 데이터가 쌓이면 모델 학습 |
| 메뉴·가격·영업시간 정보가 없는 식당이 많음 | 정기 재검증, 사장님·학생 제보 |
| 외부 리뷰의 재사용 권리 확인 필요 | 학생 리뷰 중심으로 전환 |
| AI 답변은 Gemini를 두 번 호출해 몇 초 걸릴 수 있음 | 응답 속도 개선 |
| 계정 삭제 기능 없음, 커뮤니티(밥수다) 준비 중 | 기능 구현 |
| 모니터링·자동 배포 없음, DB 리전이 유럽 | 모니터링 도입, 서울 리전 이전 |

<div align="center">

<img src="assets/images/mascot/mascot_default_standing.png" width="80" alt="먹어보조 마스코트">

<sub>© 2026 먹어보조 · <a href="LICENSE">MIT License</a></sub>

</div>
