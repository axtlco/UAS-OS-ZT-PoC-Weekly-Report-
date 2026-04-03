# Week-04-Report 

## 1. 4주차 개요

이번주에는 다음 5가지 내용을 조사 정리했다. 마찬가지로 NIST와 CISA 문서를 참고하여 추가 조사 후 아래 내용을 정리했다. 이번주 내용과 지금까지 정리된 자산 정의, 세그먼트 정의를 토대로 다음주부터는 실제 PoC 환경을 구축할 것이다. 

1. 기존 Zero Trust 개념 조사  
2. 접근 통제 정책 초안 설계  
3. 정책 구조 설계  
4. 접근 허용/차단 로깅 및 인증 흐름 설계  
5. 디바이스 상태 체크리스트 정의  

---

## 2. 기존 Zero Trust 개념 조사

### 2.1 Zero Trust의 기본 개념

Zero Trust는 “내부 네트워크에 있으므로 신뢰할 수 있다”는 컨센서스는 존재하지 않는다고 가정함에서 시작한다. 모든 리소스 접근 요청을 정책 기반으로 지속적으로 검증하는 보안 패러다임이다. 네트워크 경계 내부에 위치한다는 사실만으로는 신뢰를 부여하지 않으며 사용자와 디바이스, 애플리케이션, 데이터, 워크로드, 네트워크 환경 등의 속성을 종합적으로 고려하여 접근을 결정한다. 이런 철학을 바탕으로 Zero Trust의 핵심 원칙은 다음과 같다.

- 기본 거부(Default Deny)
- 최소 권한(Least Privilege)
- 세션 단위 및 요청 단위 재평가
- 리소스 중심(Resource-centric) 보호
- 지속적 검증(Continuous Verification)
- 사용자뿐 아니라 디바이스 상태까지 고려한 접근통제

### 2.2 Zero Trust의 논리 구성요소

Zero Trust Architecture는 일반적으로 다음 세 요소로 설명할 수 있다.

- **Policy Engine (PE)**: 접근 요청을 평가하고 허용/차단/제한 여부를 결정하는 핵심 판단 모듈
- **Policy Administrator (PA)**: PE의 결정을 바탕으로 세션을 생성, 수정, 종료하고 인증 토큰 또는 접근 세션을 관리하는 모듈
- **Policy Enforcement Point (PEP)**: 실제 리소스 앞단에서 요청을 가로채고, 정책 결정을 집행하는 게이트웨이 또는 프록시

이 구조는 PoC 환경에서 다음과 같이 매핑할 수 있다. 

- PE → 정책 평가 모듈
- PA → 인증/인가 및 세션 발급 관리 모듈
- PEP → API Gateway / Policy Gateway / Reverse Proxy

### 2.3 UAS 환경에서의 Zero Trust 해석

UAS OS에서는 일반 IT 자산과 다르게 보안 사고가 데이터 유출에 그치지 않고 운영 장애, 임무 실패, 물리적 오동작으로 이어질 수 있다. 따라서 Zero Trust를 적용할 때 다음 두 요소가 특히 중요하다.

1. **Identity만으로는 충분하지 않다.**  
   정상 계정으로 로그인한 사용자라도, 사용하는 GCS나 Admin 단말이 감염되거나 정책 위반 상태일 수 있다.

2. **리소스 민감도에 따라 정책이 달라져야 한다.**  
   텔레메트리 조회와 관리 정책 수정은 위험도가 다르므로 동일한 접근 정책을 적용해서는 안 된다.

따라서 본 PoC에서는 **사용자 정보 + 디바이스 상태 + 접근 리소스 + 수행 행위 + Zone 맥락**을 함께 반영하는 정책 모델을 적용한다.

---

## 3. 접근 통제 정책 초안 설계

### 3.1 정책 판단 입력 요소

| 분류 | 속성 | 예시 |
|---|---|---|
| Subject | 사용자/주체 정보 | operator, admin, developer, service |
| Device | 디바이스 정보 | gcs, admin-endpoint, robot-node |
| Resource | 접근 대상 자산 | telemetry API, management API, config endpoint |
| Action | 수행 행위 | read, control, write, update, approve |
| Environment | 운영 맥락 | source zone, time, network path |
| Posture | 장치 상태 | healthy, degraded, unhealthy, unknown |

### 3.2 기본 정책 원칙

1. **기본 거부(Default Deny)**  
   명시적으로 허용되지 않은 요청은 차단한다.

2. **최소 권한(Least Privilege)**  
   각 역할은 필요한 최소 리소스와 최소 행위만 허용한다.

3. **민감 리소스의 강화된 검증**  
   관리 API, 구성 변경, 정책 수정과 같은 민감 리소스는 role, MFA, posture를 모두 만족해야 한다.

4. **세션/요청 단위 평가**  
   단순 로그인 성공만으로 장기 신뢰를 부여하지 않고, 요청 시점마다 정책을 재평가한다.

