# 1. 서비스 현황 요약 (SLI/SLO 근거의 출발점)

## 1.1 서비스 지역

- 서비스 지역
    - 한국을 대상으로 함
- 지연에 민감한 이유
    - Bizkit 핵심 가치는 **업무시간 실사용**에 기반
    - 명함 교환 같은 경우는 **지금 당장 정보를 전달해야 하는 순간**에 사용
        - 지연이 길어지면 업무 흐름 단절
- 지표 설정
    - 성공률 뿐만이 아닌 Latency와 p95도 SLI로 추가

## 1.2 주고객층 및 사용 시나리오

- 주고객층
    - 개발자 (외부 팀/협력사/고객사와 협업이 잦은)
    - 개발회사 인사팀/리크루터 (채용 과정에서 후보자 정보를 수집/정리/공유)
- 사용 목적
    - **개발자**
        - 디지털 명함을 통해 **프로필 (이력/경력/프로젝트 경험)을 한 번에 공유**
        - 협업 상대 (외부 팀 등)에게 QR로 전달하여 **빠른 소개 및 신뢰 형성**
        - 받은 명함을 명함 목록에 저장하고 **필요할 때 검색/조회**
    - **인사팀/리크루터**
        - 후보자 디지털 명함을 통해 **경력/프로젝트/기술 스택** 등을 **빠르게 파악**
        - 후보자에 대한 **리포트/리뷰를 기록**하고 팀 내부에서 공유 (협업 기반 평가)
        - 다수 후보자 정보를 모아 **검색/필터링/비교**하여 채용 의사결정 지원
- 실패 시 영향
    - 신뢰 하락 (서비스 이용하다 실패 시 종이명함 꺼내서 다시 줘야 하는 번거로움)
    - 업무 프로세스 중단 (채용 과정에서 후보자에 대한 조회 실패 시 일정 지연)
    - 데이터 신뢰도 하락 (리뷰와 리포트 작성 및 저장 실패 시 누락이 발생하여 채용 프로세스 품질 저하 및 재작업 비용 증가)

## 1.3 핵심 유저 플로우(Core Flow)와 의존성

- **Core Flow 목록 (SLO 계약 단위 / 본 문서의 기준 정의)**
    1. 명함 목록 조회 및 검색 (필요한 사람에게 연락 목적)
    2. 명함 상세 조회 (후보자에 대한 정보 획득 목적)
    3. 육각 레포트 조회 (후보자에 대한 정보 획득 목적)
    4. 리뷰 조회 (후보자에 대한 정보 획득 목적)
    5. QR 명함 공유/등록 (업무 흐름과 밀접한 연관성)
- **주요 의존성**
    - DB (MySQL)
    - Cache (Redis)
    - 파일 저장소 (S3) 등
- **단일 장애점(SPOF) / 병목 가능 지점**
    - 단일 인스턴스 내에 OLS, Frontend, Backend, DB가 공존하여 **인스턴스 자체가 SPOF**
    - AI 요청은 **Spring Boot가 단일 진입점으로 수신 후 FastAPI(내부 AI 서비스)를 동기 호출**하여 처리하므로
        - Spring Boot 과부하/장애 시 AI 기능까지 함께 영향
        - FastAPI 지연 시 Spring Boot 요청 처리 리소스가 잠길 수 있어 병목/지연 전이 가능

## 1.4 현재 운영/배포/관측 성숙도

- 배포 방식
    - CodeDeploy 기반 단일 EC2 배포 구조(ASG/Blue-Green 미적용)
    - 배포 실패 시 수동 대응/롤백 의존도가 높음
- 관측 가능 지표 현황
    - 로그
        - 애플리케이션 로그 중심으로 확인 가능(장애 시 원인 추적은 로그 의존)
    - 메트릭
        - Core Flow 기준의 성공률/지연(p95) 및 의존성(DB/Redis/FastAPI/S3) 지표는 아직 표준화된 수집/대시보드 체계가 갖추어지지 않은 상태
    - 트레이싱
        - 요청 단위 구간 분해(Edge→Spring Boot→FastAPI/DB 등) 트레이싱은 현재 미구축 상태
