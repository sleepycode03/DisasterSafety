<div align="center">

# 🚨 재난 안전 매뉴얼 (DisasterSafety)
**재난 상황별 정의와 대처 요령을 정리한 반응형 정적 웹 사이트**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2-7952B3?style=flat-square&logo=bootstrap&logoColor=white)


<p><strong>📅 최초 개발: <code>2023.06.21</code></strong></p>

</div>

---

## 📸 실행 화면

| 화재 안내 페이지 | 지진 안내 페이지 |
| :---: | :---: |
| ![화재 안내 페이지](screenshots/fire.png) | ![지진 안내 페이지](screenshots/earthquake.png) |

---

## ✨ 주요 구성

- **상황별 페이지 분리** — 상단 네비게이션 바를 통해 재난 유형별 페이지로 바로 이동
  - `index.html` : 화재 발생 원인 및 행동 요령
  - `earthquake.html` : 지진 대비 및 대피 요령
  - `typhoon.html` : 태풍 특보 및 안전 수칙
  - `war.html` : 비상·전시 상황 대처 매뉴얼
- **아코디언 탐색 UI** — Bootstrap Accordion 컴포넌트를 적용해 긴 안내 문구를 항목별로 접고 펼칠 수 있도록 구성
- **반응형 레이아웃** — 데스크톱과 모바일 화면 크기에 맞춘 네비게이션 및 본문 배치

---

## 🚀 실행 방법

저장소를 클론한 뒤 `index.html`을 브라우저나 로컬 정적 서버로 열어 확인할 수 있습니다.