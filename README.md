# Immersive Designs Inc.

VR/AR 콘텐츠 제작 및 인터랙티브 미디어 아트 전문 회사의 포트폴리오 웹사이트입니다.

## 기술 스택

- HTML5
- TailwindCSS (CDN)
- Google Fonts (Manrope)
- Material Symbols Icons
- Node.js + Express (정적 파일 서빙)

## 로컬 개발 환경 설정

### 1. 의존성 설치

```bash
npm install
```

### 2. 개발 서버 실행

```bash
npm start
```

서버가 실행되면 브라우저에서 `http://localhost:3000` 으로 접속하세요.

## Railway 배포 가이드

### Railway에 배포하기

1. **Railway 계정 생성 및 로그인**
   - [Railway.app](https://railway.app) 방문
   - GitHub 계정으로 로그인

2. **새 프로젝트 생성**
   - Dashboard에서 "New Project" 클릭
   - "Deploy from GitHub repo" 선택
   - 이 저장소 선택

3. **자동 배포**
   - Railway가 자동으로 `package.json`을 감지
   - `npm install` 및 `npm start` 명령어가 자동 실행
   - 배포 완료 후 URL 자동 생성

4. **환경 변수 설정 (선택사항)**
   - Railway Dashboard의 Variables 탭에서 설정 가능
   - `PORT`는 Railway가 자동으로 설정함

5. **도메인 설정**
   - Settings > Domains에서 커스텀 도메인 연결 가능
   - 기본 Railway 도메인: `your-app.railway.app`

### Railway CLI를 통한 배포 (선택사항)

```bash
# Railway CLI 설치
npm install -g @railway/cli

# 로그인
railway login

# 프로젝트 연결
railway link

# 배포
railway up
```

## 프로젝트 구조

```
.
├── index.html          # 메인 HTML 파일
├── code.html           # 원본 디자인 파일
├── screen.png          # 디자인 스크린샷
├── server.js           # Express 서버
├── package.json        # Node.js 의존성
├── .gitignore          # Git 무시 파일 목록
└── README.md           # 프로젝트 문서
```

## 기능

- 반응형 디자인 (모바일/태블릿/데스크톱)
- 다크모드 지원
- 스크롤 기반 네비게이션
- 포트폴리오 갤러리
- 연락처 폼

## 서비스

- VR/AR 콘텐츠 제작
- 인터랙티브 미디어 아트
- 공간 디자인

## 라이선스

MIT License