- 현재의 베이스라인 데이터 존재 여부
    - SLI/SLO 목표를 수치로 확정할 만큼의 베이스라인(정상 시 p95, 에러율, 포화 지표)이 축적되어 있지 않음
    - SLI/SLO 설계에서 아래 항목을 베이스라인으로 확보하고자 함
        - Core Flow별 성공률/에러율
        - Core Flow별 latency(p95)
        - Host/DB/Redis/FastAPI/S3 포화/지연 지표(원인 분리용)

---

## 2. SLI/SLO 설계 원칙

- 사용자 가치 중심 원칙: 핵심 유저 플로우 기반
- 측정 가능 원칙: 분모/분자/필터/집계/윈도우를 명확히
- 초기 달성 가능 원칙: 현재 인프라/팀 운영능력 고려
- 배포와 연결 원칙: 알림/게이트가 SLO와 연결되게

---

## 3. 핵심 유저 플로우 상세 및 우선순위

> Core Flow 목록은 1.3에서 기준 정의했으며, 본 장에서는 여정/중요도 평가 기준만 기술
> 

### 3.1 User Journey Map

- QR 스캔 → 명함 등록 → 명함 목록 조회 → 명함 상세 조회

### 3.2 플로우별 중요도/리스크 평가 기준

- 비즈니스 영향, 트래픽 비중, 장애 전파 범위, 외부 의존성

---

## 4. 측정 대상 정의

### 4.1 측정 경계 및 트래픽 포함/제외 규칙

- 측정 포함(In Scope)
    - 기준: **Core Flow(1.3)**에 해당하는 사용자 요청만 포함
- 측정 제외(Out of Scope)
    - 헬스/메트릭: `/health`, `/actuator/**`, `/metrics` 등
    - 내부 작업/운영 트래픽
    - 정적 리소스(프론트 정적 파일, 이미지/파일 다운로드 등 / 필요 시 별도 관측)

### 4.2 관측 지점(Measurement Point) 선택

- 관측 지점 후보
    - Application(Spring Boot) 기준: Core Flow 기준 성공률/Latency(p95) 일관 측정, DB/Cache/외부 호출 지연 분리
    - FastAPI(AI) 기준: AI 처리시간/오류율 분리, 지연 전이 확인
    - Dependency(DB/Redis/S3) 기준: 의존성 지연/오류 측정
    - Host(인스턴스) 기준: 단일 인스턴스 포화 지표(CPU/메모리/IO/네트워크)
- BizKit MVP 구조상 고려사항
    - 단일 인스턴스 내 OLS/FE/BE/DB 공존 → 인스턴스 SPOF
    - 조회 중심 + QR 등록, 성공률 외에 **Latency(p95)** 중요
    - Spring Boot 단일 진입점 + FastAPI 동기 호출 → 병목/지연 전이 가능
- 결론(1차/2차 관측 전략)
    - 1차(SLO 산출 기준): **Application(Micrometer) 기준 성공률 + Latency(p95)**
    - 2차(원인 분석/병목 분리): FastAPI/DB/Redis/S3/Host 지표 보강

---

## 5. SLI 후보 정의

> BizKit은 업무시간 실사용 기반이며 “지금 당장 정보 전달/조회”가 핵심 가치
> 
> 
> 따라서 SLI는 **성공률(Availability)**만으로는 부족하고, **지연(Latency)**과 **포화(Saturation)**까지 함께 보며, 단일 인스턴스 + 동기 의존성 구조 특성상 **병목 전이**를 분리 관측할 수 있어야 함.
> 

### 5.1 Golden Signals 매핑

- Latency: Core Flow p95 지연을 핵심으로 봄
- Traffic: 업무시간 피크 가정, 요청량 변화가 병목/오류로 전이 가능
- Errors: 공유/조회 실패는 신뢰 하락으로 직결
- Saturation: 단일 인스턴스 포화는 곧 품질 저하, 동기 호출로 영향 확산 가능

### 5.2 플로우별 SLI 후보

> 공통 원칙: SLI는 Core Flow(1.3) 단위로 산출하며,
> 
> 
> SLO 산출은 **Application 기준**, 원인 분리는 **의존성, Host 지표**로 보강
> 

