<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:E6E6FA,50:FADADD,100:FFE4E1&width=1280&height=200&section=header&text=Map%20Lazy%20Loading%20SDK&fontSize=60&fontColor=5C4A6A&animation=fadeIn&fontAlignY=40&desc=Needed%20moment%20only%20%7C%20SDK%20loading&descColor=7A6A7A&descAlignY=70&descAlign=60">

> _어떻게 `필요한 순간`에만 지도를 깨울 것인가_

</div>

---

> [!NOTE]
> **Implementation References**
> - [#141: SDK 초기화 이전 접근으로 발생한 ReferenceError 이슈](https://github.com/boostcampwm2025/web06-locus/issues/141)
> - [#144: UI 라우팅 분리 및 지도 SDK 로딩 안정화 작업](https://github.com/boostcampwm2025/web06-locus/pull/144)

## 1. 풍요 속의 빈곤, SDK의 역설

지도 기반 서비스에서 지도 SDK는 필수적인 엔진입니다.  
하지만 이 엔진은 매우 무겁습니다.

### 🗺️ 왜 지도 SDK는 유독 무거울까?
지도 라이브러리는 일반적인 UI 라이브러리와 궤를 달리합니다. 
| 구분 | 설명 |
| --- | --- |
| **방대한 엔진** | 수천 개의 타일(Tile) 데이터를 실시간으로 조합하고 <br>렌더링하는 전용 그래픽 엔진을 포함합니다. |
| **복잡한 연산** | 지구의 곡률을 평면에 투영하는 좌표계 변환 및 <br>지오메트리 계산 로직이 내장되어 있어 코드 베이스 자체가 거대합니다. |
| **리소스 집약** | 폰트, 스프라이트 이미지, 지도 타일 등 <br>초기 구동을 위해 수많은 정적 리소스 로드가 동반됩니다. |


서비스 특성상 저희 팀은 이 강력한 SDK에 의존적일 수밖에 없지만,   
그 **의존성이 사용자의 첫 경험을 망치지 않도록** 통제해야 했습니다.

모든 페이지에서 이 엔진을 미리 예열(로드)해둔다면,  
정작 지도가 필요 없는 `로그인`이나 `기록 목록` 페이지에서조차 <br>사용자는 무거운 자원을 짊어지고 시작하는 성능 저하를 경험하게 됩니다.

<img src="https://i.pinimg.com/236x/ab/53/f7/ab53f7e942473fea50309bb4b5b8ced0.jpg" alt="착잡" width=200>

우리는 이 **기능에 숨겨진 성능 저하**라는 역설을 해결하기 위해,   
지도가 정말로 필요한 순간에만 깨어나는 **지능형 로딩 전략**을 설계했습니다!

---

## 2. 무엇이 사용자 경험을 방해하는가?

지도 SDK는 일반적인 라이브러리와 달리 독특한 로딩 생명주기를 가집니다.  
아래 타임라인처럼, 
- 스크립트가 로드된 이후에도 실제 객체를 생성하기까지는
- `인증 및 초기화`라는 **비가시적인 단계**를 거쳐야 합니다.

<img src="https://i.imgur.com/xRhu7lr.png" alt="지도 SDK 로딩 타임라인" width=600>

우리는 이 과정에서 발생하는 세 가지 기술적 제약을 해결해야 했습니다.

| 단계 | 문제 유형 | 설명 |
| --- | --- | --- |
| **Step 1–2** | 불필요한 자원 점유 | 지도와 무관한 페이지에서도 SDK 스크립트가 로드되어<br>네트워크 대역폭을 점유하고 초기 진입 속도를 저하시킵니다. |
| **Step 3** | 비동기 로딩의 간극 | 스크립트 로드 이후에도 인증 및 초기화가 완료되기 전까지는 지도 객체를 생성할 수 없으며,<br>이 시점을 무시하면 런타임 에러가 발생합니다. |
| **Step 4** | 렌더링 전제 조건 | SDK가 준비 완료 상태여도, <br>지도를 담는 HTML 요소의 크기가 0이면 엔진은 정상적으로 렌더링되지 않습니다. |

> [!IMPORTANT]
> 지도 SDK가 정상적으로 렌더링되기 위해서는 다음 두 조건이 모두 충족되어야 합니다.
> - SDK 준비 완료
> - DOM 레이아웃 확정 (width, height > 0)


---

## 3. 해결을 위한 고민과 선택

우리는 초기 로딩 속도와 실행 안정성을 모두 확보하기 위해 **지능형 로딩 전략**을 최종 선택했습니다.

| 접근 방식 | 장점 | 단점 | Locus의 선택 |
| :--- | :--- | :--- | :--- |
| **전역 로드 (Static)** | 구현이 매우 단순함 | 초기 로딩 속도 저하, 자원 낭비 | 기각 |
| **단순 동적 로드** | 필요한 페이지에서만 로드 가능 | 중복 요청 발생 및 로딩 중 에러 위험 | 기각 |
| **지능형 로딩 전략** | 최적의 성능과 안정성 보장 | 구현 복잡도가 높음 | **최종 선택** |

---

### 🤔 왜 단순 동적 로드로는 부족했을까?

단순히 지도가 필요한 시점에 스크립트를 부르는 것만으로는 안정성을 보장할 수 없습니다. <br>Locus가 도입한 전략의 차별점은 다음과 같습니다.

#### 1) 중복 요청 및 Race Condition 해결
여러 컴포넌트가 동시에 지도를 호출할 때 발생하는 **Race Condition**를 제어해야 합니다.

<img src="https://i.imgur.com/hMfL8XP.png" alt="SDK 로딩 전략 비교 분석" width=600>

| 구분 | 단순 동적 로드 | Locus의 지능형 로딩 전략 |
| --- | --- | --- |
| **호출 방식** | 각 컴포넌트가 필요 시점마다 SDK 스크립트를 개별 호출 | 최초 요청 시 생성된 **단일 Promise**를 모든 컴포넌트가 공유 |
| **중복 요청** | 중복된 스크립트 로드 요청 발생 가능 | 싱글톤 제어로 중복 요청 원천 차단 |
| **네트워크 비용** | 불필요한 자원 낭비 발생 | 단 한 번의 로드로 네트워크 비용 최소화 |
| **실행 안정성** | 로드 타이밍이 꼬일 경우 에러 리스크 존재 | 모든 호출이 동일한 로딩 상태를 대기하여 안정성 확보 |

#### 2) 비가시적 단계의 정교한 제어 (rAF)
구조적 결함을 해결했더라도, **언제 지도를 그릴 것인가**라는 타이밍 문제가 남습니다.

<img src="https://i.imgur.com/xRhu7lr.png" alt="지도 SDK 로딩 타임라인" width=600>


- **타임라인의 간극 해결**<br>`인증 및 초기화` 단계와 `DOM 레이아웃 계산` 완료 시점을 맞추기 위해, <br>브라우저의 리페인트 주기에 맞춘 **rAF(requestAnimationFrame) 폴링 로직**을 도입했습니다.
- **안전성 확보**<br>지도가 그려질 '그릇(DOM)'의 크기가 확정된 찰나를 포착하여 엔진을 깨움으로써, 렌더링 깨짐 현상을 방지합니다.

#### 🛠️ 핵심 구현 코드
```ts
// src/shared/hooks/useMapInstance.ts
const waitForContainerSize = (): Promise<boolean> => {
  return new Promise((resolve) => {
    const check = () => {
      const container = mapContainerRef.current;
      
      // 컨테이너가 없거나 이미 인스턴스가 있다면 종료
      if (!container || mapInstanceRef.current) return resolve(false);

      // 컨테이너의 크기가 확정(Layout 완성)된 찰나에 실행
      if (container.offsetWidth > 0 && container.offsetHeight > 0) {
        resolve(true);
      } else {
        // 다음 프레임에서 재확인 (브라우저 최적화 활용)
        requestAnimationFrame(check);
      }
    };
    check();
  });
};
```

> [!NOTE] 
> 이 로딩 전략은 단순히 언제 부르냐를 넘어,  
> 어떤 상태에서 안전하게 깨우느냐에 대한 Locus의 해답입니다.

---

## 4. Locus의 지능형 `지도 깨우기` 프로세스

우리는 단순히 스크립트를 부르는 것을 넘어, 사용자 경험을 저해하지 않는 정교한 **지도 초기화 파이프라인**을 구축했습니다.

<img src="https://i.imgur.com/nDvTTmM.png" alt="Locus: 지도 깨우기 프로세스" width=600>

이 프로세스는 크게 세 가지 방어 기제를 통해 **런타임 에러 없는 즉시 사용 가능한 지도 객체**를 보장합니다.  

#### ① Laze Loading (초기 로드 보호)
지도 라우트 진입 전까지 리소스를 0으로 유지하여 불필요한 대역폭 낭비를 차단합니다.

#### ② Singleton Loader (Race Condition 방지)
단일 Promise 공유를 통해 중복 요청을 막고,
동시 다발적인 초기화 호출에도 안정적으로 대응합니다.

#### ③ Ready + rAF Sync (안정적 렌더링)
- **SDK Ready**: 네이버 서버의 인증 및 엔진 초기화 완료를 대기합니다. 
- **Layout Sync**: 브라우저 렌더링 사이클(`requestAnimationFrame`)에 동기화하여, <br>지도 컨테이너의 크기가 확정된 **최적의 찰나**에 지도를 깨웁니다. 

> [!TIP] 
>  📌 **왜 `requestAnimationFrame`인가요?**   
>`setTimeout`과 달리 브라우저의 렌더링 파이프라인(Layout/Paint)과 동기화되기 때문입니다. <br>브라우저가 다음 화면을 그리기 위해 **Layout을 확정하는 최적의 시점**에 맞춰 컨테이너 크기를 확인하므로, <br>0.1초의 찰나라도 지도가 찌그러져 보이는 현상을 원천 봉쇄할 수 있습니다.

결과적으로 사용자는 어떤 네트워크 환경에서도 **끊김 없는 진입**과 **신뢰할 수 있는 지도 서비스**를 경험하게 됩니다.


---

## 5. Logic Flow: 지능형 로딩의 실제 실행 흐름

지능형 로딩 전략은 모든 조건이 충족되어야만  
다음 단계로 진행되는 직렬 제어 구조를 가집니다.

<img src="https://i.imgur.com/vEqvxpO.png" alt="logic=flow" width=400>

단순 코드 실행 순서가 아닌 `상태의 완성`에 집중합니다.

| 성공 조건 | 검증 내용 |
| --- | --- |
| **Network** | SDK 스크립트 로드가 완료되고, <br>싱글톤 Promise가 정상적으로 resolve된 상태 |
| **Authentication** | Naver Maps 엔진 내부의 비가시적 초기화 및 <br>인증 과정이 성공적으로 완료된 상태 |
| **Layout** | requestAnimationFrame을 통해 <br>확인된 지도 컨테이너의 크기 확보 (width, height > 0) |

---

*마지막 업데이트: 2026-02-02*
