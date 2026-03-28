# Week-03-Report 

## 1. 3주차 개요

3주차에는 저번주차에 설정한 자산들을 바탕으로 본격적인 Zone/Segment에 대한 초안을 구상했다. 이들 사이의 통신프로토콜을 어떻게 구현할 지 후보들을 조사하고 어떤 것이 적절할 지 기준을 세웠다. 또한 이들을 어떻게 구현하고 네트워크 분리 방식은 어떻게 진행할 지에 대해 구상했다. 마지막으로 이렇게 설계된 Zone과 자산을 포함하는 전체 아키텍처에 대한 다이어그램을 그려서 시각화했다. Physical AI 운영 환경의 PoC 설계 목적은 운영 환경을 기능 및 보안 요구 수준에 따라 일련의 구역으로 분리하고 구역 간 허용 통신을 최소화하고 규정화하여 침해 확산을 억제하고 관리 기능에 대해서는 정책 기반 접근 통제를 적용할 수 있는 구조를 마련함에 있다. 설계 핵심 원칙을 다음과 같이 정의하고 Zone을 정의했다. 

- 환경을 기능과 민감도에 따라 여러 Zone으로 구분한다.
- Zone 간 통신은 기본 거부(Default Deny)를 원칙으로 한다.
- 업무상 필요한 최소 통신만 명시적으로 허용한다.
- 관리 및 정책 집행 기능은 별도 구역으로 분리한다.
- 로그 수집과 이상 징후 탐지 기능은 독립된 관측 구역으로 분리한다.
- 외부 연계 자산은 내부 핵심 구역과 직접 통신하지 않도록 제한한다.

이번 주차에 사용한 레퍼런스는 다음과 같다. 

