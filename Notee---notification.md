# Notee 소개
알림 (Notification) 행위를 플랫폼화한다.

## 용어 정의
**알림 발생 방식**
- Self : 서비스 관리자가 별도의 알림 요청없이도 Notification 에서 자체적으로 알림 발생 
- Passive : 서비스 관리자 혹은 사용자가 특정 행위를 통해 Notification 의 Api 를 호출해 알림 발생

**NotificationMethod** : 알림 방식
- **Cycle** : 주기 알림
  - 매주 목요일 20:00 에 알림 전송
- **Topic** : 주제 알림
  - Topic 이 작성자 일 경우
    - 작성자가 글을 쓰면 해당 작성자 topic 을 구독하고있는 구독자들에게 일괄 알림 전송
  - Topic 이 광고 수신 동의자일경우
    - 서비스 관리자가 Api call 을 통해 광고 수신 동의자들에게 일괄 광고 알림 전송
- **Single** : 단독 알림
  - 특정 사용자에게 단독으로 알림 전송

**NotificationInfo** : 알림 정보
알림 정보는 플랫폼 관리자에 별도로 신청해야한다.
- 서비스 정보
  - ex) Smeem
- 알림 방식 (NotificationMethod)
  - ex) CYCLE
- 알림 유형 (NotificationType)
  - ex) TRAINNING
- 알림 제목
  - ex) 일기 트레이닝 알림
- 알림 내용
  - ex) 일기를 작성할 시간입니다!

# Api
## Manager
### Cycle Notification
#### 주기 알림 등록
- 필요 값, Mandatory
  - `Service`, `UserId`, `NotificationMethod`, `NotificationType`, `시간 정보`
- 특정 서비스가 등록한 알림 정보에 맞춰 특정 사용자가 알림 등록
  - ex) Smeme 의 사용자 "user-123" 이 Smeme 의 CYCLE 알림 방식의 TRAINNING 알림 유형을 매주 목요일 20:00 로 등록

#### 주기 알림 제거
- 필요 값, Mandatory
  - `Service`, `UserId`, `NotificationMethod`, `NotificationType`, `Target Topic 정보`

- 특정 서비스가 등록한 알림 정보에 맞춰 특정 사용자가 등록한 알림 제거
  - ex) Smeme 의 사용자 "user-123" 이 Smeme 의 CYCLE 알림 방식의 TRAINNING 알림 유형을 취소

### Topic Notification
- 특정 서비스가 등록한 알림 정보에 맞춰 특정 사용자가 알림 등록
  - ex) Smeme 의 사용자 "user-123" 이 Smeme 의 TOPIC 알림의 FOLLOWING 알림 유형을 ""

### Single Notification

### 사용자
#### 사용자 등록
- 최소 1 device 등록 필요

#### 사용자 제거
- 모든 등록된 device 제거

### Device
#### 디바이스 변경 (replace)
- 최소 1 device per request
- 멱등성 보장
#### 디바이스 추가 등록 (append)
- 멱등성 보장
#### 디바이스 제거
- 최소 1 device per user 유지
- 멱등성 보장

### Topic
## Executor
- 글을 작성한다.
  - `POST /v{version}/writing`
- 글을 수정한다.
  - full
    - `PUT /v{version}/writing/{writingId}`
  - partial
    - `PATCH /v{version}/writing/{writingId}`
- 글을 삭제한다.
  - erase each (단건)
    - `DELETE /v{version}/writing/{writingId}`
  - erase many (다건)
    - `DELETE /v{version}/writing?writingId=`
  - clear (전체)
    - `DELETE /v{version}/writing`

### depth CRUD
- 자식 글을 작성한다.
  - `POST /v{version}/writing/{parentWritingId}`

## 적용 방식
#### Mandatory
- header
  - serviceToken
    - 요청 서비스의 플랫폼 사용 인증 토큰
  - userId
    - 요청자 구분자

# 설계
### metadata on MySQL