### 5.2.1 Availability SLI (Good/Total)

- 정의
    - Total: Core Flow 전체 요청 수
    - Good: 정상 응답으로 간주되는 요청 수
- Good/Bad 판정(공통)
    - `2xx` : Good
    - `5xx` : Bad
    - `timeout` : Bad
    - `429` : Bad
    - `4xx` : 기본적으로 SLO 산출 분모에서 제외(4.1 정책 유지)

### 5.2.2 Latency SLI (p95/p99)

- 정의
    - 측정 지점: Application 기준(4.2 결론)
    - 대상: Core Flow 요청
    - 지표: p95(기본), p99(보조)

### 5.2.3 Error SLI (원인 분리/운영 보강)

- 목적: Availability 악화 시 원인 빠른 분리
- 후보 지표: 5xx/Timeout/429/4xx(운영 관측) 비율(Flow별)

### 5.2.4 Saturation SLI (포화/병목 전이 감시)

- 목적: 단일 인스턴스 포화 및 동기 호출 병목 징후 조기 탐지
- 후보 지표
    - Host: CPU/메모리/디스크 IO/네트워크
    - Spring Boot: 스레드/커넥션 풀 포화
    - DB(MySQL): 커넥션/대기/쿼리 지연
    - Redis: 지연/타임아웃/커넥션 포화

### 5.3 SLI 선택 기준

- Core Flow는 **Availability 기본 + Latency(p95) 병행**
- READ vs WRITE
    - READ: **Latency(p95) 우선**
    - WRITE: **Availability + Quality 우선(지연 보조)**
- 단일 인스턴스 + 동기 호출로 지연 전염 가능
    - SLO는 Application 기준 결과 지표로 단순화
    - 포화/의존성 지표는 진단용 SLI(SLI-only)

---

## 6. SLO (V1)

### 6.1 SLO 적용 범위

- SLO 대상: **Core Flow(1.3)**만 SLO 계약 대상으로 둔다.
- SLO 제외
    - `/health`, `/actuator/**`, `/metrics` 등 운영 트래픽
    - 내부 작업/운영 트래픽
    - 정적 리소스(프론트 정적 파일, 이미지/파일 다운로드 등)

### 6.2 SLO 산출 기준

- 측정 지점: **Backend Application(Spring Boot) 기준**
- 이유: 사용자 관점 결과를 단일 기준으로 고정(진단용 지표는 SLI-only)

### 6.3 V1 목표 수립 전제

- 현재 상태
    - CodeDeploy 기반 단일 EC2 배포(ASG/Blue-Green 미적용)
    - 표준화된 메트릭/대시보드/트레이싱 미구축
    - 베이스라인 데이터 부족
- 목표 수립 원칙
    - V1에서는 지킬 수 있는 최소 기준을 먼저 확정
    - 외부 트래픽 관측/베이스라인 확보 후 단계적으로 상향 예정

### 6.4 SLO 종류

- Availability SLO: Core Flow 성공률
- Latency SLO(p95): Core Flow 지연

### 6.5 SLO 산출 규칙(분모/분자/집계 방식)

- Availability SLO (Good/Total)
    - Total: Core Flow 전체 요청 수
    - Good: `2xx`
    - Bad: `5xx`, `timeout`, `429`
    - `4xx`: 기본적으로 SLO 분모에서 제외
- Latency SLO (p95)
    - 측정 지점: Application 기준
    - 대상: Core Flow 요청
    - 지표: p95(기본), p99(보조)
- 집계 기간
    - 26.02.02 ~ 26.02.08
    - 1차 MVP 배포 이후 외부 트래픽 영향 관측 후 단계적 상향 예정

### 6.6 목표치 확정 방식

- 정상 상태에서 Core Flow별 성공률(에러율), latency(p95)를 베이스라인으로 확보
- 그 값 기반으로 최소 달성 가능한 목표치를 먼저 고정(운영/배포 제약 반영)

### 6.7 플로우별 SLO

