# Week-02-Report 

## 1. 2주차 개요

2주차에는 Physical AI 운영 환경을 위한 세그먼트 대상 자산 정의를 하고 주요 위협 시나리오를 구성했다. 이후 PoC 구현 과정에서 해당 세그먼트 자산을 기반으로 Zone을 설정할 것이고 PoC 시연 때 주요 위협 시나리오를 토대로 공격을 진행해서 보안과 거버넌스가 제대로 이뤄지는지 확인할 것이다. 문제를 단순화하기 위해 Physical AI 중에서도 UAS/드론을 운용한다고 가정했다. 그러나 단순히 개인이 드론을 다루듯 드론 비행 제어 환경을 다루는 것이 아니라 조직 단위의 운영, 보안, 거버넌스를 고려한 UAS 운용 환경을 모델링할 것이다. 이를 확장하여 망분리/세그먼트, 정책 기반 접근 통제 그리고 중앙 로그 수집 및 이상 징후 탐지 체계를 설계할 수 있는 기반을 마련할 것이다. 

세그먼트 대상 자산을 정의하기 위해서 개별 서버나 노드를 바텀업 방식으로 나열하기보다는 먼저 **UAS 운영체계가 어떤 상위 구성요소로 이루어지는지**를 파악했다. 그 위에서 실제 보호해야 할 디지털 자산을 도출하는 탑다운 방식의 접근으로 세그먼트 대상 자산을 정의했다. FAA 및 NATO 계열 자료에서는 UAS의 기본 구성요소를 대체로 **기체(Air Vehicle), 지상 통제 스테이션(Ground Control Station), Command and Control Link, Payload 및 Mission/Data Exploitation 요소**로 설명하고 있다. 이는 UAS 운용 환경을 구성하는 대표적인 상위 기능 분류로 볼 수 있다. 또한 이 프로젝트는 단독 운용 드론 수준을 넘어서 운영, 보안 그리고 거버넌스를 고려한다. 따라서 기본 UAS 운용 구성요소 위에 Management API, Policy Gateway, 중앙 로그/탐지 서버, 관리자 단말, 외부 연계 저장소와 같은 확장 자산을 추가로 고려한다. 이는 NIST Zero Trust Architecture가 정책 엔진, 정책 관리자, 지속 진단 및 상태 정보를 접근 결정의 핵심 요소로 다루는 구조와도 부합한다. 앞으로도 계속 언급될 문서들이지만 이 프로젝트의 PoC 설계와 구현을 위해 NIST의 Zero Trust Architecture 문서와 CISA 리포트를 많이 참고했다.  

- NIST Zero Trust Architecture : https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-207.pdf
- CISA Report : https://www.cisa.gov/sites/default/files/2024-08/Connected%20Communities%20Guidance%20-%20Zero%20Trust%20to%20Protect%20Interconnected%20Systems%20%28508%29.pdf

---

## 2. UAS 운영체계의 상위 구성요소

세그먼트 대상 자산을 정의하기에 앞서 UAS 운영체계를 다음과 같은 상위 기능 구성요소로 분해했다. 이후 탑다운 방식으로 자산을 소규모로 정의했다. 

### 2.1 Air Vehicle / Onboard Segment
기체 내부에서 비행, 제어, 센서 처리 및 onboard 연산을 수행하는 영역이다.  
여기에는 드론 본체, flight controller, onboard computer, 센서 및 액추에이터, onboard control software 등이 포함된다.

### 2.2 Ground Control Segment
운영자 또는 조종자가 임무를 제어하고 기체 상태를 확인하는 지상 통제 영역이다.  
대표적으로 Ground Control Station(GCS), operator workstation, mission planner/control UI 등이 포함된다.

### 2.3 C2 / Data Link Segment
기체와 지상 통제 시스템 사이에서 제어 명령, 상태 정보, 텔레메트리, 영상 또는 데이터가 전달되는 통신 영역이다.  
여기에는 command and control link, telemetry link, radio/modem, routing component 등이 포함된다.

### 2.4 Mission Data / Payload Segment
기체에 탑재된 센서 및 페이로드와 관련된 데이터 수집, 처리, 저장, 분석 영역이다.  
예를 들어 카메라, 센서 처리 모듈, media store, payload analytics service 등이 포함될 수 있다.

