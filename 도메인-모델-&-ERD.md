<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&height=300&color=gradient&text=Domain%20Model&fontAlign=52&fontAlignY=46">
</div>

<div align="center">

> Locus 데이터 모델을 빠르게 이해하기 위한 요약본입니다.  
> 상세 스키마/필드 제약은 하단 링크(ERD 문서)에서 확인하세요.

</div>

---

<img src="https://i.imgur.com/T41Z2xE.png" alt="ERD" width=800>

## 개요

- 서비스: **공간 기반 기록 서비스**
- 핵심 도메인: `User`, `Record`, `Image`, `Connection`, `Outbox`
- 스택: PostgreSQL(+PostGIS), Prisma, 스키마 `locus`

---

## 간단 ERD

```
User 1 ── N Record 1 ── N Image
          \             /
           \── N:M ── Connection

Record ──(event)──> Outbox
```

---

## 주요 설계 결정

1) **ID 전략**: 내부 PK는 `BIGSERIAL`, 외부 노출용 `NanoID(12)`  
2) **위치 저장**: PostGIS `GEOGRAPHY(POINT, 4326)` + 역지오코딩 필드  
3) **연결 관계**: A→B 생성 시 B→A 자동 생성, 중복·자기연결 방지  
4) **이벤트 아웃박스**: Record CRUD 이벤트를 Outbox→MQ로 발행 (비동기 동기화)

---

## 엔티티 한눈에 보기

| 엔티티 | 핵심 필드 | 비고 |
|-------|-----------|------|
| User | `id`, `publicId`, `email`, `provider`, `providerId` | OAuth/로컬 겸용 |
| Record | `id`, `publicId`, `userId`, `title`, `content`, `location`, `tags`, `isFavorite` | 위치/즐겨찾기/태그 |
| Image | `id`, `publicId`, `recordId`, `order`, `thumbnailUrl`, `mediumUrl`, `originalUrl` | 메타데이터만 DB 보관 |
| Connection | `id`, `publicId`, `fromRecordId`, `toRecordId`, `userId` | 양방향 자동 생성, 중복 금지 |
| Outbox | `id`, `aggregateType`, `aggregateId`, `eventType`, `payload`, `status` | 비동기 이벤트 발행용 |

---

## 참고 링크

- [ERD 상세 문서](https://www.notion.so/ERD-2ccd67b99e8080e494fcdf6524e501f3?source=copy_link)  
- [시스템 아키텍처](https://github.com/boostcampwm2025/web06-locus/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%9A%94)

---

Made with 🐥 by **Team Haping**