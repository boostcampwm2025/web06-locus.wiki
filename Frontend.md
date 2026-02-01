<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5F6CAF,50:8A7FDB,100:C1A7E2&width=1280&height=200&section=header&text=Frontend%20Architecture&fontSize=65&fontColor=2E2A5A&animation=fadeIn&fontAlignY=40&desc=UI%20·%20State%20·%20Performance&descColor=4A4680&descAlignY=70">

</div>

<div align="center">

> 이 문서는 **Locus 프론트엔드 설계 전반을 한 눈에 이해하기 위한 허브 문서**입니다.  
> 아래 순서대로 읽으면 **사용자 경험 → 상태 설계 → 성능과 안정성**의 흐름을 따라갈 수 있습니다.

</div>

---

# 🎨 Frontend Overview

> [!NOTE]
> 이 문서는 구현 상세보다,  
> **프론트엔드에서 무엇을 먼저 고민했고 왜 그렇게 설계했는지**를 안내합니다.

---

## 📌 문서 바로가기

### 1. UI · 인터랙션 · UX 설계

👉 손과 화면, 사용자의 물리적 제약에서 출발한 설계

- 모바일과 데스크톱을 동시에 고려해야 했던 이유
- 제스처 기반 UI가 요구한 화면 구조
- “보기 편한 UI”보다 “조작 가능한 UI”에 대한 고민

**이 문서를 보면 알 수 있는 것**

- “왜 바텀시트 중심 UI를 선택했는가?”
- “모바일 UX를 데스크톱으로 확장할 때 무엇이 달라지는가?”
- [손은 하나인데, 화면은 왜 이렇게 넓을까](https://github.com/boostcampwm2025/web06-locus/wiki/%EC%86%90%EC%9D%80-%ED%95%98%EB%82%98%EC%9D%B8%EB%8D%B0,-%ED%99%94%EB%A9%B4%EC%9D%80-%EC%99%9C-%EC%9D%B4%EB%A0%87%EA%B2%8C-%EB%84%93%EC%9D%84%EA%B9%8C)

---

### 2. 지도 중심 상태 설계 · 렌더링 구조

👉 일반적인 CRUD 화면과 다른, **지도 서비스의 상태 문제**

- 지도 SDK가 가진 내부 상태와 React 상태의 충돌
- viewport, bounds, zoom을 어떻게 단일 흐름으로 관리했는지
- 렌더링 기준을 “컴포넌트”가 아닌 “지도 구역”으로 본 이유

**이 문서를 보면 알 수 있는 것**

- “지도 서비스는 왜 상태 설계부터 달라야 하는가?”
- “왜 화면이 아니라 ‘구역’ 단위로 데이터를 다뤘는가?”
- [지도 서비스는 왜 상태 설계부터 달라야 할까](https://github.com/boostcampwm2025/web06-locus/wiki/%EC%A7%80%EB%8F%84-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%8A%94-%EC%99%9C-%EC%83%81%ED%83%9C-%EC%84%A4%EA%B3%84%EB%B6%80%ED%84%B0-%EB%8B%AC%EB%9D%BC%EC%95%BC-%ED%95%A0%EA%B9%8C)
- [무거운 SDK의 역설](https://github.com/boostcampwm2025/web06-locus/wiki/%EB%AC%B4%EA%B1%B0%EC%9A%B4-SDK%EC%9D%98-%EC%97%AD%EC%84%A4)
- [지도는 왜 '구역' 단위로 움직여야 하는가?](https://github.com/boostcampwm2025/web06-locus/wiki/%EC%A7%80%EB%8F%84%EB%8A%94-%EC%99%9C-'%EA%B5%AC%EC%97%AD'-%EB%8B%A8%EC%9C%84%EB%A1%9C-%EC%9B%80%EC%A7%81%EC%97%AC%EC%95%BC-%ED%95%98%EB%8A%94%EA%B0%80%3F)

---

### 3. 성능 · 안정성 · 데이터 신뢰성

👉 느려지거나, 끊기거나, 틀릴 수 있는 상황에 대한 대비

- 네트워크 실패를 전제로 한 UX 설계
- 캐시와 실시간성 사이의 선택 기준
- 사용자에게 “지금 믿어도 되는 상태”를 전달하는 방법

**이 문서를 보면 알 수 있는 것**

- “이 서비스는 언제 안전하다고 판단했는가?”
- “프론트엔드에서 신뢰성을 어떻게 확보했는가?”
- [불완전한 코드를 구원하는 30초의 안전장치](https://github.com/boostcampwm2025/web06-locus/wiki/%EB%B6%88%EC%99%84%EC%A0%84%ED%95%9C-%EC%BD%94%EB%93%9C%EB%A5%BC-%EA%B5%AC%EC%9B%90%ED%95%98%EB%8A%94-30%EC%B4%88%EC%9D%98-%EC%95%88%EC%A0%84%EC%9E%A5%EC%B9%98)
- [Lighthouse 기반 성능 분석 및 최적화](https://github.com/boostcampwm2025/web06-locus/wiki/Lighthouse-%EA%B8%B0%EB%B0%98-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
- [Sentry 기반 프론트엔드 오류 모니터링](https://github.com/boostcampwm2025/web06-locus/wiki/Sentry-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EA%B0%80%EC%9D%B4%EB%93%9C)

---

## 문서 활용 가이드

- **프론트엔드 구조를 빠르게 이해하고 싶은 사람**  
  → `UI · 인터랙션 → 지도 상태 설계`
- **기술적 판단 근거를 보고 싶은 리뷰어**  
  → `지도 상태 설계 → 성능 · 안정성`
