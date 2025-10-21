# 📝 Vibe Todo App

Firebase 백엔드와 Netlify 배포를 사용하는 모던 Todo 리스트 애플리케이션입니다.

## ✨ 기능

- ✅ Todo 추가, 완료, 삭제
- 🔄 실시간 동기화 (Firebase Firestore)
- 🎨 아름다운 그라디언트 UI
- 📱 반응형 디자인

## 🚀 시작하기

### 1. 의존성 설치

```bash
npm install
```

### 2. Firebase 설정

1. [Firebase Console](https://console.firebase.google.com/)에서 새 프로젝트 생성
2. Firestore Database 생성 (테스트 모드로 시작)
3. 프로젝트 설정에서 웹 앱 추가
4. Firebase 설정 정보를 복사

### 3. 환경 변수 설정

`.env.example` 파일을 복사하여 `.env` 파일 생성:

```bash
cp .env.example .env
```

`.env` 파일을 열고 Firebase 설정 정보 입력:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

### 4. 로컬 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

## 🌐 Netlify 배포

### 방법 1: Netlify CLI 사용

```bash
# Netlify CLI 설치 (전역)
npm install -g netlify-cli

# 로그인
netlify login

# 배포
netlify deploy --prod
```

### 방법 2: Netlify 대시보드 사용

1. [Netlify](https://app.netlify.com/) 로그인
2. "Add new site" > "Import an existing project" 선택
3. GitHub 저장소 연결
4. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Environment variables 추가:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
6. "Deploy site" 클릭

## 📁 프로젝트 구조

```
vibe-todo-app/
├── src/
│   ├── App.jsx          # 메인 앱 컴포넌트
│   ├── App.css          # 스타일시트
│   ├── firebase.js      # Firebase 설정
│   └── main.jsx         # 엔트리 포인트
├── .env.example         # 환경 변수 예시
├── .gitignore          # Git 제외 파일
├── netlify.toml        # Netlify 설정
├── index.html          # HTML 템플릿
├── package.json        # 프로젝트 설정
└── vite.config.js      # Vite 설정
```

## 🛠 기술 스택

- **Frontend**: React 18 + Vite
- **Backend**: Firebase Firestore
- **Deployment**: Netlify
- **Styling**: CSS3

## 🔒 보안

- 환경 변수는 `.env` 파일에 저장되며 Git에 커밋되지 않습니다
- Netlify 환경 변수를 통해 안전하게 배포됩니다
- Firebase Security Rules 설정을 권장합니다

## 📝 Firebase Security Rules 예시

Firestore Database > Rules에서 다음 규칙 적용:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /todos/{document} {
      allow read, write: if true;  // 개발용 - 프로덕션에서는 인증 추가 필요
    }
  }
}
```

## 📄 라이선스

MIT
