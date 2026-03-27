# <img src="assets/stalk.png" alt="로고" width=6%> Stalk

<img src="assets/stalk.gif" alt="메인 화면" width="80%">

> **WebRTC 기반 화상 상담 × 차트 드로잉 실시간 주식 컨설팅 플랫폼**

실시간 영상 상담과 차트 드로잉을 하나의 흐름으로 연결해,  
상담사와 사용자가 같은 맥락에서 빠르게 의사결정을 내릴 수 있도록 설계한 프로젝트입니다.

기존의 일방향적인 온라인 강의나 증권사 리포트의 한계를 극복하고,  
개인 맞춤형 투자 상담을 통해 투자 지식을 더 직관적으로 공유하고 성장하는 것을 목표로 합니다.

- **개발 기간** : 2025.07.07 ~ 2025.08.18 (7주)
- **플랫폼** : Web
- **개발 인원** : 6명
- **수상** : 🏅 Samsung SSAFY 공통 프로젝트 우수상

---

## 👥 팀원

| 이름 | 역할 |
|---|---|
| 김태윤 (팀장) | 백엔드, Infra, OpenVidu 화상 채팅 |
| 김범주 | 프론트엔드, 차트 호출, 차트 그리기, 상품 조회 |
| 박민수 | 백엔드, 회원가입/로그인, 마이페이지, AI - GCP 구축 |
| 이상욱 | 프론트엔드, 회원가입/로그인, 마이페이지, 투자지식 iN |
| 정원준 | 백엔드, API 관리, 전문가 페이지, 결제 |
| **천광민** | **프론트엔드, UI/UX 설계, 홈페이지, 전문가 페이지** |

> 천광민 기여도 : **45%** (프론트엔드 화면 설계 및 주요 상담 플로우 구현 주도)

---

## 🧰 기술 스택

<div align="center">
  <img src="https://img.shields.io/badge/Java-EA2D2E?style=for-the-badge&logo=java&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
  <br/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white">
  <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white">
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white">
  <br/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=000000">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
  <img src="https://img.shields.io/badge/Zustand-433e38?style=for-the-badge">
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
  <br/>
  <img src="https://img.shields.io/badge/OpenVidu-2E7D32?style=for-the-badge&logoColor=white">
  <img src="https://img.shields.io/badge/Vertex_AI-1A73E8?style=for-the-badge&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/KIS_API-0047AB?style=for-the-badge&logoColor=white">
  <img src="https://img.shields.io/badge/KRX_API-005BAC?style=for-the-badge&logoColor=white">
  <img src="https://img.shields.io/badge/Toss_Payments-0064FF?style=for-the-badge&logo=toss&logoColor=white">
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
</div>

<br>

| 구분 | 상세 |
|---|---|
| **Backend** | Java 17, Spring Boot 3.x, MyBatis, MySQL 8.0, Redis 7.x |
| **Frontend** | TypeScript, React, Vite, Tailwind CSS, Zustand, Chart.js, Konva.js, Axios |
| **Infra / DevOps** | AWS EC2, Docker, Jenkins, GitLab CI/CD, Nginx (Reverse Proxy + SSL) |
| **실시간 통신** | OpenVidu 2.30.0 (WebRTC, Docker Compose 기반) |
| **AI / 외부 API** | Google Vertex AI, KIS API, KRX API, Toss Payments |
| **디자인** | Figma |

---

## ✨ 핵심 기능

### 📈 주식 상품 조회 & 관심종목 저장

<img src="assets/상품조회, 관심종목 저장.gif" alt="주식 상품 조회" width="80%">

실시간 주식 차트와 다양한 기술적 지표를 확인하고, 관심 종목을 저장할 수 있습니다.

---

### 🎥 WebRTC 화상 상담

<img src="assets/상담 입장, 상담.gif" alt="화상 상담 서비스" width="80%">

WebRTC 기반의 양방향 화상 상담 기능을 제공합니다.  
실시간 차트 드로잉으로 상담사와 사용자가 같은 맥락에서 직관적인 소통이 가능합니다.

- 종목 차트 위 드로잉과 메모를 결합한 상담 화면
- 상담 흐름이 끊기지 않도록 상태 전환과 액션 우선순위를 정리한 UI

---

### 🤖 AI 상담 요약 리포트

<img src="assets/AI요약.gif" alt="AI 상담 요약 리포트" width="80%">

AI가 상담 내용을 분석하여 자동 요약 리포트를 생성합니다.  
GCP Vertex AI와 Cloud Storage를 활용해 상담 영상 분석 및 리포트를 제공합니다.

---