- https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.28.pdf
- https://csrc.nist.gov/pubs/cswp/28/security-segmentation-in-a-small-manufacturing-env/final
- https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-207.pdf
- https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207-draft2.pdf
- https://www.cisa.gov/resources-tools/resources/layering-network-security-through-segmentation-infographic
- https://www.scribd.com/document/908881019/ZT-Microsegmentation-Guidance-Part-One-508c
- [Docker Compose](https://docs.docker.com/reference/compose-file/networks)

---

## 2. Zone 정의 
### 2.1 Mission Zone

Mission Zone은 실제 피지컬 AI 임무 수행에 직접 관여하는 핵심 자산을 포함하는 구역이다. 이 구역에는 UAS/Robot Node, Onboard Compute, Payload Data Service가 포함된다. Mission Zone은 실제 기체 제어, 센서 처리, 상태 생성, 임무 데이터 처리를 수행하므로 가장 높은 보호 수준이 요구된다. 따라서 다른 구역에서 이 구역으로 접근하는 통신은 강하게 제한되어야 하며, 운영에 필요한 최소 경로만 허용하는 것이 바람직하다.

### 2.2 Control Zone

Control Zone은 운영자의 제어 및 모니터링 기능을 담당하는 구역이다. 이 구역에는 Ground Control Station(GCS)과 Operator Client가 포함된다. Control Zone은 Mission Zone과 직접 통신할 수 있으나, 허용 범위는 제어 명령, 상태 질의, 텔레메트리 조회와 같이 임무 수행상 필요한 기능으로 제한된다. 또한 Control Zone은 관리 기능을 직접 수행하지 않으며, 관리 자산과는 정책 게이트웨이를 통한 제한적 통신만 허용하는 구조를 갖는다.

### 2.3 Management Zone

Management Zone은 관리·관제·정책 집행 기능을 담당하는 구역이다. 이 구역에는 Management API Server와 Policy Gateway/Auth Service가 포함된다. Management Zone은 Zero Trust 기반 접근통제의 핵심 구역으로, 인증·인가, 정책 평가, 제한된 관리 명령 수행을 담당한다. 따라서 일반 운영 구역과 분리되어야 하며, 고권한 단말(Admin Zone) 또는 허용된 운영 단말(Control Zone)의 제한된 API 요청만 수용하도록 설계한다.

### 2.4 Security / Observability Zone

Security/Observability Zone은 중앙 로그 수집 및 이상 징후 탐지를 담당하는 구역이다. 이 구역에는 Central Log Collector, Detection Engine, Config Drift Monitor가 포함된다. 각 Zone에서 발생하는 로그, 접근 기록, 정책 판단 결과, 보안 이벤트를 이 구역으로 수집하여 가시성을 확보하고, 비정상 행위나 구성 변경을 탐지한다. 이 구역은 가시성 확보와 분석이 목적이므로 다른 Zone을 직접 제어하는 기능은 최소화하는 것이 바람직하다.

### 2.5 Admin Zone

Admin Zone은 관리자 및 개발자의 고권한 행위를 수행하는 단말을 수용하는 구역이다. 이 구역에는 Admin Endpoint와 Developer Endpoint가 포함된다. Admin Zone을 운영 단말이 위치한 Control Zone과 분리함으로써, 일반 운영 단말이 침해되더라도 고권한 관리 기능까지 즉시 확산되지 않도록 한다. Admin Zone은 Management Zone에 대해서만 제한적으로 접근하도록 하며, role, device posture, 정책 조건을 충족할 때에만 관리 기능 수행이 가능하도록 설계한다.

### 2.6 External Zone

External Zone은 클라우드 저장소, 외부 업데이트 소스, 외부 API 연계와 같은 외부 연결 자산을 표현하는 구역이다. 이 구역에는 Cloud Storage Mock, External Update Source Mock 등이 포함될 수 있다. External Zone은 내부 핵심 구역과 직접 통신하지 않으며, 승인된 내부 서비스가 제한된 경로를 통해서만 접근할 수 있도록 설계한다. 이를 통해 외부 연계 자산을 통한 우회 접근이나 데이터 유출 위험을 줄일 수 있다.

External Zone을 추가로 설계하는 후보군으로 둘 것이다. 이번 프로젝트에서는 최대한 간소화해서 문제를 구현해보기 위해 External Zone을 실제 구현에는 포함하지 않을 계획이다. 

--- 

## 3. Zone별 포함 자산 표

지난 주에 정의했던 자산군이 위에서 정의한 Zone에 어떻게 포함되는지를 정리한 표다. 최대한 기능과 목적이 서로 부합하는 자산끼리 Zone을 형성시켰고 무엇보다 보안 요구 수준을 가장 중요하게 고려했다. 비고에는 Zone과 그 안에 포함되는 자산들의 공통적인 특징들을 꼽아서 정리했다. 

| Zone | 목적 | 포함 자산 | 주요 기능 | 보안 요구 수준 | 비고 |
|---|---|---|---|---|---|
| Mission Zone | 실제 피지컬 AI 임무 수행 자산 보호 | UAS/Robot Node, Onboard Compute, Payload Data Service | 기체 제어, 센서 처리, 상태 생성, 임무 데이터 처리 | 매우 높음 | 가장 폐쇄적으로 운영 |
| Control Zone | 운영자의 제어 및 모니터링 수행 | Ground Control Station (GCS), Operator Client | 제어 명령 전송, 텔레메트리 조회, 임무 상태 확인 | 높음 | Mission과 직접 통신 가능하나 범위 제한 |
| Management Zone | 관리, 정책, 집행, 관제 기능 제공 | Management API Server, Policy Gateway/Auth Service | 관리 API 제공, 인증/인가, 정책 평가/집행 | 매우 높음 | Zero Trust 핵심 구역 |
| Security / Observability Zone | 중앙 로그 수집 및 이상 탐지 | Central Log Collector, Detection Engine, Config Drift Monitor | 로그 수집, 이벤트 분석, 이상 징후 탐지, 구성 변경 감지 | 높음 | 다른 Zone으로부터 이벤트 수집 중심 |
| Admin Zone | 고권한 사용자 행위 분리 | Admin Endpoint, Developer Endpoint | 정책 수정, 운영 관리, 유지보수, 승인된 디버깅 | 매우 높음 | 일반 운영자와 분리 |
| External Zone | 외부 연계 자산 표현 | Cloud Storage Mock, External Update Source Mock | 외부 저장소, 업데이트 소스, 외부 API 연계 | 중간 | 직접 내부 핵심 자산 접근 금지 |

---

## 4. Zone 간 통신 프로토콜 및 허용 통신 범위

Zone 간 통신은 기본 거부를 원칙으로 한다. 이는 보안에 있어서 가장 중요한 규칙이다. Zone 간에는 운영에 필요한 최소 프로토콜과 최소 경로만 허용한다. Control Zone과 Mission Zone 사이에는 제어 및 텔레메트리 통신만 허용하고 Control Zone에서 Management Zone으로의 접근은 정책 게이트웨이를 경유한 제한적 API 호출로 한정한다. Admin Zone은 posture 및 role 조건을 충족하는 경우에만 Management Zone 접근을 허용할 것이다. 또한 모든 내부 Zone은 Security/Observability Zone으로 로그 및 이벤트를 전송할 수 있다. 이런 구상 아래에 각 Zone의 기능과 목적을 토대로 Zone 간 통신표, 목적, 조건 그리고 프로토콜에 대한 조사를 진행하고 표로 정리했다. 


### 4.1 Zone 간 상세 통신 표

| 출발 Zone | 도착 Zone | 허용 여부 | 허용 통신/프로토콜 예시 | 목적 | 제한 조건 |
|---|---|---|---|---|---|
| Control | Mission | 제한 허용 | 텔레메트리 조회, 제어 명령 채널, 상태 질의 | 기체 제어 및 상태 확인 | 사전 정의된 포트/엔드포인트만 |
| Mission | Control | 제한 허용 | 상태 응답, 센서 데이터, 텔레메트리 반환 | 운영자 모니터링 | 허용된 peer만 |
| Control | Management | 제한 허용 | HTTPS 기반 관리 API 일부 | 정책 게이트웨이 경유 상태 조회/제한 기능 호출 | 직접 DB/SSH 금지 |
| Management | Control | 제한 허용 | 정책 응답, 승인 결과, 제한된 관리 응답 | 접근 결과 전달 | 세션 기반 응답 중심 |
| Admin | Management | 제한 허용 | HTTPS 관리 API, 제한된 SSH/Bastion | 정책 수정, 관리 기능 수행 | role + posture + 인증 충족 필요 |
| Management | Mission | 매우 제한 허용 | 승인된 설정 반영, 제한적 관리 명령 | 필요한 관리 작업 수행 | 직접 쉘 접근 원칙적 금지 |
| Mission | Management | 제한 허용 | 상태 보고, posture 보고, 등록 요청 | 기체 상태 보고 | 허용된 엔드포인트만 |
| 모든 내부 Zone | Security/Observability | 허용 | 로그 전송, 이벤트 보고, 상태 리포트 | 중앙 가시성 확보 | push only 원칙 |
| Security/Observability | 내부 Zone | 원칙적 차단 | 예외적으로 알림 webhook 정도 | 탐지 결과 통지 | 능동 제어 최소화 |
| 내부 Zone | External | 제한 허용 | 승인된 저장/업데이트 요청 | 외부 연계 처리 | allowlist 대상만 |
| External | 내부 핵심 Zone | 차단 | 없음 | 직접 진입 금지 | 전면 차단 |

### 4.2 자산 수준 상세 통신 예시

| 출발 자산 | 도착 자산 | 허용 여부 | 예시 프로토콜 | 설명 |
|---|---|---|---|---|
| GCS | UAS/Robot Node | 허용 | TCP/UDP 기반 제어 채널 | 제어 명령 전달 |
| UAS/Robot Node | GCS | 허용 | TCP/UDP 기반 텔레메트리 | 상태/센서 데이터 반환 |
| GCS | Management API | 제한 허용 | HTTPS | 운영자용 제한 API 호출 |
| GCS | Policy Gateway | 허용 | HTTPS | 인증/인가 요청 |
| Admin Endpoint | Management API | 허용 | HTTPS | 관리자 기능 수행 |
| Admin Endpoint | Policy Gateway | 허용 | HTTPS | 인증/정책 평가 |
| Management API | UAS/Robot Node | 매우 제한 허용 | HTTPS/gRPC/내부 API | 승인된 설정 전달 |
| UAS/Robot Node | Central Log Collector | 허용 | HTTP/gRPC/syslog | 상태/이벤트 로그 전송 |
| GCS | Central Log Collector | 허용 | HTTP/syslog | 운영 로그 전송 |
| Management API | Central Log Collector | 허용 | HTTP/syslog | 정책 판단/접근 로그 전송 |
| Config Drift Monitor | Management API 설정 저장소 | 읽기 허용 | 파일/내부 API | 무결성 점검 |
| Config Drift Monitor | Central Log Collector | 허용 | HTTP/syslog | 변경 탐지 이벤트 전송 |
| 내부 승인 서비스 | External Storage Mock | 제한 허용 | HTTPS | 외부 저장 |
| External Update Source | 내부 핵심 서비스 | 차단 | 없음 | 직접 내부 접근 금지 |

---

## 5. 네트워크 분리 방식 조사 및 후보 결정

나의 개발 환경은 Windows 기반 노트북이다. 저장공간 제약이 크고 성능도 그렇게 좋은 편이 아니다. 따라서 전체 아키텍처는 실제 물리 VLAN보다는 소프트웨어 기반 논리 분리를 중심으로 구성하는 것이 현실적이라고 판단했다. 이를 고려할 때 네트워크 분리 방식은 다음 세 가지 후보로 정리할 수 있다.

### 5.1 후보 1: WSL2 + Docker Compose 다중 네트워크

가장 유력한 후보는 WSL2 기반 Ubuntu 환경 위에서 Docker Compose를 사용하여 여러 개의 named network를 정의하는 방식이다. 예를 들어 `mission_net`, `control_net`, `mgmt_net`, `sec_net`, `admin_net`, `ext_net`과 같은 네트워크를 정의하고, 각 서비스 컨테이너를 해당 네트워크에만 연결함으로써 Zone 단위 논리 분리를 구현할 수 있다.

이 방식의 장점은 다음과 같다.

- 가상 머신 여러 대를 띄우는 방식보다 가볍다.
- 저장공간 및 메모리 부담이 상대적으로 적다.
- 각 자산을 컨테이너 기반 서비스로 분리하여 Zone 구조를 명확히 표현할 수 있다.
- 향후 gateway, reverse proxy, policy enforcement 로직을 결합하기 쉽다.
- "VLAN 개념을 소프트웨어적으로 모사"하는 PoC 목적과 잘 부합한다.

따라서 이번 프로젝트에서는 이 방식을 1순위 구현 후보로 채택하는 것이 적절하다고 판단했다.

### 5.2 후보 2: Linux bridge / namespace / nftables 기반 분리

두 번째 후보는 Linux bridge, network namespace, nftables/iptables를 이용해 직접 논리 네트워크와 방화벽 정책을 구성하는 방식이다. 이 방식은 세밀한 통제와 보다 실제 네트워크에 가까운 실험이 가능하다는 장점이 있다. 그러나 설계와 디버깅 부담이 커질 수 있고, 14주 PoC 일정에서는 네트워킹 구성 자체에 많은 시간을 소비할 수 있다는 단점이 있다.

따라서 이 방식은 필요 시 일부 세부 정책 실험에 보조적으로 적용할 수 있으나, 전체 아키텍처의 기본 구현 방식으로 선택하기에는 부담이 크다고 생각했다. 

### 5.3 후보 3: 다중 VM 기반 분리

세 번째 후보는 Ubuntu VM 여러 대를 각각 독립 자산처럼 운영하는 방식이다. 이 경우 Zone 간 분리가 직관적이다. 그리고 각 자산을 실제 별도 호스트처럼 다룰 수 있다. 그러나 저장공간, 메모리, CPU 자원 부담이 크고, 현재 개발 환경에서는 비효율적일 가능성이 높다. 특히 외부 시뮬레이터나 로그 스택까지 추가할 경우 부담이 커질 수 있다.

따라서 다중 VM 방식은 현재 환경에서는 우선순위가 낮다.

### 5.4 최종 후보 결정

종합적으로 볼 때, 기본 구현 방식은 **WSL2 + Docker Compose 다중 네트워크 방식**으로 결정하는 것이 가장 적절하다고 판단했다. 이 구조를 통해 Zone 단위 논리 분리를 구현하고 필요한 경우 gateway 서비스나 reverse proxy, 방화벽 설정을 추가하여 정책 기반 세그멘테이션 및 마이크로 세그멘테이션 개념까지 확장할 수 있기 때문에 보다 포괄적인 구현이 가능할 것으로 기대된다.

---

## 6. 전체 시스템 구성도 구상 및 설계

앞서 이번 프로젝트의 UAS OS PoC의 전체 시스템은 Admin Zone, Management Zone, Control Zone, Mission Zone, Security/Observability Zone (+ External Zone)으로 구성된다고 설명했었다. 전체 구조는 Management Zone을 중앙 정책 허브로 두고 Mission Zone을 가장 폐쇄적인 핵심 구역으로 두며 Security/Observability Zone을 독립된 관측 구역으로 두는 형태로 설계한다.

관리자 단말은 가장 중요한 Zone이며 높은 보안이 요구된다. Admin Zone에서 Management Zone으로 제한적으로 접근하며 운영자는 Control Zone에서 Mission Zone을 제어하고 상태를 확인한다. 모든 내부 구역은 Security/Observability Zone으로 로그 및 이벤트를 전송한다. External Zone은 승인된 내부 서비스가 제한적으로 접근하는 구조로 유지되며, 외부에서 내부 핵심 구역으로의 직접 진입은 차단된다. 해당 구조를 다이어그램을 시각화해보았다. (이후 Mermaid 다이어그램으로도 구현해볼 계획이다.)  

### 6.1 구성도 설명용 본문

Mission Zone은 실제 기체(UAS/Robot Node), Onboard Compute, Payload Data Service를 포함했고 임무 수행과 관련된 핵심 자산을 수용한다고 설명했었다. 해당 구역은 가장 높은 보호 수준을 요구하며 Control Zone과의 제한된 제어/텔레메트리 통신만 허용한다.

Control Zone은 Ground Control Station(GCS) 및 Operator Client를 포함하며 운영자의 제어 명령 전송과 텔레메트리 조회를 담당한다. Control Zone은 Mission Zone과 직접 통신할 수 있지만 Management Zone에 대해서는 정책 게이트웨이를 경유한 제한적 API 접근만 허용한다.

Management Zone은 Management API Server와 Policy Gateway/Auth Service를 포함하며 Zero Trust 기반 정책 평가, 인증/인가, 관리 기능 제공을 담당한다. Admin Zone의 고권한 단말은 해당 구역에 제한적으로 접근할 수 있으며 모든 접근은 role, device posture, 정책 조건을 만족해야 한다.

Security/Observability Zone은 Central Log Collector, Detection Engine, Config Drift Monitor를 포함하며 각 Zone으로부터 보안 이벤트, 접근 로그, 정책 판단 로그, 구성 변경 정보를 수집하고 분석한다. 이 구역은 가시성 확보와 이상 징후 탐지를 담당하며 원칙적으로 다른 Zone에 대한 능동 제어는 수행하지 않는다.

Admin Zone은 Admin Endpoint 및 Developer Endpoint를 포함하며 운영자 단말과 분리된 고권한 관리 자산을 수용한다. 아주 높은 수준의 보안이 요구되는 Zone이고 앞서 설명한 방식을 통해 일반 운영 단말 침해 시 관리자 수준 권한으로의 확산을 억제한다.

### 6.2 ASCII 다이어그램 초안

```text
+-----------------------------------------------------------+
|                       Admin Zone                          |
|  - Admin Endpoint                                         |
|  - Developer Endpoint                                     |
+-------------------------------+---------------------------+
                                |
                                | (관리 접근: role + posture + policy)
                                v
+-----------------------------------------------------------+
|                    Management Zone                        |
|  - Policy Gateway / Auth Service                          |
|  - Management API Server                                  |
+-------------------------------+---------------------------+
                                |
                  +-------------+-------------+
                  |                           |
                  | (제한된 관리 명령)        | (정책 응답 / 제한 API)
                  v                           ^
+-----------------------------------------------------------+
|                      Mission Zone                         |
|  - UAS / Robot Node                                       |
|  - Onboard Compute                                        |
|  - Payload Data Service                                   |
+-------------------------------+---------------------------+
                                ^
                                | (제어 명령 / 텔레메트리)
                                v
+-----------------------------------------------------------+
|                      Control Zone                         |
|  - Ground Control Station (GCS)                           |
|  - Operator Client                                        |
+-------------------------------+---------------------------+

                \              |               /
                 \             |              /
                  \            |             /
                   v           v            v

+-----------------------------------------------------------+
|              Security / Observability Zone                |
|  - Central Log Collector                                  |
|  - Detection Engine                                       |
|  - Config Drift Monitor                                   |
+-----------------------------------------------------------+

+-----------------------------------------------------------+
|                     External Zone                         |
|  - Cloud Storage Mock                                     |
|  - External Update Source Mock                            |
+-----------------------------------------------------------+

Internal Zones  -> External Zone : 승인된 요청만 허용
External Zone   -> Internal Core : 직접 접근 차단
All Internal Zones -> Security/Observability : 로그/이벤트 전송 허용
```

## 7. 결론 

이번주차에는 Zone/Segmentation의 설계 초안을 구상하고 정리했다. 구체적으로 Mission, Control, Management, Security/Observability, Admin, External Zone을 정의했고 각 구역의 역할과 포함 자산을 명확히 구분하였다. 또한 Zone 간 통신을 기본 거부 및 최소 허용 원칙에 따라 설계했고 자산 수준의 상세 통신 예시까지 정리하였다.

네트워크 분리 방식은 현재 나의 개발 환경과 구현 부담을 고려하여 WSL2 + Docker Compose 기반의 다중 네트워크 방식을 선택하기로 했다. 이 구조를 통해 논리적 Zone 개념 분리, 정책 기반 접근 통제, 로그 수집 그리고 이상 징후 탐지 기능을 소프트웨어적으로 구현할 수 있을 것으로 기대된다. 

앞으로는 이 설계안을 바탕으로 실제 Docker 네트워크를 구성하고 게이트웨이의 정책을 정의하며 API 접근 제어 로직, 로그 수집 기능, 탐지 규칙과 지난주에 구상했던 테스트 시나리오 대응을 구체화하면서 PoC 구현을 이어나갈 계획이다. 