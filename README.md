# 🧵 FabricAI - 원단 조달 솔루션 랜딩 페이지

> **"사진 한 장으로, 살 수 있는 원단과 가격과 업체까지 바로."**

AI 기반 원단 조달 플랫폼을 소개하는 랜딩 페이지입니다.

## 🌐 라이브 데모

[https://taewon-han.github.io/trevari-2](https://taewon-han.github.io/trevari-2)

## ✨ 주요 특징

- **반응형 디자인**: 모바일, 태블릿, 데스크톱 모든 기기에서 최적화
- **스크롤 애니메이션**: 부드러운 페이드인 효과
- **고급스러운 UI**: 원단의 부드러움을 표현한 "Fabric Atelier" 컨셉
- **접근성 고려**: ARIA 라벨, 키보드 네비게이션 지원

## 📁 프로젝트 구조

```
landing-page/
├── index.html              # 메인 HTML
├── css/
│   └── styles.css          # 스타일시트
├── js/
│   └── main.js             # JavaScript
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Pages 자동 배포
├── plans/
│   └── landing-page-plan.md  # 기획 문서
└── README.md
```

## 🎨 디자인 시스템

### 컬러 팔레트

| 용도 | 색상 | HEX |
|------|------|-----|
| Primary | Ivory | `#F5F0E8` |
| Primary | Warm Beige | `#E8DDD0` |
| Accent | Terracotta | `#C67B5C` |
| Accent | Burgundy | `#8B3A3A` |
| Text | Charcoal | `#2D2D2D` |

### 타이포그래피

- **한글 헤딩**: Noto Serif KR
- **영문 헤딩**: Playfair Display
- **본문**: DM Sans

## 🚀 배포

### 자동 배포

`main` 브랜치에 푸시하면 GitHub Actions가 자동으로 GitHub Pages에 배포합니다.

### 수동 배포

1. GitHub 저장소의 **Actions** 탭으로 이동
2. **Deploy to GitHub Pages** 워크플로우 선택
3. **Run workflow** 버튼 클릭

## 🛠 로컬 개발

```bash
# 저장소 클론
git clone https://github.com/TAEWON-han/trevari-2.git
cd trevari-2

# 로컬 서버 실행 (Python)
python -m http.server 8000

# 또는 Node.js 사용
npx serve .
```

브라우저에서 `http://localhost:8000` 접속

## 📱 페이지 섹션

1. **Hero**: 핵심 메시지와 CTA
2. **Problem**: 기존 원단 조달의 문제점
3. **Solution**: AI 기반 해결책
4. **Features**: 6가지 핵심 기능
5. **How It Works**: 3단계 이용 방법
6. **Target Users**: 타겟 사용자 소개
7. **FAQ**: 자주 묻는 질문
8. **CTA**: 회원가입/뉴스레터 구독
9. **Footer**: 링크 및 연락처

## 📊 성능 목표

| 지표 | 목표 |
|------|------|
| Lighthouse Performance | 90+ |
| First Contentful Paint | < 1.5s |
| 페이지 로드 시간 | < 3s |

## 📄 라이선스

© 2024 FabricAI. All rights reserved.