### 2.5 Operations / Enterprise Support Segment
기본적인 드론 운용을 넘어 조직 단위의 운영 관리, 정책 집행, 모니터링, 외부 연계 기능을 수행하는 영역이다.  
여기에는 fleet management backend, cloud platform, admin console, policy engine, logging/monitoring infrastructure 등이 포함된다. 상용 드론 운영 플랫폼들은 실제로 클라우드 기반 운영 관리, 원격 제어, 통합 API를 제공하고 있다. 

---

## 3. 세그먼트 대상 자산 정의

위 상위 구성요소를 바탕으로 실제 보안 세그먼트 설계의 대상 자산을 아래와 같이 정의했다. NIST 문서에서도 제안하지만 세그먼트 대상 자산은 단순히 entity로 구분하기 보다는 실제 운용 방식을 미리 고려하고 이를 기반으로 Zone을 어떻게 구성할 지 구상해야 한다. 그리고 이 Zone에 엮일만한, 분리 가능한 자산들끼리 세그먼트를 결정한다.

### 3.1 기본 UAS 운영 자산

기본 UAS 운영 자산은 드론이 실제로 비행 및 임무 수행을 위해 갖는 핵심 구성요소들이다.

| 구분 | 자산 | 설명 |
|---|---|---|
| Air Vehicle / Onboard | UAS/Robot Node | 드론 또는 로봇 본체에 해당하는 핵심 노드 |
| Air Vehicle / Onboard | Onboard Compute | 기체 내부의 임베디드 연산 자원 및 onboard 제어 소프트웨어 |
| Ground Control | Ground Control Station (GCS) | 운영자가 드론을 제어하고 상태를 확인하는 지상 통제 시스템 |
| Ground Control | Operator Workstation | 실제 운영자가 사용하는 단말 또는 제어 UI 실행 환경 |
| C2 / Data Link | Telemetry Endpoint / Link Component | 기체와 지상 간 상태/명령/텔레메트리 전달 경로 |
| Mission Data / Payload | Payload Data Service | 센서 또는 페이로드 데이터 처리 기능 |
| Mission Data / Payload | Media / Mission Data Store | 수집된 영상 또는 임무 데이터 저장 자산 |

### 3.2 운영 보안 거버넌스 확장 자산

운영 보안 거버넌스 검증을 위해 추가되는 자산은 기본 운용에는 필수적이지 않을 수 있으나 조직 차원의 관리, 통제체계를 구현하기 위해 필요하다.

| 구분 | 자산 | 설명 |
|---|---|---|
| Management / Control Backend | Management API Server | 관리 및 관제 기능을 제공하는 API 또는 백엔드 서버 |
| Policy / Access Control Plane | Policy Gateway / Auth Service | 접근 정책 평가 및 인증/인가 기능 수행 |
| Security Monitoring | Central Log Collector | 각 자산의 이벤트/접근/정책 판단 로그를 중앙 수집 |
| Security Monitoring | Detection / Alert Engine | 이상 징후 탐지 및 경보 발생 기능 수행 |
| Admin / Dev | Admin Endpoint | 관리자 또는 운영자가 사용하는 고권한 단말 |
| Admin / Dev | Developer Endpoint | 개발 및 유지보수 작업에 사용하는 단말 |
| External Integration | Cloud Storage / External Update Source | 외부 연계 저장소 또는 업데이트 소스 |
| Integrity Support | Device Posture / Config Monitor | 디바이스 상태 검증 및 구성 변경 감지 기능 수행 |

### 3.3 최종 세그먼트 대상 자산 관점

정리하면 본 PoC의 세그먼트 대상 자산은 다음 두 계층으로 구성된다.

1. **기본 UAS 운영 자산**
   - UAS/Robot Node
   - Onboard Compute
   - Ground Control Station
   - Operator Workstation
   - Telemetry/Link Component
   - Payload Data Service
   - Mission Data Store

2. **운영 보안 거버넌스 확장 자산**
   - Management API Server
   - Policy Gateway / Auth Service
   - Central Log Collector
   - Detection / Alert Engine
   - Admin/Developer Endpoint
   - Cloud Storage / External Update Source
   - Device Posture / Config Monitor

