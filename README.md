# 한국 근현대사 학습 사이트

## 실행 방법

### 1. 패키지 설치
```bash
npm install
```

### 2. 서버 시작 (배포용)
```bash
npm start
```

### 3. 개발 모드 (파일 변경 시 자동 재시작)
```bash
npm run dev
```

서버 실행 후 브라우저에서 http://localhost:3000 접속

## 폴더 구조
```
korean-history/
├── server.js          # Express 서버
├── package.json
├── .gitignore
├── README.md
└── public/
    ├── index.html     # 메인 페이지
    └── fonts/
        ├── Pretendard-Light.otf
        ├── Pretendard-Regular.otf
        ├── Pretendard-Medium.otf
        ├── Pretendard-SemiBold.otf
        └── Pretendard-Bold.otf
```

## 배포 (Railway / Render / Heroku 등)
`PORT` 환경변수를 자동으로 읽으므로 별도 설정 없이 배포 가능합니다.
