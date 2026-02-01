
### 사전 요구사항

  

- **Node.js 22.x** (`.nvmrc` / `package.json` engines 참조, 권장: 22.20.0)

- **pnpm 9.x** (패키지 매니저, `packageManager` 필드 기준)

- **PostgreSQL** (백엔드 개발 시 DB)

- **(선택)** Redis, RabbitMQ, Elasticsearch — 백엔드 전체 기능 사용 시

  

> [!NOTE]

> 실행 방법은 프로젝트 업데이트에 따라 변경될 수 있습니다. 최신 내용은 이 README를 참고해 주세요.

  

### 설치 및 실행

  

1. **Node.js 버전 설정** (nvm 사용 시)

  

```bash

nvm use

```

  

> `.nvmrc`에 명시된 Node.js 버전(22.20.0)을 사용합니다.

  

2. **의존성 설치**

  

```bash

pnpm install

```

  

3. **환경 변수 설정** (`env.example` → `.env`)

  

프론트엔드와 백엔드 각각 `.env.example`을 복사한 뒤 값을 채워 넣습니다.

  

```bash

# 프론트엔드 (apps/web)

cp apps/web/.env.example apps/web/.env

  

# 백엔드 (apps/api)

cp apps/api/.env.example apps/api/.env

```

  

> `.env` 파일에는 API URL, OAuth 클라이언트 정보, DB 연결 정보 등이 들어갑니다.

> `apps/web/.env.example`, `apps/api/.env.example` 안의 주석과 플레이스홀더를 참고해 실제 값으로 수정하세요.

  

4. **Playwright 브라우저 설치** (필수)

  

```bash

pnpm exec playwright install

```

  

> [!WARNING]

> 스토리북 테스트 실행을 위해 필수입니다.

  

5. **데이터베이스 설정** (백엔드 실행 전)

  

```bash

cd apps/api

pnpm db:generate

pnpm db:migrate

```

  

6. **개발 서버 실행**

  

```bash

# 전체 앱 동시 실행 (web + api)

pnpm dev

  

# 프론트엔드만 실행

pnpm dev:web

# 또는: cd apps/web && pnpm dev

  

# 백엔드만 실행

pnpm dev:api

# 또는: cd apps/api && pnpm dev

```

  

7. **스토리북 실행**

  

```bash

cd apps/web

pnpm storybook

```

  

### 테스트 실행

  

```bash

# 전체 테스트

pnpm test

  

# 프론트엔드 테스트 (Vitest + Storybook)

pnpm test:web

  

# 백엔드 테스트 (Jest)

pnpm test:api

```

  

### 빌드

  

```bash

# 전체 빌드

pnpm build

  

# 프론트엔드 빌드

pnpm build:web

  

# 백엔드 빌드

pnpm build:api

```

  

### 데이터베이스 설정 (백엔드)

  

> 처음 설정 시에는 위 **설치 및 실행** 5단계(`db:generate`, `db:migrate`)를 먼저 진행하세요.

  

```bash

cd apps/api

  

# Prisma 클라이언트 생성

pnpm db:generate

  

# 마이그레이션 실행

pnpm db:migrate

  

# Prisma Studio 실행 (DB GUI)

pnpm db:studio

```