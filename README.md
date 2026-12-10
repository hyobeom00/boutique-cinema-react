# Boutique Cinema (Frontend)

영화 예매, 상영관 안내, 고객센터(공지사항·1:1 문의), 마이페이지, 관리자 운영 기능을 제공하는 **Boutique Cinema** 팀 프로젝트의 **React SPA 프론트엔드**입니다.

- **개발 기간**: 2024.08 ~ 2024.11 (5인 팀 프로젝트)
- **Backend 저장소**: [boutique-cinema-springboot](https://github.com/jjanggu1234/boutique-cinema-springboot)
- **원본 팀 저장소**: [Boutique-Cinema/boutique-cinema-react](https://github.com/Boutique-Cinema/boutique-cinema-react)

---

## 🛠️ 기술 스택

- **Core**: React 18, JavaScript (ES6+), React Router v6
- **State & Auth**: Redux Toolkit (`loginSlice`), React Cookie (`cookieUtil`), Axios (`jwtAxios` 인터셉터)
- **UI & Styling**: Tailwind CSS, MUI (`@mui/material`), Ant Design (`antd`), React Icons
- **Feature Libraries**: React Paginate, React Calendar, React Hook Form, Toss Payments SDK (`@tosspayments/tosspayments-sdk`)

---

## 🏗️ 프론트엔드 구조 및 JWT 통신 흐름

```text
React Pages / Components
   ├─ Layout 분리: BasicLayout (사용자) / AdminLayout (관리자)
   ├─ 상태 관리: Redux Toolkit (loginSlice) + Cookie (member 토큰 보관)
   └─ API 계층 (src/api/*) ──▶ jwtAxios (src/util/jwtUtil.js)
                                  ├─ [Request Interceptor] Cookie의 Access Token을 Bearer 헤더에 자동 주입
                                  └─ [Response Interceptor] ERROR_ACCESS_TOKEN 감지 시
                                     /api/member/refresh로 토큰 재발급 → Cookie 갱신 → 원래 요청 자동 재시도
```

---

## 🗺️ 주요 화면 및 라우팅 구성

| 영역 | 주요 라우트 | 주요 기능 |
|---|---|---|
| **메인·안내** | `/`, `/info`, `/greeting`, `/theater`, `/couple`, `/terms`, `/privacy`, `/screenrule` | 인기순·최신순 영화 노출, 영화 검색, 상영관(일반관·커플관)·회사 소개, 약관·스크린 배정 기준 |
| **영화** | `/movie/list`, `/movie/:movieNum` | 영화 포스터 목록, 검색 결과 연동, 페이지네이션, 영화 상세 정보 및 관람평 리스트 |
| **예매·결제** | `/reserve`, `/seat`, `/success`, `/fail` | 상영 날짜·회차·좌석 선택, Toss Payments 결제 연동 |
| **회원·마이페이지** | `/member/login`, `/member/join`, `/member/find_info`, `/mypage`, `/reserve`, `/cancel`, `/review` | 로그인·회원가입·계정 찾기, 예매/취소 내역, 관람평 작성, 티켓 이미지 검증 UI |
| **고객센터** | `/support/notice`, `/support/notice/:nnum`, `/support/qna`, `/support/qna/detail/:qNum`, `/support/qna/register` | 공지사항 목록·상세 조회, 1:1 문의 목록·상세·등록 |
| **관리자 (`/admin`)** | `/admin/member`, `/admin/movie/list`, `/admin/reserve`, `/admin/support/notice` | 회원 조회·검색, 영화 등록·수정·삭제, 예매 관리, 공지사항 CRUD |

---

## 📂 디렉터리 구조

```text
src/
├── api/          # 도메인별 API 클라이언트 (membersApi, movieApi, noticeApi, qnaApi, reservationApi)
├── components/   # common, layouts, mypage, reservation, python(AI 티켓 검증)
├── hook/         # useCustomLogin (인증·라우팅 커스텀 훅)
├── layouts/      # BasicLayout(사용자), AdminLayout(관리자)
├── pages/        # MainPage, movie, reservation, mypage, support, member, info, greeting, admin
├── routes/       # 도메인별 중첩 라우터 (router, movieRouter, reservationRouter, supportRouter, admin*Router)
├── slice/        # Redux Toolkit 상태 슬라이스 (loginSlice)
└── util/         # jwtUtil(Axios 인터셉터), cookieUtil, dateFormatUtil, reservationUtil
```

---

## 👨‍💻 본인 담당 및 프론트엔드 구현 상세 (이효범 / `jjanggu1234`, 31 commits)

- **메인 페이지 데이터 정렬 및 중복 영화 필터링 (`MainPage.jsx`, `#50`)**
  - 영화 목록·예매 목록 API를 연동해 **인기순(취소되지 않은 예매 건수 집계)**과 **최신순(`movieStartDate` 개봉일 역순)** 섹션 구현
  - 동일 영화가 여러 상영관·회차로 등록되어 메인에 중복 표시되던 문제를 `korTitle` 기준 중복 제거 로직으로 해결
- **영화 검색·포스터 목록 페이지네이션·상세/관람평 연동 (`#12`, `#59`)**
  - 상단 검색 입력을 영화 목록 페이지와 연동해 검색 결과 화면 출력 구현
  - 영화 포스터 이미지 출력 및 `react-paginate` 기반 페이지네이션 적용
  - 영화 상세 페이지 및 해당 영화의 관람평 리스트 API 연동
- **사용자·관리자 고객센터 전체 연동 및 JWT 적용 (`#23`, `#64`)**
  - 사용자 공지사항 목록·상세 페이지 및 공지사항/1:1 문의 사이드바 네비게이션 구현
  - 관리자 공지사항(목록·상세) 페이지 구현 및 관리자 API 호출(`noticeApi`, `adminReservation`)에 `jwtAxios` 적용
- **공통 네비게이션 및 브랜드 안내 페이지 구현 (`#37`)**
  - 상·하단 메뉴, 상영관 소개(일반관·커플관), 스크린 배정 기준, 회사 소개, 이용약관·개인정보취급방침 페이지 구현

---

## ▶️ 실행 방법

> 백엔드 서버(`boutique-cinema-springboot`)를 먼저 실행한 뒤 프론트엔드 개발 서버를 시작합니다.

```bash
npm install
npm start
```