이러한 자산들은 기능, 민감도, 통신 요구, 신뢰 수준이 다르므로 동일한 네트워크 평면에 둘 경우 침해 확산 가능성이 커진다. NIST는 segmentation을 통신 요구와 보안 요구가 유사한 자산들로 security zone을 정의하고 zone 간 허용 통신만 남기는 방식으로 설명하고 있다. 

---

## 4. 세그멘테이션 필요성 및 접근 방향

기본적인 단독 운용 UAS 환경은 기체, GCS, C2 link만으로도 구성될 수 있으나, 본 연구가 목표로 하는 것은 단순 운용이 아니라 운영 보안 거버넌스이다. 따라서 단독 운용 구조만으로는 다음과 같은 한계가 존재한다.

- 관리자 및 운영자 권한의 분리 부족
- 정책 집행 지점 부재
- 중앙 로그 수집 및 감사 기능 부족
- 비인가 구성 변경에 대한 탐지 미흡
- 외부 연계 자산에 대한 통제 부족

이에 따라 이번 프로젝트에서는 기본 UAS 운용 구조 위에 보안 거버넌스 확장 자산을 추가하여 이후 **Zone 기반 세그멘테이션**, **정책 기반 접근통제**, **마이크로 세그멘테이션**, **중앙 로그 및 이상 탐지** 체계로 확장할 수 있도록 한다. NIST Zero Trust Architecture는 네트워크 위치가 아닌 사용자, 디바이스, 워크로드, 정책, 지속 검증 정보를 바탕으로 자원 접근을 통제해야 한다고 설명한다. 이는 본 PoC의 정책 기반 세그멘테이션 방향과 일치한다. 

---

## 5. 주요 위협 시나리오 정의

세그먼트 설계는 단순히 자산을 분류하는 작업이 아니다. 어떤 위협을 막기 위해 어떤 자산들을 분리해야 하는가를 결정하는 작업이다. 이에 따라 아래와 같은 대표 위협 시나리오를 작성했다. 

### 5.1 시나리오 1: 탈취된 운영자 단말을 통한 관리 기능 접근 시도

운영자가 사용하는 단말 또는 GCS가 악성코드 감염, 세션 탈취, 계정 탈취 등의 이유로 공격자에게 장악되었다고 가정한다.  
공격자는 내부망에 위치한 정상 사용자 단말을 발판으로 삼아 관리 API 또는 고권한 기능에 접근을 시도할 수 있다.

- **주요 대상 자산**
  - Operator Workstation
  - Ground Control Station
  - Management API Server
  - Policy Gateway / Auth Service

- **위협 요지**
  - 내부망 기반 신뢰를 악용한 무단 접근
  - 정상 계정 또는 세션을 이용한 관리자 기능 호출
  - 운영 단말을 통한 권한 상승 시도

- **방어 시사점**
  - 운영자 자산과 관리 자산의 분리
  - 정책 기반 접근통제
  - 사용자 신원 + 디바이스 상태(posture) 동시 검증

NIST SP 800-207은 내부 네트워크 위치를 신뢰 근거로 보지 않고 요청마다 정책적 평가를 수행해야 한다고 설명한다. 

### 5.2 시나리오 2: GCS 또는 내부 자산을 발판으로 한 횡적 이동(Lateral Movement)

공격자가 GCS 또는 내부 서비스 하나를 침해한 이후, 다른 자산으로 이동하여 영향 범위를 넓히는 상황이다.  
예를 들어 GCS 침해 후 telemetry server, management server, logging server 등으로 접근을 시도할 수 있다.

- **주요 대상 자산**
  - Ground Control Station
  - Telemetry Server / Link Component
  - Management API Server
  - Central Log Collector

- **위협 요지**
  - 내부망에서의 포트 스캔 및 서비스 탐색
  - 동일 네트워크 상 자산 간 무단 접근
  - 공격자의 영향 범위 확대

- **방어 시사점**
  - Zone 간 기본 deny 정책
  - 필요한 프로토콜 및 경로만 허용
  - 비인가 east-west traffic 탐지

NIST 및 CISA는 segmentation과 microsegmentation의 핵심 가치로 lateral movement 억제를 제시하고 있다. 

### 5.3 시나리오 3: 비인가 구성 변경(Config Drift / Unauthorized Change)

