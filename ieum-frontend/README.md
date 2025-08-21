# 🌐 생체전류 기반 체질 분류 및 솔루션 제공 웹 애플리케이션 (Frontend)

사용자가 생체전류 데이터를 입력하고, 체질 분석 결과 및 맞춤 솔루션을 직관적으로 확인할 수 있는 **React 기반 웹 프론트엔드**  

## 🖥️ 프로젝트 소개 (Frontend)
- 사용자 친화적 UI/UX를 통해 **체질 분석 결과를 시각화**하고, 맞춤형 건강 솔루션을 제공
- 그래프, 차트, 타임라인을 통한 **데이터 비교 및 히스토리 관리**
- AI 챗봇과의 실시간 대화 인터페이스 제공  

## ⚙️ 개발 환경
- **Main Language** : JavaScript / TypeScript  
- **Framework / Library** : React, React Router, TailwindCSS, Recharts, Axios  
- **IDE** : Visual Studio Code  
- **Build Tool** : Vite / CRA (선택)  

---

## 📌 주요 기능 (Frontend Features - Functional Requirements)

### ✅ 생체전류 데이터 입력 - 프론트엔드
<details>
  <summary>데이터 입력 및 업로드 UI</summary>
  
  1. CSV/Excel 파일 업로드 및 폼 데이터 입력 지원  
  2. 입력 데이터에 대한 기본 유효성 검사 (숫자/결측값 체크)  
  3. 업로드 후 서버 연동 API 호출 및 상태 표시 (로딩, 성공, 실패)  
  4. 사용자별 데이터 히스토리 리스트 제공 (페이지네이션 포함)  
  5. 데이터 수정 및 삭제 UI 제공 (모달/다이얼로그 활용)  
</details>

- [x] CSV/Excel 업로드 UI  
- [x] 입력값 유효성 검사 및 에러 메시지 표시  

---

### ✅ 체질 분석 시각화 - 프론트엔드
<details>
  <summary>분석 결과 화면</summary>
  
  1. 장기별 생체전류 그래프 (Line/Bar Chart)  
  2. 체질 분류 결과 시각화 (Radar, Pie Chart 등)  
  3. 과거 분석 결과와 비교 가능 (Timeline, Multi-chart)  
  4. 세부 수치 Hover 시 툴팁 제공  
</details>

- [x] 그래프 및 차트 UI 구현 (Recharts 활용)  
- [x] 체질 분석 결과 페이지 제작  

---

### ✅ 체질 기반 맞춤 솔루션 추천 - 프론트엔드
<details>
  <summary>개인 맞춤 솔루션 UI</summary>
  
  1. 체질별 추천 식단, 운동, 생활습관 카드 형태 제공  
  2. 사용자 맞춤 솔루션 목록 조회 (API 연동)  
  3. 각 솔루션 상세 팝업 (설명, 주의사항, 출처 포함)  
  4. 솔루션 즐겨찾기/북마크 기능  
</details>

- [x] 체질별 솔루션 카드 UI  
- [x] 솔루션 즐겨찾기 기능  

---

### ✅ AI 챗봇 - 프론트엔드
<details>
  <summary>대화형 챗봇 인터페이스</summary>
  
  1. OpenAI API 연동 대화창 UI  
  2. 사용자 질문 입력 및 실시간 답변 출력  
  3. 대화 히스토리 관리 및 무한 스크롤  
  4. 메시지 전송 시 로딩 애니메이션  
  5. 모바일 대응 채팅 UI  
</details>

- [x] 챗봇 대화창 컴포넌트  
- [x] 대화 히스토리 스크롤 유지  

---

### ✅ 로그인 및 인증 - 프론트엔드
<details>
  <summary>사용자 인증 UI</summary>
  
  1. 이메일/비밀번호 로그인 화면  
  2. JWT 기반 로그인 후 토큰 저장 (LocalStorage)  
  3. 소셜 로그인 버튼 (Google OAuth2)  
  4. 로그인 유지 상태 표시 (헤더 프로필 아이콘/로그아웃 버튼)  
  5. 비로그인 시 접근 제한 페이지 처리 (리다이렉트)  
</details>

- [x] 로그인/로그아웃 UI  
- [x] OAuth2 소셜 로그인 버튼  

---

### ✅ 회원가입 - 프론트엔드
<details>
  <summary>회원가입 화면</summary>
  
  1. 이메일, 비밀번호, 닉네임, 성별 입력 Form  
  2. 비밀번호 일치/유효성 실시간 검사  
  3. 이메일/닉네임 중복 체크 API 연동  
  4. 회원가입 성공 시 로그인 화면으로 이동  
</details>

- [x] 회원가입 Form  
- [x] 실시간 입력 검증 UI  

---

### ✅ 관리자 페이지 - 프론트엔드
<details>
  <summary>관리자 전용 대시보드</summary>
  
  1. 사용자 목록 및 데이터 관리 테이블  
  2. 체질 분포 차트, 평균값 통계 시각화  
  3. 데이터 수정/삭제 UI (Modal, Confirm 다이얼로그)  
  4. AI 모델 버전 조회/업데이트 UI 제공  
</details>

- [x] 관리자 대시보드 화면  
- [x] 통계 시각화 (Recharts)  
