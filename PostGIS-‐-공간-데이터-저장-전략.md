# PostGIS - 공간 데이터 저장 전략

## Decision Summary
<!-- 의사결정의 핵심 내용을 한 줄로 요약 -->

PostgreSQL + PostGIS를 사용하여 Locus의 공간 데이터를 관리하며, geometry 타입을 기본으로 하되 거리 계산 시 geography 타입으로 캐스팅하는 전략 채택

## Context & Background
<!-- 의사결정이 필요한 상황과 배경 설명 -->

Locus는 위치 기반 메모 서비스로, 사용자가 특정 장소에 기록을 남기고 지도를 통해 탐색하는 것이 핵심 기능입니다. 모든 기록은 위경도 좌표와 연결되어 있으며, 사용자는 지도 인터페이스를 통해 공간적으로 기록을 검색하고 탐색합니다.

### Problem Statement
<!-- 해결해야 하는 구체적인 문제나 요구사항 -->

공간 데이터(위경도 좌표)를 데이터베이스에 효율적으로 저장하고 쿼리할 수 있는 방법이 필요했습니다. 특히 다음과 같은 공간 쿼리를 지원해야 했습니다.

- 현재(또는 지정한) 위치 기준 반경 N미터 내 기록 검색
- Bounding Box(지도 뷰포트) 내 기록 검색
- 지도 뷰포트 변경 시 실시간 기록 로딩 (빈번한 공간 쿼리)
- 특정 좌표에 기록된 기록 불러오기

### Business/Technical Context
<!-- 비즈니스적 맥락이나 문제의 발생 배경, 환경적 요인 -->

**비즈니스 맥락**

- 개인이 개인의 기록을 관리하는 서비스
- 초기 데이터 규모는 크지 않을 것으로 예상
- 지도 중심의 탐색 경험이 핵심 UX

**기술 환경**

- NestJS + Prisma + PostgreSQL 스택 사용
- NCP(Naver Cloud Platform) 환경
- NCP Maps API 활용 (Reverse Geocoding 등)

### Constraints & Requirements
<!-- 의사결정에 영향을 주는 제약조건들 -->
- **Technical Constraints**: <!-- 기술적으로 할 수 없는 것, 기술 스택의 한계 -->
    - 응답 시간 목표: 공간 쿼리 300ms 이내
    - NCP Cloud DB for PostgreSQL 환경
    - Prisma ORM 사용으로 인한 타입 지원 제약
- **Business Constraints**: <!-- 조직의 정책, 보안 요구사항, 운영상의 제약 -->
    - 관계형 데이터 구조 필요 (사용자-기록-태그-이미지 간 관계)
    - 데이터 무결성 보장 (외래키 제약조건)
    - ACID 트랜잭션 지원
- **Performance Constraints**: 
    - 공간 쿼리 응답 시간 300ms 미만
    - 지도 뷰포트 이동 시 실시간 응답성 확보
    - 10만 건 데이터에서 일관된 성능 유지

## Options Considered
<!-- 검토한 모든 대안들을 상세히 기록 -->

### Option 1: PostgreSQL + 일반 컬럼 (latitude, longitude)

- **Description**: 
    - `latitude DECIMAL`, `longitude DECIMAL` 컬럼으로 좌표를 저장
    - 애플리케이션 레벨 또는 SQL 함수로 공간 계산 수행
- **Pros**:
    - 구현이 단순하고 직관적
    - 추가 확장(extension) 없이 PostgreSQL 기본 기능만 사용
    - Prisma와의 타입 호환
    - 학습 곡선 없음
