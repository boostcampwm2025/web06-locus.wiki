<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2E3440,50:4C566A,100:81A1C1&width=1280&height=200&section=header&text=Backend%20Architecture&fontSize=65&fontColor=ECEFF4&animation=fadeIn&fontAlignY=40&desc=Domain%20·%20Data%20·%20Infrastructure&descColor=D8DEE9&descAlignY=70">

</div>

<div align="center">

> 이 문서는 **Locus 백엔드 설계 전반을 한 눈에 이해하기 위한 허브 문서**입니다.  
> 아래 순서대로 읽으면 **데이터 모델 → 시스템 분리 → 운영 인프라**의 흐름을 따라갈 수 있습니다.

</div>

---

## 📌 Backend 문서 바로가기

### 1. 도메인 · 데이터 설계

👉 [ERD 및 테이블 설계](https://github.com/boostcampwm2025/web06-locus/wiki/도메인-모델-&-ERD)

- 기록, 연결, 태그, 유저 중심의 도메인 모델링
- 관계형 데이터베이스(PostgreSQL) 기반 설계
- 데이터 무결성과 확장성을 고려한 구조

**이 문서를 보면 알 수 있는 것**

- “백엔드는 어떤 데이터 구조를 중심으로 설계되었는가?”
- “도메인 간 책임은 어떻게 분리되어 있는가?”

---

### 2. 검색 시스템 설계

👉 [Elasticsearch 도입 배경과 설계 결정](https://github.com/boostcampwm2025/web06-locus/wiki/Elasticsearch-도입-배경과-설계)  
👉 [검색 인덱스 설계 및 키워드 검색 구조](https://github.com/boostcampwm2025/web06-locus/wiki/검색-인덱스-설계-및-키워드-검색-구조)  
👉 [[Outbox & RabbitMQ] 검색 동기화 구조](https://github.com/boostcampwm2025/web06-locus/wiki/[Outbox-&-RabbitMQ]-검색-동기화-구조)  

- DB 조회와 검색 책임 분리
- 이벤트 기반 동기화 구조
- 검색 일관성과 서비스 안정성 확보 전략

**이 문서를 보면 알 수 있는 것**

- “왜 검색을 별도의 시스템으로 분리했는가?”
- “데이터 변경은 어떻게 검색 시스템에 반영되는가?”

---

### 3. 알림 시스템 아키텍처

👉 [[Firebase] 푸시 알림 아키텍처](https://github.com/boostcampwm2025/web06-locus/wiki/[Firebase]-푸시-알림-아키텍처)  
👉 [[Redis] 알림 상태 관리 전략](https://github.com/boostcampwm2025/web06-locus/wiki/[Redis]-알림-상태-관리-전략)  
👉 [[RabbitMQ] 비동기 알림 처리 구조](https://github.com/boostcampwm2025/web06-locus/wiki/[RabbitMQ]-비동기-알림-처리-구조)

- 사용자 이벤트 기반 알림 처리
- 비동기 큐를 활용한 부하 분산
- 알림 상태의 신뢰성과 중복 방지 설계

**이 문서를 보면 알 수 있는 것**

- “알림은 어떤 흐름으로 생성되고 전달되는가?”
- “실패·중복 상황은 어떻게 제어되는가?”

---

### 4. 공간 데이터 처리

👉 [[PostGIS] 공간 데이터 저장 전략](https://github.com/boostcampwm2025/web06-locus/wiki/PostGIS-%E2%80%90-%EA%B3%B5%EA%B0%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%80%EC%9E%A5-%EC%A0%84%EB%9E%B5)  
👉 [ORM 한계 대응 및 Geometry 처리](https://github.com/boostcampwm2025/web06-locus/wiki/Prisma-Geometry)  
👉 [좌표계 차이와 반경 검색 설계](https://github.com/boostcampwm2025/web06-locus/wiki/Coordinate-Radius)

- 위치 기반 기록 저장 방식
- ORM(Prisma)와 공간 데이터 간 한계 대응
- 반경 검색 및 좌표계 판단 기준

**이 문서를 보면 알 수 있는 것**

- “지도 기반 서비스에서 데이터는 어떻게 저장되는가?”
- “공간 검색은 어떤 기준으로 동작하는가?”

---

### 5. 기록 연결 구조

👉 [CTE 기반 기록 연결 조회 구조](https://github.com/boostcampwm2025/web06-locus/wiki/PostgreSQL-CTE)

- 기록 간 연결 관계 모델링
- PostgreSQL CTE를 활용한 트리/그래프 조회
- 복잡한 연결 구조의 조회 성능 개선 전략

**이 문서를 보면 알 수 있는 것**

- “기록 간 연결은 어떤 쿼리 구조로 조회되는가?”
- “연결이 많아질 때 성능은 어떻게 유지되는가?”

---

### 6. 인프라 설계 (NCP)

👉 [운영 인프라 아키텍처 설계](https://github.com/boostcampwm2025/web06-locus/wiki/Infra-Design)  
👉 [CI 환경에서의 네트워크 보안 제어](https://github.com/boostcampwm2025/web06-locus/wiki/GA-ACG)  
👉 [CI/CD 파이프라인 설계](https://github.com/boostcampwm2025/web06-locus/wiki/CI-CD)

- Dev / Prod 환경 분리
- Naver Cloud 기반 VPC, Subnet, ACG 설계
- GitHub Actions 기반 CI/CD 자동화

**이 문서를 보면 알 수 있는 것**

- “운영 환경은 어떤 기준으로 분리되었는가?”
- “배포 과정에서 보안과 안정성은 어떻게 확보되는가?”

---

## 문서 활용 가이드

- **백엔드 구조를 처음 보는 사람**  
  → `도메인 · 데이터 설계 → 검색 시스템 설계`

- **아키텍처 판단이 궁금한 사람**  
  → `검색 시스템 → 알림 시스템 → 인프라 설계`

- **운영·확장 관점이 궁금한 사람**  
  → `인프라 설계 → CI/CD → 공간 데이터 처리`

---

*마지막 업데이트: 2026-02-02*