| Core Flow | Availability SLO | Latency SLO | 비고 |
| --- | --- | --- | --- |
| 명함 목록/검색 (READ) | **99.5%** | **90% < 500ms**, **99% < 1000ms** | READ, 업무시간 탐색/연속 조회 중심 |
| 명함 상세 조회 (READ) | **99.5%** | **90% < 500ms**, **99% < 1000ms** | READ |
| ~~육각 레포트 조회 (READ)~~ | **99.5%** | **90% < 700ms**, **99% < 1000ms** | READ, 더 무거울 가능성 |
| ~~리뷰 조회 (READ)~~ | **99.5%** | **90% < 500ms**, **99% < 1000ms** | READ |
| QR 명함 공유/등록 (WRITE) | **99.5%** | **90% < 900ms**, **99% < 1500ms** | WRITE, 성공 + 정합성 체크 |

### 6.7.1 목표치 선정 근거 (V1)

- 공통 전제
    - 측정치 부재, 단일 EC2(SPOF), 배포/관측 데이터 부족
    - V1 목표: 측정 루프 시작 가능한 최소 기준 우선
    - Latency 표현: p95 기본 관측 + `90% < T1`, `99% < T2`로 테일 관리
- Availability
    - READ: 업무시간 연속 조회 흐름, 실패 시 신뢰 하락 영향 큼 → 99.5%
    - WRITE: 저장/검증 단계 포함, 실패/변동성 상대적으로 큼 → 99.5% + 정합성 보강
- Latency
    - READ 기본: 500ms/1000ms (대부분 사용자 + 테일 동시 관리)
    - 레포트: 처리 비용 상향 가능성 반영 → 700ms/1000ms
    - WRITE: 처리 단계 반영 → 900ms/1500ms
- 조정
    - 1차 MVP 배포 후 베이스라인 확보 이후 단계적 상향

### 6.8 단계적 상향 계획(V1 → 이후)

- V1(MVP)
    - Core Flow 기준 Availability + Latency(p95) 최소 세트만 확정
    - Saturation/Dependency/Quality는 SLI-only로 관측(원인 추적/개선용)
- 이후
    - 베이스라인 축적 시 p99/Quality SLO/의존성 SLO 승격 여부 재검토
    - 배포 방식 개선(점진 배포/확장 등) 시 목표치 상향

---

# 7. Error Budget 정책

## 7.1 Error Budget 계산 방식

> Error Budget = 1 - SLO 
1 - 0.995 = 0.005
> 

**즉, 1주 동안은 전체 요청의 0.5% 만큼의 실패/지연을 허용**

## 7.2 Error Budget Window 정의

- Error Budget 계산 기준 시간 정의

### 7.2.1 Window 크기 정의

> **Error Budget은 1주 단위로 운영**
> 
- **BizKit은 안정성을 유지하는 것이 핵심 가치로 빠른 기능 개발과 동시에 운영 안정성 확보 필요**
- **실사용 트래픽이 2/1부터 유입 예정 (현재: 1/28일)**
- 2주 기능 개발 + 1주 안정화 주기로 **기능 개발과 운영 안정화가 주 단위 피드백**으로 이어짐
- Error Budget 소진율을 기반으로 다음 스프린트에서 기능 개발과 안정화 비중을 조정 가능

### 7.2.2 Window 방식 정의

> **Rolling Window 방식 선택**
> 
- 초기 서비스로 사용자 유입 구간이 명확하지 않아, rolling 방식으로 품질 감지 신뢰도 향상하고자 함
- 배포와 운영이 동시 병행되므로 중간의 품질 저하도 감지 필요
- 지난 7일 품질 상태를 지속적으로 반영하여 안정적인 운영 판단을 하고자 함

### 7.2.3 측정 Region 정의

> 초기 운영의 기준 지역은 한국으로 한정
> 
- 한국 대상 서비스로, 글로벌 트래픽은 고려하지 않음

### 7.2.4 Full Outage 사용

- 현재 **단일 인스턴스 구조**이기 때문에 장애는 Full Outage을 사용
- 따라서 Partial Outage에 대한 별도 정책은 초기에는 적용하지 않음
- 다만 1차 배포 및 운영 안정화 이후, Multi AZ와 무중단 배포으로 전환 시 Partial Outage 고려

