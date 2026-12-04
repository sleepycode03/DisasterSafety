<div align="center">

# 🚨 재난 안전 매뉴얼 (DisasterSafety)
**재난 상황별 정의와 대처 요령을 정리한 반응형 정적 웹 사이트**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

<p><strong>📅 <code>2023.06.21</code></strong></p>

</div>

---

## 📸 실행 화면

| 화재 안내 페이지 | 지진 안내 페이지 |
| :---: | :---: |
| ![화재 안내 페이지](screenshots/fire.png) | ![지진 안내 페이지](screenshots/earthquake.png) |

---

## 📌 프로젝트 소개

긴급 재난 상황에서 필요한 행동 요령을 빠르게 찾아볼 수 있도록 **화재 · 지진 · 전시상황 · 태풍** 4가지 주제를 멀티 페이지 정적 웹으로 구성한 정보 안내 사이트입니다.

---

## 🛠 기술 스택

| 구분 | 기술 | 사용 목적 |
| :--- | :--- | :--- |
| **Markup** | HTML5 | 재난 유형별 시맨틱 콘텐츠 및 페이지 구조화 |
| **Styling** | CSS3 (`style.css`), Bootstrap 5.2 | 다크 상단 네비게이션, 배너 영역 및 반응형 그리드 스타일링 |
| **UI Component** | Bootstrap Accordion / Navbar Collapse | 대량 텍스트 항목의 접기/펼치기 탐색 및 모바일 햄버거 메뉴 |

---

## ⚙️ 페이지 구성 및 작동 흐름

1. **공통 내비게이션 전환 (`navbar`)**
   - 상단 고정 내비게이션 바(`재난 안전 메뉴얼`)에서 현재 선택된 항목을 `active` 상태로 표시하며 4개 페이지로 즉시 이동합니다.
   - 좁은 화면(모바일/태블릿)에서는 Bootstrap 토글 버튼(`navbar-toggler`)으로 메뉴가 접히고 펼쳐집니다.
2. **유형별 콘텐츠 구성**
   - `index.html` (**화재**): 화재의 정의, 발생 원인(실화/방화), 연소의 3요소 및 대처 요령
   - `earthquake.html` (**지진**): 지진 개요 및 상황별 대피 수칙
   - `war.html` (**전시상황**): 비상·전시 상황 행동 매뉴얼
   - `typhoon.html` (**태풍**): 태풍 특보 및 대비·대처 방법
3. **아코디언 탐색 (`accordion`)**
   - 각 페이지의 긴 안내 문구를 항목별 아코디언 패널로 나누어, 사용자가 필요한 항목만 펼쳐 읽을 수 있도록 구성했습니다.

---

## 📂 프로젝트 구조

```text
├── index.html         # 메인 · 화재 매뉴얼 페이지
├── earthquake.html    # 지진 매뉴얼 페이지
├── typhoon.html       # 태풍 매뉴얼 페이지
├── war.html           # 전시상황 매뉴얼 페이지
├── style.css          # 배너 및 본문 커스텀 스타일
└── img/               # 재난 배너 및 설명용 이미지 리소스
```

---

## 🚀 실행 방법

루트 경로(`/style.css`, `/img/...`) 기준으로 리소스를 참조하므로, 정적 웹 서버로 열어 확인하는 것을 권장합니다.

```bash
# Python 내장 정적 서버 예시
python -m http.server 8000
```

실행 후 브라우저에서 `http://localhost:8000` 으로 접속합니다.