- **Cons**: 
    - **공간 인덱싱 제한**: 
        - 일반 B-tree 인덱스는 2차원 공간 검색에 비효율적
        - Bounding Box 검색 시 `lat BETWEEN? AND? AND lng BETWEEN? AND?` 형태로 복합 조건 필요
        - 복합 조건에서 인덱스 활용 제한적, latitude 범위에 맞는 모든 행을 읽고, 그 중에서 longitude 필터링하는 등 비효율적
    - **거리 계산 직접 구현**: 
        - Haversine 공식<sup>[1](#ref1)</sup><a id="ref1-1"></a> 등을 직접 작성해야 함
        - 평면 좌표계 가정 시 오차 발생
        - 지구의 곡률을 고려한 정확한 거리 계산 복잡
    - **쿼리 성능 저하**: 
        - 모든 행에 대해 거리 계산 수행
        - 뷰포트 변경 시 빈번한 쿼리에서 성능 문제 발생 가능
- **Technical Details**: 

    ```
    반경 검색 예시 (개념):
    SELECT * FROM memos
    WHERE SQRT(POW(latitude - ?, 2) + POW(longitude - ?, 2)) < ?
    → 모든 행에 대해 계산, 인덱스 활용 불가
    ```

### Option 2: MySQL + Spatial Data Types

- **Description**: 
    - MySQL 8.0+의 Spatial Data Types와 Spatial Index를 활용하여 공간 데이터 관리
- **Pros**: 
    - **OGC 표준 지원**: `ST_Distance_Sphere()`, `ST_Contains()` 등 표준 함수 제공
    - **Spatial Index**: R-tree 기반 인덱싱으로 공간 쿼리 성능 향상
    - **SRID 지원**: EPSG:4326, 3857 등 다양한 좌표계 지원
    - **정확한 거리 계산**: `ST_Distance_Sphere()`로 구면 거리 계산 가능
- **Cons**: 
    - **Prisma 통합 제한**: MySQL Spatial 타입이 Prisma에서 `Unsupported` 타입으로 처리됨(타입 안정성 부족)
- **Technical Details**: 
    - R-tree 기반 Spatial Index
    - OGC Simple Features 스펙 준수
    - `GEOMETRY(POINT, 4326)` 타입으로 저장

### Option 3: PostgreSQL + PostGIS

- **Description**: PostgreSQL의 공간 데이터 확장인 PostGIS를 사용하여 geometry/geography 타입과 공간 함수 활용
- **Pros**: 
    - **OGC 표준 구현**: `ST_*` 접두사 함수들로 쿼리 가독성 향상
    - **공간 인덱싱**: R-tree 기반 GiST(Generalized Search Tree) 인덱스
- **Cons**: 
    - **학습 곡선**: 좌표계(SRID), geometry vs geography 타입 이해 필요
    - **Prisma 통합 불완전**: geometry 타입이 `Unsupported` 타입으로 처리
    - **Extension 관리**: PostgreSQL extension 활성화 및 관리 필요
- **Technical Details**:
    - R-tree 기반 GiST 인덱스
    - geometry(POINT, 4326) 타입으로 저장
    - 거리 계산 시 `::geography` 캐스팅

## Decision Made
<!-- 최종 결정사항과 핵심 근거 --> 

### Selected Option

**Choice**: [Option 3: PostgreSQL + PostGIS](#option-3-postgresql--postgis)

### Key Rationale
<!-- 이 옵션을 선택한 핵심 이유 3-5개 -->

1. **공간 인덱싱을 통한 성능 향상**: 
    - 일반 B-tree 인덱스는 1차원 데이터에 최적화되어 있어 2차원 공간 검색에 비효율적이다.
    - Bounding Box 쿼리는 두 개의 독립적인 범위 조건으로 처리되며, 이는 다음과 같은 문제를 야기한다.
        - 복합 조건에서 인덱스 활용 제한적
        - 쿼리 플래너가 Full Table Scan 선택 가능성 높음
        - 행 수가 증가할수록 성능 저하
    - 반면 **R-tree 인덱스**는 2차원 공간을 계층적으로 분할하여 Bounding Box들을 트리 구조로 관리한다. 검색 시 겹치는 Bounding Box만 순회하므로, 불필요한 영역을 건너뛸 수 있어 공간 쿼리에 효율적이다.<sup>[2](#ref2)</sup><a id="ref2-1"></a>
    - PostGIS의 GiST(Generalized Search Tree) 인덱스는 R-tree 알고리즘을 구현하여 다음과 같은 연산을 최적화한다:
        - `&&` 연산자 (Bounding Box 겹침 검사)
        - `ST_DWithin` (반경 검색)
        - `ST_Contains`, `ST_Intersects` 등
2. **EPSG:4326 (WGS84) 좌표계**:
    - Locus는 EPSG:4326 (WGS84) 좌표계를 채택했다. 이는 위경도 기반의 측지 좌표계로, 다음과 같은 이유로 선택되었다.
        - 실용적 이유
            - **NCP Maps API 호환성**: Reverse Geocoding 등 API의 기본 좌표계
            - **GPS 데이터 원본**: 모바일 기기의 GPS가 WGS84 좌표를 반환하므로 변환 없이 저장
            - **GeoJSON 표준**: RFC 7946에서 GeoJSON의 기본 좌표계로 정의<sup>[3](#ref3)</sup><a id="ref3-1"></a>
        - 기술적 이유
            - **균등한 정확도**: EPSG:3857(Web Mercator)는 극지방에 이를 수록 왜곡 발생, WGS84는 전 세계 동일한 정확도.
            - **geography 타입 호환**: PostGIS geography 타입<sup>[4](#ref4)</sup><a id="ref4-1"></a>은 항상 EPSG:4326 기준이므로 캐스팅 시 좌표계 변환(ST_Transform) 불필요<sup>[5](#ref5)</sup><a id="ref5-1"></a>
            - **정밀도 보존**: 원본 좌표를 변환 없이 저장하여 투영 변환 오차 없음
3. **OGC(Open Geospatial Consortium) 표준:**
    - OGC는 공간 데이터 처리의 국제 표준화 기구로, "Simple Features for SQL" 스펙을 통해 공간 데이터 타입과 연산 함수를 표준화했다.
        - **공간 데이터 타입 정의**: POINT, LINESTRING, POLYGON 등의 기하학적 객체
        - **공간 연산 함수 표준화**: `ST_*` 접두사 함수들 (ST_Distance, ST_Contains, ST_Intersects 등)
        - **SRID(Spatial Reference System Identifier)**: 좌표계 식별 체계
    - PostGIS는 OGC 표준을 완전히 구현하여 다음과 같은 이점을 제공한다:
        - **검증된 알고리즘:**
            - 거리 계산, 교차 판정 등 복잡한 기하학 연산을 표준화된 방법으로 처리
            - 직접 구현 시 발생할 수 있는 엣지 케이스나 정밀도 문제 방지
        - **이식성:**
            - 다른 OGC 준수 시스템(Oracle Spatial, MySQL Spatial 등)과 개념 공유
            - GeoJSON, Shapefile 등 표준 포맷과의 호환성

### Trade-offs Accepted
<!-- 이 결정으로 인해 감수하는 트레이드오프들 -->

- **Trade-off 1**: 
    - Prisma에서 geometry 타입이 네이티브하게 지원되지 않아 Raw SQL을 사용
    - Prisma Raw SQL을 래핑한 헬퍼 함수 작성으로 해소.
 
## References & Research
<!-- 의사결정에 참고한 자료들 -->

### Technical Documentation

- [RFC 7946에서 정의하는 CRS84](https://datatracker.ietf.org/doc/html/rfc7946#section-4)
- [15. Spiral Indexing](https://postgis.net/workshops/postgis-intro/indexing.html)
- [Chapter 4. Data Management - 4.3. Geography Data Type](https://postgis.net/docs/using_postgis_dbmanagement.html#PostGIS_Geography)
 
### Research Materials

- [PostGIS Performance Showdown: Geometry vs. Geography](https://medium.com/coord/postgis-performance-showdown-geometry-vs-geography-ec99967da4f0)

---

<a id="ref1"></a>
<a>[[1]](#ref1-1)</a>: 지구를 완전한 구로 가정하고, 위/경도 두 점 사이의 대원거리를 계산하는 수학 공식. 위/경도 좌표는 평면 좌표가 아닌 각도이며, 지구 곡률을 고려해야 하기 떄문에 구면 삼각법을 기반으로 한 거리 계산이 필요하다. <br />
<a id="ref2"></a>
<a>[[2]](#ref2-1)</a>: [15. Spiral Indexing](https://postgis.net/workshops/postgis-intro/indexing.html) <br />
<a id="ref3"></a>
<a>[[3]](#ref3-1)</a>: [RFC 7946에서 정의하는 CRS84](https://datatracker.ietf.org/doc/html/rfc7946#section-4)와 EPSG:4326은 동일한 기준과 값을 다루지만 위도/경도의 순서가 다르다. CRS84는 경도, 위도 순으로, EPSG:4326은 위도, 경도 순으로 작성한다. <br />
<a id="ref4"></a>
<a>[[4]](#ref4-1)</a>: PostGIS는 두 가지 공간 데이터 타입을 제공한다. geometry 타입은 2D 평면 좌표계(카르테시안 좌표)이며, 평면 기반으로 빠른 계산이 가능하다. 또한, 대부분의 공간 함수를 지원한다. 반면 geography 타입은 구면 좌표계(지구의 곡률 고려)이며, 구면 계산으로 정확하지만 느리다. 그리고 함수 지원이 제한적이다. 해당 프로젝트에서는 geometry 타입을 기본으로 선택했으며, 대부분의 쿼리(Bounding Box 등)에서 평면 계산으로 더 빠르게 계산할 수 있기 때문이다. <br />
<a id="ref5"></a>
<a>[[5]](#ref5-1)</a>: [Chapter 4. Data Management - 4.3. Geography Data Type](https://postgis.net/docs/using_postgis_dbmanagement.html#PostGIS_Geography) <br />