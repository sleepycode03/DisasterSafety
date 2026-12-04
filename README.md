# 재난 안전 매뉴얼 (DisasterSafety)

화재, 지진, 태풍, 전시상황 등 재난 유형별 정의와 대처 요령을 한눈에 찾아볼 수 있도록 구성한 정적 웹 사이트입니다.

## 주요 구성

- **재난 유형별 페이지 분리**: 상단 내비게이션 바를 통해 상황별 페이지로 이동
  - `index.html` — 화재
  - `earthquake.html` — 지진
  - `typhoon.html` — 태풍
  - `war.html` — 전시상황
- **아코디언 UI**: Bootstrap Accordion 컴포넌트를 적용해 긴 안내 문구를 항목별로 접고 펼칠 수 있도록 구성
- **반응형 레이아웃**: 모바일 및 데스크톱 화면 크기에 맞춰 메뉴와 본문 배치 조정

## 기술 스택

- HTML5 / CSS3 (`style.css`)
- Bootstrap 5.2

## 실행 방법

저장소를 내려받은 뒤 `index.html`을 브라우저나 로컬 정적 서버로 열면 확인할 수 있습니다.

## 실행 화면

| 화재 안내 페이지 | 지진 안내 페이지 |
| :---: | :---: |
| ![화재 안내 페이지](screenshots/fire.png) | ![지진 안내 페이지](screenshots/earthquake.png) |