### 👤 전문가 프로필 조회 · 찜하기 · 예약

<img src="assets/전문가 찜, 예약.gif" alt="전문가 프로필 및 예약" width="80%">

전문가 프로필을 조회하고, 관심 전문가를 찜하고, 원하는 시간에 상담을 예약할 수 있습니다.

---

### 💬 투자 지식 iN (커뮤니티)

<img src="assets/커뮤니티.gif" alt="투자 지식 iN" width="80%">

투자 관련 지식을 자유롭게 공유하고 토론할 수 있는 커뮤니티 공간입니다.

---

## 🔧 트러블슈팅

### 실시간 화면 우선순위 충돌 문제

**문제**  
실시간 영상과 차트 인터랙션이 동시에 일어날 때, 영상 · 차트 · 안내 UI가 한 화면에 겹치면서 사용자가 현재 맥락을 잃는 문제가 발생했습니다.

**해결**  
상담 흐름을 기준으로 패널 계층 구조와 상태 표시 로직을 재설계했습니다.  
각 요소의 노출 우선순위를 상담 단계에 맞게 재정의하여, 영상 · 차트 · 안내 요소가 동시에 보여도 사용자가 현재 상태를 잃지 않도록 정보 계층을 재구성했습니다.

**결과**  
- 실시간 상담과 차트 인터랙션을 하나의 흐름으로 통합한 화면 구조 구축
- 상담 중 맥락 전환 비용을 줄이는 UI/UX 방향을 팀 내 기준안으로 정리

---

## 🌐 시스템 아키텍처

<img src="assets/image.png" alt="시스템 아키텍처" width="80%">

Stalk는 마이크로서비스 아키텍처 기반으로 백엔드, 프론트엔드, AI 분석 서비스가 유기적으로 연동되는 구조입니다.

- **Frontend** : React 기반 웹 앱, Nginx를 통해 백엔드와 통신
- **Backend** : Spring Boot WAS, MySQL 및 Redis 연동
- **실시간 통신** : OpenVidu 서버로 WebRTC 화상 상담 처리
- **AI 분석** : GCP Vertex AI + Cloud Storage로 영상 분석 및 리포트 생성
- **CI/CD** : GitLab + Jenkins, dev 브랜치 → 테스트 서버 / main 브랜치 → 운영 서버 자동 배포

---

## 🚀 빌드 및 배포

### 개발 환경

| 항목 | 내용 |
|---|---|
| IDE | IntelliJ IDEA 2023.3.8, VSCode |
| JDK | OpenJDK 17.0.15 |
| Gradle | 8.x (Wrapper 사용) |
| Node.js | v22.x ~ v23.x |
| OS | AWS EC2 Ubuntu 22.04 LTS |
| 형상관리 | GitLab |

### 빌드

**Backend**
```bash
cd Stalk_BE
./gradlew clean build -x test
docker build -t stalk-be:latest .
```

**Frontend**
```bash
cd Stalk_FE
npm install
npm run build
docker build -t stalk-fe:latest .
```

### 배포 (Docker)

```bash
# Backend
docker run -d --name stalk-be --env-file .env -p 8081:8081 stalk-be:latest

# Frontend
docker run -d --name stalk-fe -p 3000:80 stalk-fe:latest
```

> 환경 변수는 `Stalk_BE/src/main/resources/application.properties` 및 `Stalk_FE/.env` 파일을 참조하세요.  
> Jenkins Secret File을 통해 환경 변수를 주입하는 방식으로 운영됩니다.

---

## 📁 디렉토리 구조

```
.
├── Stalk_FE/                   # Frontend (React)
│   ├── public/
│   └── src/
│       ├── assets/             # 이미지, 아이콘
│       ├── components/         # 재사용 UI 컴포넌트
│       ├── constants/          # 상수
│       ├── context/            # React Context
│       ├── hooks/              # 커스텀 훅
│       ├── pages/              # 페이지 컴포넌트
│       ├── services/           # API 호출
│       ├── types/              # 타입 정의
│       └── utils/              # 유틸리티 함수
├── Stalk_BE/                   # Backend (Spring Boot)
│   └── src/
│       ├── main/java/          # Java 소스 코드
│       ├── main/resources/     # 설정 파일, MyBatis Mapper XML
│       └── test/java/          # 테스트 코드
├── exec/                       # 빌드·배포 문서, DB 덤프
├── docker-compose.*.yml        # Docker Compose (OpenVidu, MySQL, Redis, FE, BE)
├── Jenkinsfile                 # Jenkins CI/CD
└── nginx.conf                  # Nginx 설정
```