공격자 또는 내부 오용에 의해 방화벽 정책, 접근통제 규칙, API 설정, posture 기준 등이 변경되는 상황이다. 이 경우 눈에 띄지 않게 보안 정책 우회가 가능해질 수 있다.

- **주요 대상 자산**
  - Policy Gateway / Auth Service
  - Management API Server
  - Rule / Config Store
  - Device Posture / Config Monitor

- **위협 요지**
  - 정책 파일 위변조
  - 방화벽 규칙 또는 ACL 변경
  - 설정 드리프트로 인한 보안 통제 약화

- **방어 시사점**
  - 구성 해시 기반 무결성 검증
  - 변경 감지 및 경보 발생
  - 승인되지 않은 변경의 식별 및 차단

NIST의 IoT 및 Zero Trust 관련 자료는 상태 인식과 구성 관리가 보안 운영의 중요한 요소임을 강조하고 있다. 

### 5.4 시나리오 4: 비정상 명령 또는 텔레메트리 흐름

기체와 GCS 간의 제어 채널 또는 텔레메트리 경로에서 비정상적인 명령 빈도, 예상치 못한 통신 경로, 허용되지 않은 데이터 송수신이 발생하는 상황이다.

- **주요 대상 자산**
  - UAS/Robot Node
  - Ground Control Station
  - Telemetry Endpoint / Link Component
  - Payload Data Service

- **위협 요지**
  - 비정상적인 명령 전송
  - 허용되지 않은 채널을 통한 데이터 전달
  - 운영 이상 또는 임무 실패 유발

- **방어 시사점**
  - 명령 채널과 데이터 채널 분리
  - 허용된 peer만 통신하도록 정책화
  - 이상 패턴 탐지 룰 적용

NIST의 UAS 관련 자료를 통해 GPS spoofing, video hijacking, GCS 취약 설정과 같은 사이버 공격이 실제 운용 문제 및 안전 문제로 이어질 수 있음을 알 수 있다. 

### 5.5 시나리오 5: 외부 연계 자산을 통한 우회 접근

Cloud Storage, 외부 업데이트 서버, 원격 연계 API 등 외부 자산을 매개로 내부 핵심 자산에 접근하거나 데이터를 유출하는 상황이다.

- **주요 대상 자산**
  - Cloud Storage / External Update Source
  - Management API Server
  - Ground Control Station
  - Mission Data Store

- **위협 요지**
  - 외부 연계 채널을 통한 우회 경로 형성
  - 외부 저장소를 통한 데이터 유출
  - 업데이트 경로 악용

- **방어 시사점**
  - 외부 연계 자산의 별도 Zone 구성
  - 직접 내부 핵심 자산 접근 금지
  - 승인된 경로만 허용하는 정책 설계


---

## 6. 결론

이번주에는 UAS 운영체계를 상위 기능 구성요소 기준으로 분해하고 그 위에서 세그먼트 대상 자산을 정의하였다. 또한 기본 UAS 운용 자산과 운영 보안 거버넌스 확장 자산을 구분하여 단순 비행 제어 시스템이 아닌 조직 단위의 운영 관리 환경을 모델링하였다. 초기부터 이를 모두 구현하기 보다 기본 UAS 운용 자산을 VM으로 구현하고 이후 운영 보안 거버넌스 자산에 대해 구현을 확장하는 방식으로 PoC 구현을 진행할 계획이다. 

아울러 탈취된 운영자 단말, 횡적 이동, 비인가 구성 변경, 비정상 명령/텔레메트리 흐름, 외부 연계 자산 악용과 같은 주요 위협 시나리오를 정의했다. 이후 Zone 구성 및 정책 기반 세그멘테이션 설계의 근거를 마련하였다.

향후에는 본 문서에서 정의한 세그먼트 대상 자산과 위협 시나리오를 바탕으로,
1. 자산 간 데이터 및 제어 흐름 분석 (프로토콜 설정) 
2. Zone 및 신뢰 경계 정의  
3. 허용 통신 정책 수립  
4. 마이크로 세그멘테이션 설계  
5. PoC 구현 및 공격 시나리오 기반 검증  
단계로 PoC 구현과 시연을 진행할 계획이다. 

각 자산과 세그먼트를 구동할 VM의 경우 Docker Compose를 사용해서 그 환경을 구현해볼 계획이다. 