## 7.3 상황별 Error Budget 정의

- 하나의 Measurement Window(1-week)를 기반으로 하되, 사용 패턴 및 비즈니스 중요도에 따라 Budget을 활용

| **Budget** | 정의 | **목적** |
| --- | --- | --- |
| **Primary Budget** | 전체 1주 | Sprint-level 품질 판단 |
| **Work Budget** | 업무시간 (평일 09:00 ~ 19:00 KST) | 업무 흐름 중단 방지 |
| **Spike Budget** | 컨퍼런스/밋업/면접 데이 등 이벤트성 급증 상황  | 사용자의 도입 및 전환 순간으로 즉각적인 안정성 대응 필요 |

## 7.4 Error Budget 활용 목적

Error Budget은 단순 모니터링 지표가 아닌, 기능 출시 속도와 **서비스 안정성** 간의 트레이드오프를 조절하는 운용 지표로 활용

**활용 목적**

- Sprint 우선 순위 결정
- 안정화 스프린트 전환 기준
- 배포 속도 및 방식 조절
- 성능 개선 목표 설정

이로 인해, 기능 개발 속도를 유지하면서도 안정성을 확보와 품질 실패에 따른 업무 흐름 중단을 최소화

## 7.5 Error Rate 도입 및 활용

- Error Budget은 **소진 기반 사후 측정**이기 때문에 소진되기 전의 악화는 감지가 어려움
- 또한, 업무시간 Spike 같은 단기 악화에 취약하고 이벤트성 트래픽 대응이 늦게 됨

> **Error Rate + Burn Rate**를 도입
> 

```yaml
error_budget_rate = 1 - slo_rate
error_rate        = bad / total
burn_rate         = error_rate / error_budget_rate
```

### 7.5.1 Error Rate 도입 목적

| **목적** | **설명** |
| --- | --- |
| **사전 감지** | Error Budget 소진 전에 감지 |
| **급격 악화 감지** | 1~3h 단위 품질 악화 대응 |
| **RCA 분리** | Latency / Error / Timeout / Throttle 분리 |
| **업무/이벤트 대응** | Work/Spike 상황 대응 |

### 7.5.2 활용 방식

- MVP 단계인 현재는 Error Rate는 현재는 SLI 보조 지표로 사용하며 Alert 기준 탐지에 사용
- **향후 기능이 완성되고 운영 비중이 증가하면 Multi-AZ 및 무중단 배포 전환 이후 Error Rate를 독립 SLO로 승격할 예정**

## 7.6 **Alerting 정책**

- page: 즉시 개입이 필요하며 지연될 경우 서비스/사용자/비즈니스 손상이 발생하는 상태
- ticket: 즉각 대응은 필요 없으나 일정 내에 수정되어야 하는 상태

### 7.6.1 Error Budget Alerting

| **Segment** | **Alert** | **Trigger 목적** |
| --- | --- | --- |
| Primary | Ticket | Sprint-level 안정성 |
| Work | Ticket | 업무 흐름 보호 |
| Spike | Page | 도입/전환 보호 |

### 7.6.2 Error Rate Alerting

| **Window** | **목적** | **Alert** |
| --- | --- | --- |
| 1-hour | 급격한 급증 감지 | Page |
| 24-hour | 서서히 악화 감지 | Ticket |

## 7.7 Error Budget 과 Burn Rate 별 대응 정책

**Error Budget과 Burn Rate의 목적**

| **지표** | **역할** |
| --- | --- |
| **Error Budget** | 누적 기반 품질 판단 (사후/전략) |
| **Burn Rate** | 속도 기반 품질 탐지 (사전/전술) |

**Freeze Level과 의미**

| **Freeze Level** | **의미** |
| --- | --- |
| **No Freeze** | 개발/배포 자유 |
| **Feature Gating** | 기능 추가 시, 조건부/제어 하에 배포 |
| **Feature Freeze** | 신규 기능 금지, 개선/리팩토링/성능만 |
| **Change Freeze** | 배포 금지, Hotfix만 |
| **Full Freeze** | Infra 변경까지 동결 |

### 7.7.1 Error Budget 대응 정책

