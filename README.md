# 재미로 보는 MBTI 심리테스트

React와 Vite를 기반으로 만들어진 간단하고 재미있는 MBTI 심리테스트 웹앱입니다.
총 12개의 질문에 답변하면 16가지 MBTI 유형 중 하나를 결과로 보여줍니다.

## 🚀 로컬 환경에서 실행하는 방법

1. 프로젝트에 필요한 패키지를 설치합니다.
   ```bash
   npm install
   ```
2. 개발 서버를 실행합니다.
   ```bash
   npm run dev
   ```
3. 터미널에 표시되는 주소 (일반적으로 `http://localhost:5173`)를 브라우저에 입력하여 접속합니다.

## 🌐 배포 방법 (GitHub & Vercel)

1. **GitHub에 소스 코드 올리기**
   - GitHub에 새로운 Repository를 생성합니다.
   - 로컬 프로젝트 폴더에서 아래 명령어로 코드를 푸시합니다:
     ```bash
     git init
     git add .
     git commit -m "init: mbti test app"
     git branch -M main
     git remote add origin <생성한 GitHub 레포지토리 URL>
     git push -u origin main
     ```

2. **Vercel로 배포하기**
   - [Vercel](https://vercel.com)에 로그인하고 대시보드에서 `Add New...` > `Project`를 클릭합니다.
   - 방금 생성한 GitHub Repository를 Import 합니다.
   - Framework Preset은 **Vite**로 자동 설정됩니다.
   - **Deploy** 버튼을 누르면 배포가 완료되며 접속 가능한 퍼블릭 URL이 제공됩니다!
