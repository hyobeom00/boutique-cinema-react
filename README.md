# Boutique Cinema (Frontend)

영화 예매, 상영관 안내, 고객센터(공지사항·1:1 문의), 마이페이지, 관리자 운영 기능을 제공하는 **Boutique Cinema** 팀 프로젝트의 React 프론트엔드 저장소입니다.

- **개발 기간**: 2024.08 ~ 2024.11 (5인 팀 프로젝트)
- **Backend 저장소**: [boutique-cinema-springboot](https://github.com/jjanggu1234/boutique-cinema-springboot)
- **원본 팀 저장소**: [Boutique-Cinema/boutique-cinema-react](https://github.com/Boutique-Cinema/boutique-cinema-react)

---

## 🛠️ 기술 스택

- **Core**: React 18, JavaScript, React Router v6
- **State & Network**: Redux Toolkit, Axios (`jwtUtil` 기반 JWT Interceptor), React Cookie
- **UI & Utility**: Tailwind CSS, MUI, Ant Design, React Paginate, React Calendar, React Hook Form, Toss Payments SDK

---

## 📂 디렉터리 구조

```text
src/
├── api/          # membersApi, movieApi, noticeApi, qnaApi, reservationApi
├── components/   # common, layouts, mypage, reservation, python 연동 UI
├── layouts/      # BasicLayout(사용자), AdminLayout(관리자)
├── pages/        # MainPage, movie, reservation, mypage, support, member, info, greeting, admin
├── routes/       # 도메인별 라우터 (movie, reservation, mypage, support, admin 등)
├── slice/        # Redux Toolkit 로그인 상태 관리 (loginSlice)
└── util/         # jwtUtil, cookieUtil, dateFormatUtil, reservationUtil
```

---

## 👨‍💻 본인 담당 및 주요 기여 (이효범 / `jjanggu1234`)

- **메인 페이지 및 공통 네비게이션 (`#50`, `#37`)**
  - 메인 레이아웃(로고·상단/하단 메뉴), 상영관 소개(일반관·커플관), 스크린 배정 기준, 회사 소개, 이용약관·개인정보취급방침 구현
  - 메인 페이지 영화 인기순·최신순(개봉일 순) 정렬 로직 개선 및 중복 영화 제거
- **영화 검색·목록·상세 (`#12`, `#59`)**
  - 영화 검색 기능 및 검색 결과 목록 화면 연동
  - 영화 포스터 목록 출력 및 `react-paginate` 기반 페이지네이션 구현
  - 영화 상세 페이지 및 관람평 리스트 API 연동
- **고객센터 및 관리자 화면 연동 (`#23`, `#64`)**
  - 사용자 공지사항 목록·상세 및 1:1 문의 사이드바 UI·API 전체 연동
  - 관리자 공지사항(목록·상세) 페이지 구현 및 관리자 요청에 `jwtAxios` 적용

---

## ▶️ 실행 방법

```bash
npm install
npm start
```