| Budget 잔여율 | Action | Freeze Level | 배포 전략 | Release 종류 |
| --- | --- | --- | --- | --- |
| > 70% | 기능 정상 진행 | No Freeze | Blue/Green | major |
| 30~70% | 기능 위험 제어 | Feature Gating | 검증이 강화된 Blue/Green | minor |
| 1~30% | 안정성/성능 개선 우선 | Feature Freeze | 품질 중심 배포 | patch |
| 0% | 안정성 우선 + 장애 대응 | Change Freeze | Hotfix Only | hotfix |
- **30~70%에서 Feature Gating인 이유**
    - 소진 잔여량 해석의 불확실성으로 남은 Window 시간 대비 소진 속도 해석이 필요
    - 배포는 Error Budget을 태우는 행위
    - 그래서 기능 속도를 줄이고 변경 위험을 제어하며 Release Gating

### 7.7.2 Burn Rate 대응 정책

| **Burn Rate** | **Alert** | Freeze Level | **대응** |
| --- | --- | --- | --- |
| BR < 1 | 없음 | No Freeze | 정상 |
| 1~2 | Ticket | Feature Gating | 흐름 개선 / RCA |
| 2~10 | Ticket / Page | Feature Freeze | 성능 개선, rollback 고려 |
| ≥ 10 | Page | Change Freeze | Hotfix |
- BurnRate ≤ 1
    - 현재 속도로 운영해도 Window 종료 전에 Budget이 소진되지 않음
- 1 < BurnRate ≤ 2
    - 예정보다 빠른 소진으로 계획적 대응 필요
- 2 < BurnRate ≤ 10
    - Window의 1/2~1/10 시점에 소진으로 단기간 가속 발생
- BurnRate ≥ 10
    - 하루도 버티지 못하는 상태이며 Page 대상

---

# 8. Telemetry 구축

## 8.1 측정 계층 정의

### 8.1.1 Core API

- SLO에서 정의한 Core Flow 기준으로 아래 API를 **Application 기준**에서 측정

| **Core Flow** | **예시 엔드포인트(초안)** | **목적** |
| --- | --- | --- |
| 명함 목록 조회/검색 (READ) | GET /api/cards (검색 파라미터 포함) | 연락/후보자 탐색 |
| 명함 상세 조회 (READ) | GET /api/cards/{cardId} | 후보자 상세 정보 확인 |
| QR 명함 공유/등록 (WRITE) | POST /api/cards/share 또는 POST /api/cards | QR로 상대에게 전달 + 신규 등록 |
- **측정 항목**
    - 전체 요청 수
    - 요청의 성공/실패 여부
    - 요청의 Application 기준 Latency

### 8.1.2 **서비스 의존성**

| **종류** | **컴포넌트** | **대표 역할** |
| --- | --- | --- |
| DB | MySQL | 명함/유저/리뷰 등 영속 데이터 저장 |
| Cache | Redis | 리프레시 토큰 저장 |
| File Storage | S3 (또는 호환 스토리지) | 프로필, 명함 이미지/첨부 파일 저장 |
| AI Service | FastAPI 기반 내부 AI 서비스 | 직무 분석 |
- **측정 항목**
    - 요청/쿼리 Latency
    - 에러/타임아웃 비율
    - 커넥션/리소스 포화 정도

### 8.1.3 Host/Infra

- 지연/에러는 단지 코드/쿼리 문제뿐만 아니라 **CPU, 메모리, 네트워크, 디스크 포화**로도 발생
- 그래서 운영 관점에서 추가적으로 Host 지표를 측정
- 이를 통해 Burn Rate/Latency 악화 시 RCA 빠르게 파악 가능
- 측정 대상
    - 단일 EC2 인스턴스 (현재 구조에서 SPOF)
    - OS/네트워크/디스크 레벨
- **측정 항목**
    - CPU 사용률
    - 메모리 사용률 및 여유 메모리
    - 네트워크 송수신량/에러
    - 디스크 IO 시간 및 대기율

# **8.2 측정 방식 개요**

