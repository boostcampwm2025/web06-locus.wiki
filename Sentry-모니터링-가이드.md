<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E6E6FA,50:F0E6FF,100:FFF0F5&height=220&text=Monitoring%20Sentry&fontSize=65&fontColor=6B5A8B&fontAlignY=50" />

</div>

<div align="center">

> **프론트엔드 성능 및 에러 로깅 문서**  
> Sentry를 사용한 에러 수집 전략과 Lighthouse 성능 최적화 가이드입니다.  
> 유의미한 에러만 선별적으로 수집하여 노이즈를 줄이고, PWA 및 OS 환경을 고려한 컨텍스트 정보를 함께 수집합니다.

</div>

---

## 📑 목차

1. [Sentry 초기화 및 설정](#-sentry-초기화-및-설정)
2. [OS 및 PWA 환경 감지](#-os-및-pwa-환경-감지)
3. [에러 수집 전략](#-에러-수집-전략)
4. [에러 바운더리](#-에러-바운더리)
5. [로거 유틸리티](#-로거-유틸리티)
6. [API 에러 처리](#-api-에러-처리)
7. [사용자 컨텍스트 설정](#-사용자-컨텍스트-설정)

---

## ⚙️ Sentry 초기화 및 설정

### 위치

`apps/web/src/main.tsx`

### 주요 설정

```typescript
Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN ?? '',
  integrations: [
    Sentry.reactRouterV6BrowserTracingIntegration({
      useEffect,
      useLocation,
      useNavigationType,
      createRoutesFromChildren,
      matchRoutes,
    }),
  ],
  tracesSampleRate: import.meta.env.PROD ? 0.1 : 1.0,
  tracePropagationTargets: ['localhost', /^\/api/],
  sendDefaultPii: true,
  release: import.meta.env.VITE_APP_VERSION || 'development',
  environment: import.meta.env.MODE,
});
```

### 설정 설명

- **DSN**: 환경 변수 `VITE_SENTRY_DSN`에서 가져옵니다. `.env` 파일에 설정 필요
- **React Router 통합**: 페이지 전환 및 라우팅 에러 추적
- **샘플링 비율**: 프로덕션에서는 10%만 추적하여 비용 절감
- **Release/Environment**: 배포 버전과 환경 정보 자동 태깅

---

## 📱 OS 및 PWA 환경 감지

### 위치

`apps/web/src/main.tsx` - `setupSentryContext()` 함수

### 감지 항목

1. **OS 그룹**: iOS, Android, 기타
2. **브라우저**: Chrome, Safari, Firefox, 기타
3. **PWA 모드**: Standalone (앱처럼 설치됨) vs Browser (일반 브라우저)
4. **화면 크기**: 디바이스별 화면 해상도

### 구현 코드

```typescript
const setupSentryContext = () => {
  const { userAgent } = navigator;

  // OS 그룹 판단
  const isIOS = /iPhone|iPad|iPod/.test(userAgent);
  const isAndroid = userAgent.includes('Android');
  const osGroup = isIOS ? 'ios' : isAndroid ? 'android' : 'other';

  // 브라우저 판단
  const getBrowser = () => {
    if (userAgent.includes('Chrome')) return 'chrome';
    if (userAgent.includes('Safari')) return 'safari';
    if (userAgent.includes('Firefox')) return 'firefox';
    return 'other';
  };

  // PWA 여부 (Standalone 모드 감지)
  const isStandalone = window.matchMedia('(display-mode: standalone)').matches;

  // Sentry 태그로 설정
  Sentry.setTags({
    os_group: osGroup,
    pwa_mode: isStandalone ? 'standalone' : 'browser',
    browser: getBrowser(),
    screen_size: `${window.innerWidth}x${window.innerHeight}`,
  });
};
```

### 활용 방법

> [!NOTE]
> Sentry 대시보드에서 태그를 필터링하여 특정 환경에서만 발생하는 에러를 확인할 수 있습니다!  
>
> - `os_group:ios` - iOS에서만 발생하는 에러. 
> - `pwa_mode:standalone` - PWA 설치 모드에서만 발생하는 에러  
> - `browser:safari` - Safari에서만 발생하는 에러

---

## 🤓 에러 수집 전략

### 핵심 원칙: 유의미한 에러만 수집

모든 에러를 수집하면 노이즈가 많아져 실제 문제를 파악하기 어렵습니다.  
따라서 다음 전략을 따릅니다!

> [!NOTE]
> 1. 정상적인 흐름의 에러는 제외 
>
> - 로그인하지 않은 사용자의 401 에러  
> - 사용자가 취소한 작업  
> - 네트워크 오프라인 상태  
>
> 2. 비정상적인 에러만 수집  
>
> - 예상치 못한 401 (토큰이 있는데도 발생)  
> - 500, 502, 503 등 서버 에러  
> - React 컴포넌트 렌더링 에러  
> - 예외 처리되지 않은 JavaScript 에러  

---

## 🛡️ 에러 바운더리

### 위치

`apps/web/src/shared/ui/error/ErrorBoundary.tsx`

### 역할

React 컴포넌트 트리에서 발생하는 에러를 캐치하여  
앱 전체가 크래시되는 것을 방지합니다.

### 구현

```typescript
<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onError={(error, errorInfo) => {
    Sentry.withScope((scope) => {
      scope.setTag('error_boundary', 'true');
      scope.setExtras(errorInfo);
      Sentry.captureException(error);
    });
  }}
>
  {children}
</ErrorBoundary>
```

### 특징

- ✔️ `error_boundary` 태그로 React 에러임을 명확히 표시
- ✔️ `componentStack` 정보를 포함하여 어떤 컴포넌트에서 에러가 발생했는지 추적 가능

---

## 📝 로거 유틸리티

### 위치

`apps/web/src/shared/utils/logger.ts`

### 사용법

개발 환경과 프로덕션 환경을 구분하여 로깅합니다.

```typescript
import { logger } from '@/shared/utils/logger';

// 에러 로깅 (개발: 콘솔 + Sentry, 프로덕션: Sentry만)
logger.error(new Error('에러 발생'), {
  context: '사용자 액션',
  userId: '123',
});

// 경고 로깅
logger.warn('경고 메시지', {
  sendToSentry: true, // 기본값: true, false로 설정하면 Sentry 전송 안 함
});

// 정보 로깅 (Breadcrumb로만 추가, 에러 발생 시 컨텍스트 제공)
logger.info('사용자가 버튼 클릭', {
  buttonId: 'submit',
});

// 디버그 로깅 (개발 환경에서만 콘솔 출력)
logger.debug('디버그 정보');
```

### 로그 레벨별 동작

| 레벨 | 개발 환경 | 프로덕션 환경 |
|------|----------|--------------|
| `error` | 콘솔 + Sentry Exception | Sentry Exception |
| `warn` | 콘솔 + Sentry Message | Sentry Message (옵션) |
| `info` | 콘솔 + Sentry Breadcrumb | Sentry Breadcrumb |
| `debug` | 콘솔만 | 무시 |

### Breadcrumb의 역할

> [!NOTE]
> `info` 레벨 로그는 Sentry Breadcrumb으로 저장됩니다.  
> 에러가 발생했을 때, 그 직전에 사용자가 어떤 동작을 했는지  
> 타임라인으로 확인할 수 있어 디버깅에 매우 유용합니다.

---

## 🔌 API 에러 처리

### 위치

`apps/web/src/infra/api/apiClient.ts`

### 에러 수집 전략

#### 1. 정상적인 401 에러 (수집 안 함)

다음 경우는 정상적인 흐름이므로 Sentry에 전송하지 않습니다.

- 로그인하지 않은 사용자가 인증이 필요한 API 호출
- 토큰이 만료되어 로그아웃된 사용자

#### 2. 비정상적인 401 에러 (수집함)

다음 경우는 비정상이므로 Sentry에 전송합니다!

- 유효한 토큰이 있는데도 401 발생
- 인증이 필요한 요청인데 401 발생

```typescript
if (response.status === 401) {
  const accessToken = getAccessToken();
  const requireAuth = options.requireAuth !== false;

  // 비정상적인 401만 전송
  if (accessToken && requireAuth) {
    Sentry.captureException(new Error('유효한 토큰이 있는데도 401 발생'), {
      tags: {
        error_type: 'api_error',
        http_status: 401,
        endpoint: endpoint,
        auth_status: 'has_token',
      },
      extra: {
        status_text: statusText,
        response_body: errorText.substring(0, 1000),
        request_url: url,
        request_method: options.method ?? 'GET',
      },
      level: 'warning',
    });
  }
}
```

#### 3. 기타 HTTP 에러 (수집함)

401이 아닌 모든 에러는 Sentry에 전송합니다.

- 500, 502, 503 등 서버 에러
- 400, 403, 404 등 클라이언트 에러

### API 요청/응답 Breadcrumb

모든 API 요청과 응답은 자동으로 Breadcrumb에 기록됩니다!

```typescript
// 요청 Breadcrumb
Sentry.addBreadcrumb({
  category: 'api',
  message: `API ${method} ${endpoint}`,
  level: 'info',
  data: { url, method },
});

// 응답 Breadcrumb
Sentry.addBreadcrumb({
  category: 'api',
  message: `API ${method} ${endpoint} - ${response.status}`,
  level: response.ok ? 'info' : 'error',
  data: { status: response.status, duration },
});
```

이를 통해 에러 발생 전후의 API 호출 흐름을 추적할 수 있습니다.

---

## 🧑‍💻 사용자 컨텍스트 설정

### 위치

`apps/web/src/features/auth/domain/authStore.ts`

### 구현

로그인/로그아웃 시 Sentry에 사용자 정보를 설정합니다.

```typescript
// 로그인 시
Sentry.setUser({
  // id: userId, // TODO: 사용자 ID 추가 예정
  // username: username, // TODO: 사용자명 추가 예정
});

// 로그아웃 시
Sentry.setUser(null);
```

### 현재 상태

> [!IMPORTANT]
> 현재는 사용자 ID와 사용자명이 아직 추가되지 않았습니다.  
> `authStore`에 사용자 정보를 추가해둘 예정입니다.

### 활용 방법

Sentry 대시보드에서 특정 사용자에게만 발생하는 에러를 필터링하여 확인할 수 있습니다.

---

## 🔧 환경 변수 설정

`.env` 파일에 다음 변수를 설정해야 합니다.

```env
VITE_SENTRY_DSN=your_sentry_dsn_here
VITE_APP_VERSION=1.0.0  # 선택사항, release 태깅용
```

---

## 📚 참고 자료

- [Sentry React 문서](https://docs.sentry.io/platforms/javascript/guides/react/)
- [Sentry Breadcrumbs](https://docs.sentry.io/platforms/javascript/enriching-events/breadcrumbs/)
- [React Error Boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)

---

Made with 🐥 by **Team Haping**