5. **모든 판단 결과 로깅**  
   허용/차단 여부와 관계없이 모든 요청을 감사 로그로 남긴다.

### 3.3 역할 기반 정책 예시

#### (1) Operator
- 허용: 텔레메트리 조회, 제한된 기체 제어, 임무 상태 조회
- 차단: 구성 변경, 정책 수정, 관리자 기능 접근

#### (2) Admin
- 허용: 정책 변경, 관리 API 접근, 로그 대시보드 조회
- 조건: MFA 필수, posture 정상, Admin Zone에서 접근

#### (3) Developer
- 허용: 제한된 디버깅 및 테스트 환경 접근
- 차단: 운영 중인 Mission 자산에 대한 직접 제어

#### (4) Service/Device
- 허용: 등록된 robot node의 상태 보고, 로그 전송, 텔레메트리 송신
- 차단: 인가되지 않은 관리 API 호출

### 3.4 정책 예시 규칙

구현 중 최대한 정책 규칙을 간단하게 구현할 수 있도록 정책은 yaml 파일 혹은 json 파일로 구현할 계획이다. 

```yaml
policies:
  - id: allow_operator_telemetry_read
    subject:
      role: operator
    device:
      type: gcs
      posture: healthy
    resource:
      zone: mission
      name: telemetry
    action: read
    effect: allow

  - id: deny_operator_config_write
    subject:
      role: operator
    resource:
      zone: management
      name: config
    action: write
    effect: deny

  - id: allow_admin_config_write
    subject:
      role: admin
    device:
      posture: healthy
      mfa: true
    resource:
      zone: management
      name: config
    action: write
    effect: allow
```

---

## 4. 정책 구조 설계

### 4.1 계층적 정책 구조

본 프로젝트에서는 정책을 세 계층으로 나누어 설계한다.

#### (1) Zone-level Policy
어느 Zone에서 어느 Zone으로 접근할 수 있는지를 결정한다.

예시:
- Control → Mission: 제한 허용
- Control → Management: Gateway 경유 일부 허용
- External → Mission: 차단

#### (2) Resource-level Policy
같은 Zone 내부에서도 어떤 리소스에 접근 가능한지를 결정한다.

예시:
- telemetry.read: 허용
- management.status.read: 제한 허용
- management.config.write: admin만 허용

#### (3) Action-level Policy
같은 리소스에 대해서도 어떤 행위까지 허용할지를 결정한다.

예시:
- read: operator 허용
- write: admin만 허용
- approve/delete: 별도 고위험 정책 적용

### 4.2 정책 평가 순서

접근 요청은 아래 순서로 평가한다.

1. 인증 성공 여부 확인
2. 사용자/서비스/디바이스 등록 여부 확인
3. 디바이스 posture 상태 확인
4. source zone → destination zone 허용 여부 확인
5. resource/action 정책 확인
6. 최종 결과 결정 (allow / deny / limited)
7. 접근 결과 및 사유 로깅

### 4.3 정책 결정 결과 유형

| 결과 | 의미 | 예시 |
|---|---|---|
| allow | 정상 허용 | operator가 telemetry read |
| deny | 접근 차단 | operator가 config write 시도 |
| limited | 제한적 허용 | degraded posture 상태에서 read-only 허용 |

---

## 5. 인증 흐름 및 접근 허용/차단 로깅 설계

### 5.1 사용자 인증 흐름

사용자 기반 인증 흐름은 다음과 같이 설계한다.

1. 사용자가 GCS 또는 Admin Endpoint에서 로그인 요청
2. Auth Service가 사용자 자격 증명 검증
3. 필요 시 MFA 수행
4. 성공 시 short-lived token 발급
5. 이후 API 요청 시 token + posture + policy를 함께 재평가

### 5.2 서비스/디바이스 인증 흐름

장치 또는 서비스는 다음 흐름으로 인증한다.

1. robot node / gcs / internal service가 장치 ID 기반 등록 요청
2. Auth Service 또는 Policy Gateway가 등록 여부 확인
3. posture heartbeat 또는 상태 보고 수신
4. 조건 충족 시 제한된 서비스 토큰 또는 세션 부여
5. 허용된 엔드포인트에만 접근 허용

### 5.3 인증·인가 흐름 개념도

```text
User/Device
   -> Policy Gateway
   -> Auth Service (authentication)
   -> Posture Check Service
   -> Policy Engine
   -> Decision: allow / deny / limited
   -> Target Resource (Management API / Telemetry / etc.)
   -> Central Log Collector
```

### 5.4 접근 로그 설계

모든 접근 요청은 허용/차단 여부와 관계없이 다음 정보를 기록한다.

