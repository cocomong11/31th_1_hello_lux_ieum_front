# 이음 | SOLUX 31기 Frontend

치매 환자, 보호자, 의료진이 인지 활동과 건강 기록을 확인하고 소통할 수 있도록 설계한 웹 서비스의 프론트엔드 저장소입니다.

## 담당 범위

- 환자의 인지 퀴즈 및 활동 결과 화면, 보호자 리포트 화면 개발
- Playwright를 활용한 사용자 흐름 테스트
- 원본 협업 저장소: [Frontend](https://github.com/sm-solux/31th_hello_lux_ieum_front) · [Backend](https://github.com/sm-solux/31th_hello_lux_ieum_back)

## 주요 화면

- 환자: 일일 건강 체크, 텍스트·음성 및 사진 회상 퀴즈, 활동 결과
- 보호자: 리포트, 메모, 업데이트, 알림
- 의료진: 대시보드와 사용자별 활동 확인

## 기술

React · TypeScript · Vite · React Router · Axios · Tailwind CSS · Recharts · Playwright

## 실행

```bash
cd frontend
npm ci
npm run dev
```

백엔드 연동이 필요한 화면은 원본 협업 저장소의 서버를 별도로 구동해야 합니다. 로컬 API 프록시 등 환경 설정은 `frontend/vite.config.ts`를 참고합니다.

```bash
npm run build
npm run lint
```

## 코드 구조

- `frontend/src/pages/` — 사용자별 화면
- `frontend/src/api/` — 백엔드 API 연동
- `frontend/src/components/` — 공통 컴포넌트
- `frontend/src/router/` — 페이지 라우팅

본 저장소는 협업 프로젝트의 개인 보관본입니다. 전체 기능 범위와 변경 이력은 원본 저장소를 참고하세요.
