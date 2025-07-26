# 📘 Lifecord 

**Lifecord**는 크롬 확장 프로그램으로, 모멘텀(Momentum)과 유사한 브라우저 대시보드를 제공합니다.  
사용자가 웹을 더 효율적으로 사용하고 생산성을 높일 수 있도록 돕는 다양한 기능을 포함하고 있습니다.

날씨, TODO, 메모, 즐겨찾기 링크 등 실생활에 필요한 정보를  
감성적인 디자인과 함께 **하나의 대시보드 페이지에서** 제공합니다.

---

## 🎯 프로젝트 목표

- 실용적이고 사용하기 쉬운 **생산성 중심 대시보드 페이지** 제작
- 브라우저를 열자마자 날씨, 일정, 메모 등 확인 가능
- 라이트/다크 모드, Glassmorphism 등 시각적으로 매력적인 UI 구현
- 바닐라 JavaScript 중심으로 기초 역량 향상 목표

---

## 👥 팀원 구성

| 이름 | 역할 | 담당 기능 |
|------|------|-------------|
| 석정일 | 팀장 | 스크럼 회의, 문서화, 시안 디자인, 버튼 UI, 링크 기능 |
| 안동원 | 팀원 | 날씨 기능, API 연동, 배경 이미지 변경 |
| 이성은 | 팀원 | TODO 리스트, 헤더 및 검색창 |
| 성정은 | 팀원 | 메모 기능 구현 |

---

## 🔗 주요 링크

- 🌐 **배포 링크**: [https://vanilajs4.netlify.app/](https://vanilajs4.netlify.app/)
- 🧠 **Notion 기획서**: [https://www.notion.so/4-23473873401a8012ad6ce17cad1115f4](https://www.notion.so/4-23473873401a8012ad6ce17cad1115f4)
- 🎨 **Figma 디자인 시안**: [https://www.figma.com/design/rdYgu8UeTCj0NgzZobih7X/Dashboard?node-id=0-1&p=f&m=dev](https://www.figma.com/design/rdYgu8UeTCj0NgzZobih7X/Dashboard?node-id=0-1&p=f&m=dev)

---

## 📂 프로젝트 구조

```
├── public
│   ├── fonts
│   ├── img
│   └── favicon.png
├── src
│   ├── components
│   ├── pages
│   │   └── home.html
│   ├── scripts
│   └── styles
│       └── style.css
├── main.js
```

---

## 🧠 기술 스택

| 항목              | 내용                                          |
|-------------------|-----------------------------------------------|
| **HTML**          | 구조 마크업                                   |
| **CSS**           | 스타일링                                      |
| **JavaScript**    | 기능 로직, 동적 마크업 생성                   |
| **라이브러리**     | 외부 라이브러리 최소화, 바닐라 JS 기반 개발      |

---

## 🔧 주요 기능
- 🌤️ 날씨 및 시간 알림
- 🔗 즐겨찾기 링크 관리
- ✅ TODO 리스트
- 📝 메모 기능
- 📆 캘린더 기능

👉 [전체 기능 설명 보기](./features.md)