| **구분** | **도구** | **역할** |
| --- | --- | --- |
| Metrics | Prometheus | SLI/SLO, Error Budget, Burn Rate 계산 |
| Logs | Loki | 실패/지연 요청의 맥락 분석, RCA |
| Tracing | (선택 전) | Edge→API→DB/Redis/AI 구간별 병목 추적 |
- 현재 Tracing은 구축하지 않지만, 필요 시 추가적으로 구축할 예정

## **8.3 Core API 측정**

- Availability SLI (Good/Total), Latency SLI (p95/p99), Error Rate, Error Budget, Burn Rate 을 계산할 수 있어야 함
- 그렇기 위해서는 요청 카운터와 Latency Histogram이 필요

### 8.3.1 Core Flow 테이블

| **flow_id** | **method** | **path_template** | 비고 |
| --- | --- | --- | --- |
| wallet_list | GET | /api/wallets | 명함 목록검색 |
| card_list | GET | /api/cards | 사용자 별 명함 조회 |
| qr_register | POST | /api/wallets | QR 명함 등록 (WRITE) |
| qr_share | GET | (정의 예정) | QR 명함 공유 |
| chart | GET | (정의 예정) | 차트 조회 |
| review | GET | (정의 예정) | 리뷰 조회 |

### 8.3.2 **요청 카운터**

**목적**

- 요청 카운터는 Core Flow 기준으로 **전체 요청 수와 성공/실패 여부를 판정**하기 위한 기본 메트릭
- 이를 통해, Availability SLI 와 Error Budget, Burn Rate를 지표 계산

**측정 위치**

- 현재 단일 인스턴스 구조
- Spring Micrometer 기준으로 측정

**메트릭 개요**

- **http_requests_total** 메트릭을 수집
- path_template은 query string 및 path parameter를 제거한 정규화된 형태를 사용

| **라벨** | **이유** |
| --- | --- |
| flow | Core Flow 단위 |
| status | HTTP status code 문자열 |
| status_class | floor(status/100) + "xx" |
| spike | spike 구분 |
| method | GET/POST 구분 필요 |
| env | 환경 별 |
| outcome | success/error/timeout/latency_violation ⇒ SLI/EB 판정용 |
- outcome은 exporter에서 status, timeout 여부, flow별 latency threshold(T)를 조합해 산출(2xx라도 T 초과 시 latency_violation)

### 8.3.3 Latency Histogram

- Core Flow별 Latency SLI(p95/p99) 계산
- Latency violation 판정 및 Error Budget 소모 계산

**측정 위치**

- Spring Micrometer 기준으로 측정

**메트릭**

- http_request_duration_seconds_bucket 메트릭 수집

| **라벨** | **이유** |
| --- | --- |
| flow | 각 Core Flow 별 p95 계산 |
| method | GET/POST |
| env | 환경 분리 |
| spike | spike 구분 |
| le  | Histogram bucket의 상한값 (Prometheus 자동 생성 라벨, p95/p99 계산에 사용) |

## 8.4 의존성 측정

| 의존성 | 측정 목적 | 측정 방식 |
| --- | --- | --- |
| MySQL | 쿼리 지연, 커넥션 포화 | mysqld_exporter 활용 |
| Redis | 캐시 지연, 타임아웃 | redis_exporter |
| S3 | 파일 접근 지연/실패 | 애플리케이션 메트릭 |
| FastAPI(AI) | 동기 호출 지연 전이 | 애플리케이션 메트릭 |
| QR 생성 라이브러리 | QR 생성 지연/실패 (동기 처리, 사용자 체감 영향) | 애플리케이션 메트릭 |

**MySQL**

| **진단 항목** | **메트릭 예시** | **이유** |
| --- | --- | --- |
| 커넥션 포화 | mysql_global_status_threads_connected, mysql_global_variables_max_connections | 연결 증가/포화 감지 |
| 연결 실패 | mysql_global_status_aborted_connects | 인증/네트워크/자원 부족 |
| 쿼리 지연(간접) | mysql_global_status_slow_queries | 슬로우 증가 시 DB 병목 가능 |
| InnoDB 락 병목 | mysql_global_status_innodb_row_lock_time, ..._innodb_row_lock_waits | 락 경합이 지연의 주요 원인 |
| 버퍼/IO 압박(선택) | mysql_global_status_innodb_buffer_pool_reads, ..._reads_requests | 디스크 타고 있나? |

