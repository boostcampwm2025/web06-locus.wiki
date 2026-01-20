<div align="center">

<!-- 옵션 3: 피치/오렌지 그라데이션 -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFDDC1,50:FFB347,100:FFD1A9&height=220&section=header&text=Lighthouse&fontSize=70&fontColor=8B4513&desc=Performance%20Optimization&descColor=9B5523&descAlignY=70" />

> **Lighthouse 성능 최적화 작업 문서**  
> `#158-lighthouse-lcp-optimization` 브랜치에서 수행한 Lighthouse 성능 최적화 작업을 설명합니다.  
> 초기 로딩 성능(LCP, FCP) 개선에 중점을 두고 작업했습니다.

</div>

---

## 목차

1. [초기 로딩 성능 최적화](#-초기-로딩-성능-최적화-lcp--fcp-중심)
2. [이미지 최적화](#-이미지-최적화)
3. [번들 및 리소스 경량화](#-번들-및-리소스-경량화)
4. [Lighthouse 점수 관련 설명](#-lighthouse-점수-관련-설명)
5. [제외한 항목 (후속 작업 예정)](#-제외한-항목-후속-작업-예정)

---

### 작업 전

<img src="https://i.imgur.com/VXEPwdT.png" alt="lighthouse 결과" width=600>

### 작업 후

<img src="https://i.imgur.com/Fi0CBKa.png" alt="lighthouse 최적화 결과" width=600>

<img src="https://i.imgur.com/7i2g8GF.png" alt="lighthouse 각 항목" width=600>

## 🚀 초기 로딩 성능 최적화 (LCP / FCP 중심)

### 1. React 마운트 이전 초기 로딩 페이지

#### 문제점

기존에는 React가 마운트되고 JavaScript가 실행될 때까지 사용자에게 **하얀 화면**이 보였습니다.  
이는 FCP(First Contentful Paint)와 LCP(Largest Contentful Paint) 지표를 악화시킵니다.

#### 해결 방법

HTML 파일에 초기 로딩 페이지를 직접 포함하여, JavaScript 실행 전에도 사용자에게 콘텐츠를 보여줍니다.

**위치**: `apps/web/index.html`

```html
<!-- 초기 로딩 페이지 - React 마운트 전에 표시 -->
<div id="initial-loading">
  <div class="loading-container">
    <!-- 로딩 UI 내용 -->
  </div>
</div>
<div id="root"></div>
```

**제거 로직**: `apps/web/src/main.tsx`

```typescript
const removeInitialLoading = () => {
  const initialLoading = document.getElementById('initial-loading');
  if (initialLoading) {
    initialLoading.classList.add('hidden');
    setTimeout(() => {
      initialLoading.remove();
    }, 150);
  }
};

// React 렌더링 후 다음 프레임에서 제거
requestAnimationFrame(() => {
  setTimeout(removeInitialLoading, 50);
});
```

#### 효과

- ✔️ **FCP 개선**: JavaScript 실행 전에도 콘텐츠가 표시되어 FCP가 크게 앞당겨짐
- ✔️ **사용자 경험 개선**: 하얀 화면 없이 부드러운 전환

---

### 2. Critical CSS 인라인 처리

#### 문제점

로딩 페이지의 스타일이 외부 CSS 파일에 있으면,  
CSS 파일을 다운로드하고 파싱할 때까지 로딩 페이지가 제대로 표시되지 않습니다.

#### 해결 방법

로딩 페이지에 필요한 CSS를 `<style>` 태그로 HTML에 직접 인라인 처리했습니다.

**위치**: `apps/web/index.html`의 `<head>` 섹션

```html
<style>
  /* 로딩 페이지를 위한 Critical CSS - 빠른 LCP를 위해 인라인으로 작성 */
  #initial-loading {
    position: fixed;
    inset: 0;
    z-index: 9999;
    display: flex;
    align-items: center;
    justify-content: center;
    /* ... 로딩 페이지 스타일 ... */
  }
</style>
```

#### 효과

- ✔️ **렌더링 차단 최소화**: 외부 CSS 파일 다운로드를 기다릴 필요 없이 즉시 스타일 적용
- ✔️ **LCP 개선**: 로딩 페이지가 빠르게 표시되어 LCP 시간 단축

---

### 3. LCP 대상 이미지 최적화

#### 적용한 최적화 기법

**위치**: `apps/web/index.html`

```html
<!-- 1. Preload: 이미지를 우선적으로 다운로드 -->
<link rel="preload" as="image" href="/loading-duck-1.webp" fetchpriority="high" />

<!-- 2. 이미지 태그에 최적화 속성 적용 -->
<img
  src="/loading-duck-1.webp"
  alt="character"
  width="112"
  height="112"
  fetchpriority="high"    <!-- 높은 우선순위로 다운로드 -->
  loading="eager"         <!-- 지연 로딩 비활성화 (즉시 로드) -->
  decoding="async"        <!-- 비동기 디코딩 -->
/>
```

#### 각 속성의 역할

1. **`preload`**: 브라우저에게 이 리소스가 곧 필요하다고 알려주어 우선적으로 다운로드
2. **`fetchpriority="high"`**: 네트워크 대역폭이 제한적일 때 이 리소스를 우선적으로 다운로드
3. **`loading="eager"`**: 지연 로딩을 비활성화하여 즉시 로드 (LCP 요소이므로 필수)
4. **`decoding="async"`**: 이미지 디코딩을 비동기로 처리하여 메인 스레드 블로킹 방지

#### 효과

- ✔️ **LCP 개선**: LCP 대상 이미지가 빠르게 로드되어 LCP 시간 단축
- ✔️ **네트워크 효율성**: 중요한 리소스에 우선순위를 부여하여 전체 로딩 시간 단축

---

### 4. Sentry, Router, 페이지 컴포넌트 지연 로딩

#### 문제점

Sentry, React Router, 페이지 컴포넌트 등이 초기 번들에 포함되면  
JavaScript 파일 크기가 커져서 초기 로딩 시간이 길어집니다.

#### 해결 방법

##### 4-1. Sentry 지연 로딩

**위치**: `apps/web/src/main.tsx`

```typescript
/**
 * Sentry 지연 로딩 로직
 * 초기 렌더링에 방해되지 않도록 동적 임포트(import())와
 * 브라우저의 휴식 시간(requestIdleCallback)을 활용.
 */
const initializeSentry = () => {
  const loadAndInitSentry = async () => {
    // 동적 임포트로 Sentry와 React Router 라이브러리 로드
    const [routerHooks] = await Promise.all([
      import('react-router-dom')
    ]);
    
    await initSentry({
      // Sentry 설정...
    });
  };

  // 브라우저가 Idle 상태일 때 로드하여 메인 스레드 차단을 방지
  if ('requestIdleCallback' in window) {
    window.requestIdleCallback(
      () => {
        void loadAndInitSentry();
      },
      { timeout: 2000 } // 최대 2초 후에는 강제 실행
    );
  } else {
    // requestIdleCallback 미지원 브라우저를 위한 폴백
    setTimeout(() => {
      void loadAndInitSentry();
    }, 2000);
  }
};
```

**Sentry 래퍼**: `apps/web/src/shared/utils/sentryWrapper.ts`

이 래퍼를 통해 Sentry가 초기 번들에 포함되지 않고, 필요할 때만 동적으로 로드됩니다.

```typescript
// Sentry 모듈을 동적으로 로드
async function loadSentry(): Promise<SentryModule> {
  if (sentryModule) {
    return sentryModule;
  }
  
  sentryLoadPromise = import('@sentry/react').then((module) => {
    sentryModule = module;
    return module;
  });
  
  return sentryLoadPromise;
}
```

##### 4-2. React Router 페이지 단위 코드 스플리팅

**위치**: `apps/web/src/router/index.tsx`

```typescript
import { Suspense, lazy } from 'react';

// 각 페이지를 lazy로 로드하여 코드 스플리팅
const OAuthLoginPage = lazy(() => import('@/features/auth/ui/OAuthLoginPage'));
const OAuthCallbackPage = lazy(() => import('@/features/auth/ui/OAuthCallbackPage'));
const EmailLoginPage = lazy(() => import('@/features/auth/ui/EmailLoginPage'));
const MainMapPage = lazy(() => import('@/features/home/ui/MainMapPage'));
// ... 기타 페이지들

// Suspense로 감싸서 로딩 중 폴백 표시
<Suspense fallback={<RouteLoadingFallback />}>
  <Routes>
    <Route path={ROUTES.HOME} element={<MainMapPage />} />
    {/* ... 기타 라우트들 ... */}
  </Routes>
</Suspense>
```

#### 기술 설명

- **`requestIdleCallback`**: 브라우저가 메인 스레드가 유휴 상태일 때 콜백을 실행합니다. 초기 렌더링에 방해되지 않도록 비중요한 작업을 지연시킵니다.
- **`dynamic import()`**: 코드를 런타임에 동적으로 로드하여 초기 번들 크기를 줄입니다.
- **`React.lazy()`**: React 컴포넌트를 동적으로 로드하여 코드 스플리팅을 구현합니다.

#### 효과

- ✔️ **초기 번들 크기 감소**: Sentry와 모든 페이지 컴포넌트가 초기 번들에서 제외되어 JavaScript 파일 크기 감소
- ✔️ **초기 로딩 시간 단축**: 필요한 코드만 먼저 로드하여 TTI(Time to Interactive) 개선
- ✔️ **메인 스레드 블로킹 방지**: `requestIdleCallback`을 사용하여 초기 렌더링에 방해되지 않음

---

## 🎨 이미지 최적화

### 1. PNG → WebP 변환

#### 문제점

PNG 이미지는 파일 크기가 커서 네트워크 전송 시간이 길고,  
초기 로딩 성능에 부정적인 영향을 줍니다.

#### 해결 방법

로딩 페이지에서 사용하는 이미지를 WebP 형식으로 변환했습니다.

**변환된 파일**: `apps/web/public/loading-duck-1.webp`, `loading-duck-2.webp`, `loading-duck-3.webp`

#### WebP의 장점

- ✔️ **파일 크기 감소**: PNG 대비 약 25-35% 작은 파일 크기
- ✔️ **품질 유지**: 시각적 품질 저하 없이 파일 크기만 감소
- ✔️ **브라우저 지원**: 최신 브라우저에서 널리 지원됨

### 2. 이미지 리사이즈

원본 이미지를 적절한 크기로 리사이즈하여  
불필요하게 큰 이미지를 로드하지 않도록 했습니다.

### 3. public/ 경로로 이동

#### 문제점

이미지가 `src/` 디렉토리에 있으면 Vite가 번들링 과정에서 처리하려고 시도합니다.

#### 해결 방법

이미지를 `public/` 디렉토리로 이동하여 번들링 대상에서 제외했습니다.

**위치**: `apps/web/public/loading-duck-*.webp`

#### 효과

- ✔️ **번들 크기 감소**: 이미지가 번들에 포함되지 않아 JavaScript 번들 크기 감소
- ✔️ **캐싱 효율성**: 이미지를 별도로 캐싱하여 업데이트 시에도 효율적으로 관리 가능

---

## 📦 번들 및 리소스 경량화

### 1. React Router 페이지 단위 코드 스플리팅

각 페이지를 `React.lazy()`로 지연 로딩하여,  
사용자가 방문하는 페이지의 코드만 로드하도록 했습니다.

**구현**: [초기 로딩 성능 최적화 - 4-2 섹션](#4-2-react-router-페이지-단위-코드-스플리팅) 참고

**효과**:

- ✔️ 초기 번들에서 모든 페이지 코드 제외
- ✔️ 필요한 페이지만 동적으로 로드하여 네트워크 사용량 감소

### 2. 아이콘 배럴 파일 제거

#### 문제점

배럴 파일(barrel file, `index.ts`에서 모든 아이콘을 re-export)을 사용하면  
트리 쉐이킹이 제대로 작동하지 않아 사용하지 않는 아이콘도 번들에 포함됩니다.

#### 해결 방법

배럴 파일을 제거하고 각 파일에서 필요한 아이콘만 개별적으로 import하도록 변경했습니다.

**변경 전**:

```typescript
// icons/index.ts
export { Icon1 } from './Icon1';
export { Icon2 } from './Icon2';
// ... 수십 개의 아이콘

// 사용하는 곳
import { Icon1 } from '@/icons'; // 모든 아이콘이 번들에 포함됨
```

**변경 후**:

```typescript
// 사용하는 곳
import { Icon1 } from '@/icons/Icon1'; // Icon1만 번들에 포함됨
```

#### 효과

- ✔️ **트리 쉐이킹 개선**: 사용하지 않는 아이콘이 번들에서 제외됨
- ✔️ **번들 크기 감소**: 실제로 사용하는 아이콘만 포함되어 번들 크기 감소

### 3. 불필요한 레거시 JS 제거

사용하지 않는 레거시 JavaScript 코드를 제거하여 번들 크기를 줄였습니다.

### 4. 지도 SDK 도메인 preconnect / dns-prefetch

#### 문제점

네이버 지도 SDK는 외부 도메인에서 로드되는데,  
DNS 조회와 연결 설정에 시간이 걸립니다.

#### 해결 방법

HTML의 `<head>`에 `preconnect`와 `dns-prefetch`를 추가하여 미리 연결을 준비합니다.

**위치**: `apps/web/index.html`

```html
<!-- 네이버 지도 SDK 도메인 사전 연결 -->
<link rel="preconnect" href="https://oapi.map.naver.com" />
<link rel="preconnect" href="https://nrbe.map.naver.net" />
<link rel="dns-prefetch" href="https://oapi.map.naver.com" />
<link rel="dns-prefetch" href="https://nrbe.map.naver.net" />
```

#### 각 속성의 역할

- **`preconnect`**: DNS 조회, TCP 핸드셰이크, TLS 협상을 미리 수행하여 연결 준비
- **`dns-prefetch`**: DNS 조회만 미리 수행 (preconnect보다 가벼움)

#### 효과

- ✔️ **지도 로딩 시간 단축**: 지도 SDK 로드 시 연결 설정 시간이 이미 완료되어 있어 빠르게 로드됨
- ✔️ **사용자 경험 개선**: 지도가 더 빨리 표시됨

---

## 🧪 Lighthouse 점수 관련 설명

> [!IMPORTANT]
> 중요: LCP 점수에 대한 설계 결정
> - 현재 Lighthouse 기준 LCP 점수는 **의도적으로 완전히 끌어올리지 않았습니다**.

### 배경

본 프로젝트는 **지도 SDK 기반 앱**이라는 특성상,  
지도 자체가 LCP 요소로 잡히는 구조입니다.

LCP 점수를 높이려면 다음과 같은 방법이 있습니다

1. 로딩 화면을 과도하게 오래 유지하여 LCP가 로딩 화면으로 잡히게 하기
2. 지도 로딩을 지연시켜 다른 요소를 LCP로 만들기

### 선택한 방향

현재 **FCP 점수가 충분히 준수**하며,  
로딩 화면을 과도하게 오래 유지하는 선택은 오히려 **UX 문제**가 발생할 수 있다고 판단했습니다.

따라서 이번 최적화에서는,

✔️ **LCP 자체를 조작하기보다는**  
✔️ **로딩 페이지 & 스켈레톤 UI를 통해 FCP를 최대한 앞당겨 사용자 체감 성능을 개선하는 방향**을 선택했습니다.

### 결과

- ✔️ **FCP 개선**: 초기 로딩 페이지를 통해 FCP가 크게 개선됨
- ✔️ **사용자 체감 성능 개선**: 하얀 화면 없이 빠르게 콘텐츠가 표시됨
- ✔️ **UX 유지**: 로딩 화면을 과도하게 오래 유지하지 않아 자연스러운 사용자 경험 제공

---

Made with 🐥 by **Team Haping**