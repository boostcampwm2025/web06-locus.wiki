## ⚠️ 동기 방식의 위험성

가장 단순한 구현은 스케줄러에서 FCM으로 직접 전송하는 것으로 아래와 같은 흐름으로 진행할 수 있었습니다.

```
스케줄러(매분) → Redis 조회 → FCM 전송 → 끝
```

하지만 이 방식에는 문제가 있었습니다.

1. **네트워크 일시 장애**: FCM 서버와 통신 실패
2. **FCM 서버 과부하**: 응답 지연 또는 타임아웃
3. **애플리케이션 크래시**: 전송 중 서버가 재시작되면 알림 소실

외부 서비스의 장애까지 제어하기에는 쉽지 않기 때문에 다른 방법을 생각해보았습니다.

## 🐰 RabbitMQ로 해결해보기

### 메시지 큐가 필요한 이유

문제를 분석해보니 핵심은 **"전송 실패 시 복구 불가능"** 이었습니다. 

스케줄러에서 직접 FCM을 호출하고 실패한 순간 해당 알림은 영원히 사라지게 됩니다.

따라서 "전송하기 전에 **안전한 곳에 먼저 저장**해두면 어떨까?" 와 같이 생각을 하게 되었고 메시지 큐를 사용해보기로 결정했습니다.

이를 통해 스케줄러는 "이 사람들에게 알림을 보내야 해"라는 **작업 지시서**만 큐에 넣고 끝낸 후 실제 전송은 별도의 워커가 큐에서 꺼내서 처리합니다.

```
스케줄러 → RabbitMQ 큐에 저장 (안전)
                ↓
            워커가 꺼내서 FCM 전송
                ↓
            실패하면? → 다시 큐에 넣음 (재시도)
```

### RabbitMQ를 선택한 이유

우리 프로젝트는 이미 Outbox Pattern을 위해 RabbitMQ를 사용하고 있었습니다.

따라서 추가 인프라 없이 기존 메시지 큐를 활용할 수 있었습니다.

**RabbitMQ의 장점**

- ✅ **메시지 지속성**: 디스크에 저장되므로 서버 재시작에도 안전
- ✅ **재시도 메커니즘**: 실패한 작업을 자동으로 다시 큐에 넣을 수 있음
- ✅ **부하 분산**: 워커를 여러 개 띄워 병렬 처리 가능
- ✅ **기존 인프라 활용**: 별도 설치나 학습 비용 없음

## ⏰ 연성 실시간 시스템

우리의 알림 시스템은 연성 실시간 시스템(Soft Real-time)입니다.

- 19:00 정각에 보내지 못해도 괜찮음
- 19:03이나 19:05에 보내도 OK (리마인드 목적)
- **하지만 아예 안 가는 것은 절대 안 됨**

이는 메시지 큐 사용하는데 있어 적합하다고 판단했습니다. 

일시적으로 FCM 서버에 부하가 걸려도 큐에 메시지가 쌓여있다가 **천천히 순차 처리**되면 됩니다. 

- 19:00 알림이 19:03에 가는 것은 문제없지만 아예 사라지는 것은 절대 안 되기 때문입니다.

## 전체 아키텍처

<img width="608" height="483" alt="image" src="https://github.com/user-attachments/assets/6b7f1c6b-8a62-4689-9464-b8909c266fab" />

## 🧑‍💻 핵심 구현

### 스케줄러: 배치 작업 발행

```tsx
@Cron('0 * 6-23 * * *')
async scheduleNotificationsBatch() {
  const time = formatDateToTime(new Date());
  
  // Redis에서 현재 시간의 알림 대상자 조회
  const notificationDatas = await this.getUsersForTime(time);
  if (notificationDatas.length === 0) return;

  // 100명씩 배치 분할
  const batches = [];
  for (let i = 0; i < notificationDatas.length; i += 100) {
    batches.push(notificationDatas.slice(i, i + 100));
  }

  // RabbitMQ에 배치 작업 발행
  await Promise.all(
    batches.map(batch =>
      this.notificationClient.emit('notification.send.batch', {
        notifyDatas: batch,
        attempt: 1  // 첫 시도
      })
    )
  );
}
```

### Consumer: 메시지 처리 및 재시도

```tsx
@EventPattern('notification.send.batch')
async handleNotificationBatch(payload) {
  const { notifyDatas, attempt } = payload;

  try {
    // FCM 배치 전송 → 실패한 사용자만 반환
    const failedUsers = await this.fcmService.sendDailyReminderBatch(notifyDatas);

    // 실패한 알림이 있으면 재시도
    if (failedUsers.length > 0) {
      if (attempt < 3) {
        // 재시도 큐에 추가
        this.notificationClient.emit('notification.send.batch', {
          notifyDatas: failedUsers,
          attempt: attempt + 1
        });
      } else {
        // 3회 재시도 실패 → 로그 및 알림
        this.logger.error(`Max retry reached: ${failedUsers.length} users`);
        // TODO: Slack 알림
      }
    }

    // 성공 처리
    channel.ack(message);
  } catch (error) {
    // 전체 실패 → 큐에 다시 넣기
    channel.nack(message, false, true);
  }
}
```

### 부분 실패 처리

FCM 배치 전송은 **부분 성공**이 가능합니다.

```
100명에게 전송 시도
→ 97명 성공
→ 3명 실패 (네트워크 오류)
```

만약 이 경우 100명 전체를 재시도하면 어떻게 될까요? 97명은 **중복 알림**을 받게 될 것이고 이는 사용자 경험을 좋지 않게 할 것입니다.

그래서 우리는 FCM 서비스에서 **실패한 사용자만 반환**하도록 구현했습니다. 

Consumer는 실패한 3명만 다시 큐에 넣어 재시도합니다.

## ☑️ 향후 개선 계획

현재 시스템에서 몇 가지 개선점이 있습니다.

### 모니터링 강화

현재는 로그만 남기지만 운영 중에는 실시간 대응이 필요합니다.

**계획**

- 재시도 3회 실패 시 Slack 알림
- 큐에 쌓인 메시지 수 모니터링 (Grafana)
- 평균 처리 시간 추적

### 배치 크기 동적 조정

현재는 고정 100명이지만 트래픽에 따라 조정하면 더 효율적일 것 같습니다.

**아이디어:**

- 피크 시간대(저녁 7-9시): 50명 배치 (빠른 처리)
- 한가한 시간대(오전): 200명 배치 (API 호출 절약)

## 🖐️ 마치며

이렇게 알림 시스템 도입 과정의 전체 과정을 살펴보았습니다.

1. **[Firebase] 푸시 알림 아키텍처**: FCM으로 개인화된 알림 전송 구현
2. **[Redis] 알림 상태 관리 전략**: 시간 버킷으로 O(1) 조회 달성
3. **[RabbitMQ] 비동기 알림 처리 구조**: 메시지 큐로 손실 방지 및 재시도 구현

각 기술의 선택은 "왜 필요한가?"에서 시작했고 "어떻게 해결할 것인가?"로 고민하고 적용해본 것 같습니다.

