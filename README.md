<!--<h1 align="center">📖 AI-based Learning System</h1>-->

<div align="center">
  <img src="https://drive.google.com/uc?id=17cF6W6qgLjNlBEVly65aOoydrraCu1j9" width=30%>
  <h3><b><i>eXplainable & eXchangeable AI</i></b></h3>
  <h3>📖 생성형 AI</b>를 활용한 <b>영어 학습 플랫폼</h3>
  <hr>
  <h3>🎬 <a
            href="https://drive.google.com/file/d/1C-0x4G4xamBoWlt3IFioBU2HHBEQ67as/preview"
            target="_blank"
            rel="noopener noreferrer"
        >Demo Video</a>
  </h3>
  <h4>🌐 This is the <code>Korean</code> version of the README. | <a href="README.en.md">English version</a></h4>
</div>

<br>

## 💡 Key Features

> ✅ **생성형 AI 기반 영어 학습 콘텐츠 생성**
>
> - 학생의 관심 키워드와 개별 독해 수준을 바탕으로 맞춤형 영어 읽기 자료를 동적으로 생성

> ✅ **학습 수준별 맞춤형 학습 지원**
>
> - 학생의 독해 수준 자동 추정 및 교사의 수동 조정을 통한 학생별 맞춤형 학습 지원

> ✅ **학습 활동 및 피드백 수집**
>
> - 텍스트 하이라이트 및 이해도 확인을 위한 문제 풀이 등 학생 참여형 학습 활동 제공
> - 키워드와 학습 난이도를 바탕으로 생성된 읽기 자료의 난이도, 흥미도 등에 대한 학생 피드백 수집
> - 읽기 자료 생성 이력, 문제 풀이 결과, 텍스트 하이라이트 등 학생별 학습 과정 및 결과 데이터 기록

> ✅ **학습 현황 대시보드 제공**
>
> - 학생별 학습 이력 및 문제 풀이 결과 조회
> - 교사 및 학생 대상 학습 진행 상황과 학습 데이터 시각화 및 모니터링 기능 제공
> - 교사의 학생별 학습 현황과 피드백 확인을 통한 수업 및 학습 자료 구성 지원

> ✅ **역할 기반 접근 제어 (RBAC)**
>
> - JWT(JSON Web Token) 기반 인증 및 학생, 교사, 관리자별 API 접근 권한 관리

> ✅ **NTIS 국가연구개발사업**
>
> - 과제번호: `2340039404`
> - *「2xAI(eXplainable & eXchangeable) 기능 중심의 교사지원 AI 시스템 개발 및 효과성 평가」*

<br>

## ⚙️ Tech Stack

- **Frontend**: `React + Vite`, `Axios`
- **Backend**: `Node.js`, `Express.js`
- **Database**: `MongoDB`

- **Deployment & Infra**:

  - **AWS**: `EC2`, `S3` + `CloudFront`, `Route 53`,`ACM` (AWS Certificate Manager), `SSM` (Systems Manager)

  - `PM2` (Node.js Process Manager), `Certbot`, `GitHub Actions`

<br>

## 🗂️ Database

- MongoDB Atlas / MongoDB v8.0.22 / Mongoose ODM
- **독립적**으로 관리되는 데이터 사이의 **관계**는 `ObjectId` 기반의 **`reference`** 사용
- 함께 조회되는 데이터는 **`embedded` document** 활용하여 **조회 성능 최적화**

| Collection | Description |
| ---------- | ----------- |
| `users` | 사용자 정보 |
| `classes` | 소속 학반 정보 |
| `keywords` | 학습 자료 생성 위해 입력한 키워드 |
| `texts` | AI가 생성한 학습 자료 |
| `records` | 문제 풀이 기록 |
| `feedbacks` | 학습 자료에 대한 만족도 |
| `highlights` | 하이라이트 데이터 |
| `errorlogs` | AI 서버 오류 추적 및 분석을 위한 로그 |

<br>

## 📑 Conventions

### Commit Types

| Emoji | Type     | Description                                       |
| ----- | -------- | ------------------------------------------------- |
| ✨   | feat     | 새로운 기능 구현 |
| 🐛   | fix      | 버그 수정 |
| 🔥   | hotfix   | 배포/운영 환경 긴급 수정 |
| 🔧   | refactor | 코드 리팩터링 |
| 🎨   | style    | [FE] 디자인, 테마, 화면 표시 방식 등 UI 관련 변경 |
| 🧹   | chore    | 설정, 빌드, 의존성, 환경 관련 작업 |
| 🧪   | test     | 테스트 관련 작업 |
| 📑   | docs     | 프로젝트 문서 작업 |

<br>

## 📂 Project Structure
```
.
├── 🗂️ backend
│   ├── data/
│   ├── package.json
│   ├── package-lock.json
│   └── src
│        ├── app.js
│        ├── ▶️server.js
│        ├── db/
│        ├── middleware/
│        ├── models/
│        ├── services/
│        ├── controllers/
│        ├── routes/
│        └── swagger.js
├── 🗂️ frontend
│   ├── index.html
│   ├── eslint.config.js
│   ├── package.json
│   ├── package-lock.json
│   ├── public/
│   ├── src
│   │   ├── ▶️main.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   ├── 🔧config.js
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   ├── styles/
│   │   ├── utils/
│   │   └── data/
│   └── 🔧vite.config.js
├── 🗂️ test
│   ├── __init__.py
│   ├── ▶️main.py
│   ├── data/
│   └── requirements.txt
├── package.json
├── package-lock.json
└── 📑README.md
```

<br>

## ▶️ How to Run

```
git clone https://github.com/kmin1231/2xai.git
cd 2xai
```
```
cd backend
npm install

cd ../frontend
npm install
cd ..
```
```
# Run separately
npm run back      # port 3200
npm run front     # port 6173
```
```
# Run concurrently
npm run dev
```