| 필드 | 설명 |
|---|---|
| timestamp | 요청 시각 |
| request_id | 요청 식별자 |
| subject_id | 사용자/서비스 ID |
| subject_role | 역할 |
| device_id | 접근에 사용된 디바이스 식별자 |
| device_posture | 장치 상태 |
| source_zone | 요청 출발 Zone |
| destination_zone | 목적지 Zone |
| resource | 접근 대상 리소스 |
| action | 수행 행위 |
| decision | allow / deny / limited |
| reason_code | 결정 사유 코드 |
| policy_id | 적용된 정책 ID |
| session_id | 세션 식별자 |
| auth_result | 인증 결과 |
| mfa_used | MFA 사용 여부 |

### 5.5 reason_code 예시

- AUTH_FAILED
- MFA_REQUIRED
- DEVICE_UNREGISTERED
- DEVICE_POSTURE_UNHEALTHY
- ZONE_NOT_ALLOWED
- RESOURCE_ACTION_DENIED
- POLICY_MATCH_ALLOW

### 5.6 이상 징후 탐지를 위한 핵심 로깅 포인트

- 반복 로그인 실패
- posture 불량 상태에서 관리 API 접근 시도
- operator의 관리자 기능 호출 시도
- 비등록 장치의 API 요청
- External Zone 경유 우회 접근 시도
- 짧은 시간 내 deny 이벤트 급증

---

## 6. 디바이스 상태 체크리스트 정의

절대 실제 운영 환경에서는 사용자 인증만으로 충분하지 않을 것이다. 따라서 디바이스의 보안 상태를 함께 점검하는 **device posture 기반 접근통제**를 적용해야 한다. 아래는 그 디바이스 체크리스트에 대한 표다. 

### 6.1 공통 posture 체크 항목

| 항목 | 의미 | 평가 결과 예시 |
|---|---|---|
| Device Registered | 승인된 장치인지 여부 | pass / fail |
| Agent Alive | 보안 agent 또는 heartbeat 정상 여부 | pass / fail |
| Approved Version | 허용된 소프트웨어 버전인지 | pass / fail |
| Config Integrity | 주요 설정 해시 무결성 여부 | pass / fail |
| Last Check Freshness | 최근 점검 시각이 유효한지 | fresh / stale |
| Interface Exposure | 금지된 관리 포트 노출 여부 | pass / fail |
| Credential State | 기본 비밀번호/만료 자격증명 여부 | pass / fail |

### 6.2 GCS / Operator Device 추가 항목

- GCS 애플리케이션 버전이 승인 목록에 포함되는가?
- 로컬 정책 파일 해시가 정상인가?
- 최근 비정상 프로세스 또는 이상 행위가 감지되지 않았는가?
- 불필요한 관리자 권한 상승이 발생하지 않았는가? 

### 6.3 Admin Endpoint 추가 항목

- MFA 사용 가능 상태인가
- posture agent가 정상 동작하는가
- 정책 변경 도구 버전이 승인 상태인가
- 승인된 admin device 목록에 포함되는가

### 6.4 Robot / UAS Node 추가 항목

- 등록된 node ID인가
- heartbeat가 정상적으로 도착하는가
- onboard software version이 승인 상태인가
- config drift가 감지되지 않았는가
- 비허용 포트가 노출되어 있지 않은가

### 6.5 posture 상태 분류

| 상태 | 의미 | 접근 정책 |
|---|---|---|
| Healthy | 모든 핵심 조건 통과 | 민감 리소스 접근 가능 |
| Degraded | 일부 비핵심 조건 실패 | 제한적 접근 또는 read-only |
| Unhealthy | 핵심 조건 실패 | 민감 리소스 접근 차단 |
| Unknown | 상태 보고 없음 | 기본 차단 |

---

## 7. 최종 Zero Trust 정책 모델 구상

### 7.1 핵심 구성요소 매핑

| Zero Trust 구성요소 | PoC 내 구현 대상 |
|---|---|
| Policy Engine | 정책 평가 모듈 |
| Policy Administrator | 토큰/세션 발급 및 정책 반영 모듈 |
| Policy Enforcement Point | Policy Gateway / API Gateway |
| Auth Service | 로그인, 토큰, MFA 처리 |
| Posture Check Service | 장치 상태 수집 및 posture 평가 |
| Central Log Collector | 모든 접근 및 정책 판단 로그 수집 |

### 7.2 정책 판단식 예시

접근 허용은 아래 조건을 모두 만족해야 한다.

```text
접근 허용 =
인증 성공
AND 등록된 사용자/장치
AND 허용된 source zone
AND 요구 role 충족
AND device posture 정상
AND resource-action 정책 일치
```

### 7.3 리소스별 권장 정책 수준

| 리소스 | operator | admin | service/device |
|---|---|---|---|
| telemetry.read | 허용 | 허용 | 제한 허용 |
| mission.control | 제한 허용 | 제한 허용 | 불가 |
| management.status.read | 제한 허용 | 허용 | 불가 |
| management.config.write | 불가 | posture+MFA 시 허용 | 불가 |
| logs.read | 불가 또는 제한 | 허용 | 불가 |
| status.report | 불가 | 불가 | 등록된 device만 허용 |