**Redis**

| **진단 항목** | **메트릭 예시** | **이유** |
| --- | --- | --- |
| 클라이언트 연결 수 | redis_connected_clients | saturation/커넥션 폭증 |
| 메모리 압박(추천) | redis_memory_used_bytes, redis_memory_max_bytes | eviction/latency 악화 선행 |
| 명령 처리 지연(가능하면) | redis_command_call_duration_seconds_bucket (exporter 지원 시) | latency 원인 |
| 타임아웃/에러(앱에서 수집 추천) | redis_timeout_total, redis_errors_total | “클라이언트 관점”이 더 정확 |

**애플리케이션 메트릭**

- Micrometer로 메트릭을 기록하고 Prometheus registry로 노출
- 노출 엔드포인트: `/actuator/prometheus`
- **Meter 타입**
    - Counter: 성공/실패/timeout 횟수
    - Timer(Histogram): 지연 시간 분포(p95/p99) 확인
- Counter 메트릭

| **라벨** | **Meter 타입** | **이유** |
| --- | --- | --- |
| dependency | counter | 의존성 종류 (s3, fastapi, qr) |
| operation | counter | 동작 정의 (upload, download, presign, analyze, generate) |
| outcome | counter | 성공/실패/타임아웃 분리(RCA)|
| env | counter | 환경 분리 |
| dependency | Timer(Histogram) | 어떤 의존성인지 |
| operation | Timer(Histogram) | 동작 별 지연 비교 |
| le | Timer(Histogram) | **Prometheus가 Histogram bucket에 자동 부여** (p95/p99 계산에 사용) |

# 8.5 메트릭 수집

### 8.5.1 웹 서버로의 한계

- 현재 웹서버로 OLS(OpenLiteSpeed)를 사용
- OLS 를 활용한 메트릭 수집의 한계
    - OpenLiteSpeed는 요청 처리 성능 측면에서는 적절했으나, Observability 관점에서 **표준화된 메트릭 노출 구조가 부족**
    - Prometheus Exporter는 .rtreport 기반의 **집계 지표**만 제공
        - vhost / backend / connection 단위 중심
    - **Flow(path_template) 단위 요청 분해 불가**
    - **Latency histogram 미제공**
        - p95 / p99 계산 불가
        - 2xx 응답이라도 latency 초과 시 Bad로 판단하는 SLO 정의 불가
    - Prometheus relabeling으로 env/instance/vhost 같은 정적 라벨 추가는 가능하나, 요청 단위 path_template/flow 라벨 생성은 불가

### 8.5.2 애플리케이션 레벨에서의 메트릭 수집

- Edge 관측을 포기하고 **애플리케이션 중심 관측으로 판단 전환**
- Spring Boot 기반 애플리케이션에서
    
    **Micrometer + Prometheus 조합을 활용한 메트릭 수집**으로 전환
    
- 정확한 Latency SLI 측정을 위해 활용
- Histogram 기반 메트릭 제공으로**p95/p99 SLI 산출 가능**

| **위치** | **장점** | **단점** |
| --- | --- | --- |
| OLS | 실제 사용자 기준 | Flow 구분 못함 |
| Spring | Flow/Controller 기준 | 네트워크 포함 안 됨 | - Spring Micrometer 기반 관측을 통해 다음과 같은 **의존성 지연까지 함께 측정 가능** <br> - 데이터베이스 쿼리 지연 <br> - Redis timeout 및 latency <br> - S3 업로드 지연 시간 <br>
- 외부 API 호출 지연 |

### 8.5.3 **메트릭 수집 및 활용 흐름**

1. **Flow Resolver**
    - 요청을 비즈니스 단위 Flow(path_template)로 매핑
2. **Micrometer**
    - Flow 기준 latency / error / count 메트릭 생성
    - Histogram 기반 지표 제공
3. **Prometheus**
    - 애플리케이션 메트릭 수집
4. **Grafana**
    - p95 / p99 계산
    - SLI/SLO 대시보드 구성 및 시각화