# Kubernetes 도입 설계 문서

> 본 문서는 v3 전환(검색/채팅/AI 워크로드 증가)에 대비하여 **서비스 가용성(HA)**, **응답 지연(SLO)**, **탄력 확장(Scale-out)** 을 확보하기 위한 Kubernetes(EKS) 도입 방향을 정리한다.  
> 핵심 목표는 “서버 개수 유지”가 아니라 **서비스 수준(SLO)을 유지**하는 운영 모델로 전환하는 것이다.

---

## 1. 배경과 결론(요약)

### 1.1 프로젝트 현 상황

#### 서비스 구성
- **APP**
  - FE / BFF: Next.js (Server)
  - BE: Spring
  - AI API: FastAPI
  - AI-Worker
  - AI-Model
- **Data**
  - Redis
  - MySQL
  - VectorDB(Milvus)
- **Messaging**
  - Kafka
  - Debezium
- **Operation**
  - PLG 스택 (Prometheus, Loki, Grafana)
  - VPN(WireGuard)

---

### 1.2 현재 규모에서의 최대 트래픽(현 구조 한계)

#### 처리량(Throughput) 관점
- 현재 인프라는 약 **300~340 RPS** 범위에서 구조적 한계가 관측됨

| 구간 | RPS | 특징 |
| --- | ---: | --- |
| C=50x4 | 341.17 RPS | 안정 |
| C=100x4 | 343.64 RPS | 증가 없음 |
| C=200x4 | 322.54 RPS | 처리량 감소(-6.1%) |

- 340 RPS 이상에서는 동시성을 올려도 처리량이 증가하지 않고, 오히려 감소
- 따라서 현재 구조의 처리량 상한은 **약 340 RPS**로 판단

#### 지연시간(Latency) 관점
- 340 RPS 근처에서 p95 지연이 급격히 상승

| 구간 | p95 범위 |
| --- | ---: |
| C=50 | 0.24 ~ 0.33s |
| C=100 | 0.39 ~ 0.60s |
| C=200 | 0.71 ~ 0.97s |

- p95 ≤ 500ms를 안정 기준으로 둘 경우, 실질 안정 처리 범위는 **약 300 RPS 이하**로 정의 가능

---

## 2. 현재 서비스에서 예상되는 취약점

### 2.1 BFF 집중 구조로 인한 병목 집중(Bottleneck Centralization)
- 340 RPS 부근에서 처리량 동결 및 p95 급상승은, 요청이 특정 계층(BFF/BE)에 집중될 때 전체 지연이 빠르게 악화될 수 있음을 의미
- **BFF(Next.js Server)** 는 인증/조합/fan-out 호출을 수행하는 중앙 계층이므로 트래픽 증가 시 내부 호출이 증폭되고, tail latency가 급격히 커질 가능성이 높음
- 결론적으로 BFF가 확장되지 않으면 전체 서비스 지연으로 직결되는 구조적 취약점 존재

### 2.2 동시성 증가로 해결되지 않는 구조적 한계
- C=100 → C=200 구간에서 처리량이 증가하지 않고 감소
- 이는 단순 CPU 포화가 아니라 **큐잉 압력(대기열 증가), 스레드 경쟁, 커넥션 풀 대기, 메모리 여유 감소** 등이 복합적으로 발생했을 가능성이 큼
- 현재 구조에서는 이를 흡수할 자동 확장 메커니즘이 부재

### 2.3 SLO 관점 위험 구간 존재
- p95 ≤ 500ms 기준 안정 범위가 300 RPS로 좁음
- 트래픽 급증 시 사용자 체감 지연이 급격히 증가할 가능성이 높고, 운영 여유 버퍼가 크지 않음

---

## 3. Kubernetes의 필요성(도입 결론)

v3는 단순 read 확장이 아니라 **CPU Burst**, **세션 기반 채팅**, **fan-out 증가**를 동반한다.  
따라서 필요한 것은 “서버 증설”이 아니라 **서비스 단위 탄력성 + 자동 확장 + 상태 기반 운영**이다.

### 3.1 계층별 수평 확장(서비스 단위 확장)
- ASG는 인스턴스 단위 확장
- Kubernetes는 Deployment/Replica 기반으로 **서비스 단위로 확장(HPA/KEDA)** 가능

### 3.2 세션 유지·연속 요청 대응(Readiness/Liveness)
- 채팅/스트리밍 응답은 세션 유지 특성상 느린 인스턴스/파드가 tail latency를 크게 만든다
- Kubernetes는 readiness로 느린 파드를 자동 제외하고, liveness 실패 시 자동 재시작하여 서비스 수준 유지에 유리

### 3.3 혼합 워크로드 피크 대응(확장 속도)
- ASG는 인스턴스 부팅/초기화/TargetGroup 등록으로 확장까지 시간이 필요
- Kubernetes는 파드 단위 확장을 통해 더 빠른 대응이 가능  
  (단, 노드 부족 시 Cluster Autoscaler 확장 지연이 존재하므로 베이스라인 설계가 필요)

### 3.4 “서버 유지”가 아니라 “서비스 수준 유지”
- ASG는 서버 수 유지 중심
- Kubernetes는 **desired state(서비스별 replica 수/상태)** 유지 중심  
  → 서비스 단위로 복구/배포/확장이 표준화됨

---

## 4. 기대효과

### 4.1 가용성/복구(인스턴스 장애 대응)
- 장애 시 자동 재배치로 서비스 중단 시간 감소
- 배포 실패/장애 시 롤백/재배포가 표준화되어 복구 속도 개선

### 4.2 배포/운영 효율(변경 속도 & 안정성)
- 롤링/카나리 등 점진 배포로 장애 리스크를 낮추면서 배포 빈도 증가 가능
- 여러 서비스/컨테이너 운영 방식이 클러스터 표준으로 통일

### 4.3 확장성(트래픽/배치 작업 대응)
- 트래픽 증가 시 **BFF/BE/AI API** 를 서비스 단위로 수평 확장하여 피크 대응
- **AI-Worker** 는 큐 적체/지연 기준으로 워커 수 자동 확장(KEDA) 가능

### 4.4 통신/구성 단순화(현재 ALB/NAT 구조와 연결)
- Ingress로 외부 진입을 표준화하고 내부 라우팅을 정리하여 구성 단순화
- Egress 정책/경로 통제로 NAT 의존도와 예기치 않은 외부 트래픽 비용을 줄일 기반 마련

---

## 5. 적용 대상 선정

### 5.1 선정 기준(올릴 서비스 조건)
1. 트래픽 증가에 빠르게 대응할 수 있는 **서비스 단위 확장 구조**가 필요한가?
2. 항상 일정한 서비스 수준(SLO)을 유지해야 하는가?
3. 자원 상황을 반영한 자동 증설이 필요한가?
4. 자원 격리/정책이 선언적으로 관리되어야 하는가?

### 5.2 올릴 서비스 / 안 올릴 요소

| 기술 스택 | 전환 결정 | 이유 |
| --- | :---: | --- |
| FE/BFF(Next.js) | O | 서비스 단위 확장 필요 |
| BE(Spring) | O | 서비스 단위 확장 필요 |
| AI API(FastAPI) | O | CPU 집약 요청 증가 대응 |
| AI-Worker | O | 큐 적체 기반 자동 확장(KEDA) |
| AI-Model | O | 모델 워크로드 분리/확장 필요 |
| Redis | X | v3 이후 Redis는 **세션 스토어 목적**. Sentinel 기반 Master–Replica로 충분하며, K8s 내부 운영 시 PV/재스케줄/DNS/업그레이드/복구 절차 등 운영 포인트가 증가. 규모 대비 효용 제한적 |
| MySQL | X | Master–Replica 운영 시 Failover/Promotion, replication lag, PV 재부착 RTO, 백업/PITR 등 운영 책임 증가. |
| VectorDB(Milvus) | X | etcd+minio 포함 다중 컴포넌트 운영 복잡도 증가, IO/메모리 민감, 인덱스 재빌드 비용 큼 |
| Kafka + Debezium | X | broker 증설은 partition/reassignment 등 운영 작업 필요. 장애가 즉시 서비스 장애로 이어지지 않으며 현재는 독립 운영 |
| PLG 스택 | O | 서비스 디스커버리/라벨 기반 수집 자동화 |
| VPN(WireGuard) | X | 네트워크 경계 구성(라우팅/보안 책임 증가), UDP/CNI/HostNetwork 고려 필요, 고정 IP/포트/키 롤오버 등 운영 요소 많음 |

---

## 6. 단계적 적용 순서

1) **K8s 플랫폼 기초 구축**
- 클러스터 기본 설계: 네트워크(CNI), Ingress, TLS, Secret 관리, RBAC, HPA/KEDA 기본 값
- 관측성 기초화: 로깅/메트릭/트레이스 연동
- 외부 의존(MySQL/RDS, Kafka, Milvus, WireGuard 등) 연동 검증

2) **경량/무상태 서비스 우선 전환**
- Prometheus, Loki, Grafana 전환
- AI-Worker / FastAPI 컨테이너화 및 배포
- HPA/KEDA 스케일링, 리소스 request/limit, readiness/liveness 기본값 세팅

3) **상태/세션 민감 계층을 제외하고 핵심 계층 전환**
- BE(Spring), AI-Model, FE/BFF(Next.js) 순으로 이전
- 트래픽 패턴/성능에 따라 NodeGroup 분리(온라인/워커/모델) 검토

4) **점진적 트래픽 전환**
- Ingress 기준 10% → 30% → 70% → 100%
- 실패 시 즉시 롤백(기존 경로 유지)

---

## 7. 노드 사이징 설계

1) **확정 전제**
- SLO: p95 ≤ 500ms
- 목표 피크 트래픽: 600 RPS
- 트래픽 비중: 일반 60% / 채팅 30% / 검색 10%
- AI-model의 GPU/대형모델 전환 계획 없음
- 멀티 AZ: 2 AZ
- 장애 여유: N+1(노드 1대 장애 허용)

2) 서버 별 메모리/Disk 사용률   

| Host | Instance | AZ | Mem Used % | Mem Avail % | Disk Used % |
| --- | --- | --- | --- | --- | --- |
| prod-fe-a | t2.small | ap-northeast-2a | 31.11 | 68.89 | 54.69 |
| prod-fe-c | t2.small | ap-northeast-2c | 31.47 | 68.53 | 51.73 |
| prod-be-1 | t4g.small | ap-northeast-2a | 63.91 | 36.09 | 19.17 |
| prod-be-2 | t4g.small | ap-northeast-2a | 63.13 | 36.87 | 19.17 |
| prod-ai-1 | t4g.small | ap-northeast-2a | 36.22 | 63.78 | 38.62 |
| prod-ai-2 | t4g.small | ap-northeast-2a | 37.41 | 62.59 | 38.73 |
| 10.0.2.15 (AI-model) | t4g.large | ap-northeast-2a | 15.28 | 84.72 | 23.92 |
| prod-metrics | t3.small | ap-northeast-2a | 42.20 | 57.80 | 32.03 |
| prod-mysql | r6g.large | ap-northeast-2a | 6.02 | 93.98 | 15.26 |
| prod-redis | r6g.medium | ap-northeast-2a | 6.65 | 93.35 | 72.62 |


- FE `next-server`: 약 `5.8% ~ 5.9%`
- BE `java -jar app.jar`: 약 `33.5% ~ 35.2%`
- AI API `uvicorn:8000`: 약 `3.8% ~ 4.4%`
- AI Worker `python run_worker.py`: 약 `2.9%`
- AI-model `uvicorn:8001`: 약 `10.5%`
- Metrics `prometheus`: 약 `9.6%` (해당 호스트 기준 상위)  

| 기술 스택 | 전환 결정 | Stateless | CPU 집약 | 메모리 집약 | IO 집약 |
| --- | --- | --- | --- | --- | --- |
| FE(Next.js) | O | O | X | X | O |
| BE(Spring) | O | O | O | O | O |
| AI (FastAPI) | O | O | O | O | O |
| AI-Worker | O | O | O | X | O |
| AI-Model | O | O | O | O | X |
| PLG 스택 (Prometheus, Loki, Grafana) | O | X | X | O | O |



3) **확장 방식(스케일 아웃 vs 업) 결정**
  - 스케일 아웃 선정
  - BE 메모리 사용률이 이미 약 63% 수준이라 노드 업만으로는 tail latency/장애 여유 확보가 불리함.
  - 또한, 비용이 3주에 40만원 잔여, Buffer를 두고 1주에 10만원의 운영 비용 소진해야함
  - 그렇기 때문에 트래픽이 작을 때 최소 비용을 두는 것이 목표

4) 노드 풀 / Namespace 분리
- 노드 풀  

| 노드 풀 | 분리 이유 |
| --- | --- |
| `app-pool` | 사용자 요청의 핵심 경로이며 SLO 민감도가 가장 높음 |
| `ai-pool` |  AI 계열을 하나의 운영 도메인으로 묶어 초기 운영 복잡도 감소 |
| `system-pool` | 클러스터 필수 컴포넌트 보호를 위해 일반 앱과 물리적으로 분리 |
| `observability-pool` | Prometheus/Loki는 상태성/디스크 IO 성격이 강해 앱 트래픽과 분리하는 것이 안정적 |


- Namespace  

| Namespace | 주요 워크로드 | 기본 NodePool |
| --- | --- | --- |
| `system` | ingress, coredns, metrics-server, cni | `system-pool` |
| `prod-app` | FE, BE | `app-pool` |
| `prod-ai` | AI API, AI Worker, AI Model | `ai-pool`  |
| `prod-observability` | Prometheus, Loki, Grafana, exporters | `observability-pool` |
| `dev` | 개발용 단일 컨테이너 | app-pool |  


5) 리소스 요청/제한(requests/limits) 과 메모리 여유 전략
- 결론: **초기 보수 배치 후 실측 기반 재조정 + 노드 메모리 여유 20% 고정 적용**.
    - FE: `300m/512Mi` ~ `700m/1Gi`
    - BE: `700m/1.2Gi` ~ `1500m/2Gi`
    - AI API: `500m/800Mi` ~ `1200m/1.5Gi`
    - AI Worker: `400m/700Mi` ~ `1000m/1.2Gi`
    - AI Model: `800m/2Gi` ~ `1800m/4Gi`
- 메모리 최종 적용안(시작노드 `app 2 / ai 2` 기준)
    | 서비스 | Memory Request | Memory Limit | 비고 |
    | --- | --- | --- | --- |
    | FE | `384Mi` | `768Mi` | Next.js 경량 워크로드 기준 |
    | BE (Spring) | `900Mi` | `1536Mi` | JVM GC/버스트 반영 |
    | AI API | `700Mi` | `1400Mi` | 채팅/검색 혼합 부하 반영 |
    | AI Worker | `512Mi` | `1024Mi` | 비동기 작업 전용 |
    | AI Model | `1536Mi` | `3072Mi` | 모델 로딩/추론 메모리 변동 반영 |

6) 결론:
    - 시작 노드풀은 `system 1 / app 2 / ai 2 / observability 1`로 운영 시작
    - HPA + Cluster Autoscaler로 부하 시 `app 5 / ai 3`까지 자동증설되면 `cost-first(min)` 수용 가능
    - 동작 순서: `app 2대`에서 먼저 파드 배치 -> 미배치(`Pending`) 발생 -> 노드 자동증설 -> `app 5대` 도달 시 최소 파드 전량 수용
    - limits  관점:
        - `limits` 합계는 `requests`보다 크게 두는 것이 일반적이며, 합계가 노드 총량을 초과해도 설정 자체는 가능
        - 다만 동시 burst 시 CPU throttling/메모리 압박이 발생할 수 있으므로, 한 주 실측 후 limit/request 비율 재조정 필요

## 8. 사이징 & 비용

> 목표: kubeadm 기반 K8s 클러스터를 구성하고, v3 목표 트래픽(600 RPS)에서 **HPA + Cluster Autoscaler(ASG 연동)**로 피크 대응이 가능하도록 “최소 운영 가능” 기준을 정의한다.  
> 전제: **AI-Model은 K8s 범위에서 제외(별도 인스턴스 유지)**  
> (즉, `prod-ai`는 AI API/Worker까지만 K8s로 올리고, 모델은 VPC 내부 별도 인스턴스로 호출)

---

### 8.1 확정 전제
- SLO: p95 ≤ 500ms / 검색 p95 ≤ 800ms / 채팅 p95 ≤ 1.2s / 5xx < 0.1%
- 목표 피크 트래픽: 600 RPS
- 멀티 AZ: 2 AZ
- 장애 여유: N+1(노드 1대 장애 허용)
- 구축 방식: kubeadm 직접 구축(관리형 EKS 미사용)
- 확장 방식:
  - 파드 확장: HPA/KEDA
  - 노드 확장: **ASG + Cluster Autoscaler**
    - HPA가 파드를 늘렸는데 노드가 부족해 `Pending`이 발생하면, CA가 ASG를 스케일아웃하여 노드를 추가한다.

---

### 8.2 베이스라인 기반 리소스 가정(requests/limits)

#### 8.2.1 현재 베이스라인(메모리 점유율 → request 산정 근거)
현재 프로세스 메모리 점유율(% of host RAM):
- FE next-server: ~5.8~5.9% (2Gi 기준 약 120Mi)
- BE java: ~33.5~35.2% (2Gi 기준 약 700Mi)
- AI API uvicorn: ~3.8~4.4% (2Gi 기준 약 80Mi)
- AI Worker: ~2.9% (2Gi 기준 약 60Mi)
- Metrics prometheus: ~9.6% (2Gi 기준 약 200Mi)

#### 8.2.2 Memory request/limit 산정 규칙(초기값, 의문 방지용)
- **정규화(올림) 규칙**
  - `ceil(x / 64Mi) × 64Mi` 형태로 **64Mi 단위로 올림**해 request를 표준화한다.
  - 이유: request 값을 일정 단위로 맞추면 리뷰/튜닝/운영이 단순해짐.

- **FE/AI(API/Worker) (Non-JVM)**
  - `mem_request = ceil((관측 RSS × 3) / 64Mi) × 64Mi`
  - `mem_limit = mem_request × 2`
  - 이유: Node/Python 계열은 RSS가 작게 보이더라도 in-flight/버퍼로 순간 상승이 있어 초기에는 넉넉히 잡는 편이 안전

- **BE(Spring/JVM)**
  - `mem_request = ceil((관측 RSS × 1.3) / 64Mi) × 64Mi`
  - `mem_limit = 1.5Gi 내외`로 시작(컨테이너 limit 기반으로 JVM heap 상한을 제어)
  - 이유: JVM은 heap/GC 특성상 RSS 기반 ×3은 과대 예약이 되기 쉬움. 컨테이너 limit과 JVM 옵션으로 상한을 관리하고 request는 working set 중심으로 시작

- **Observability(Prometheus 등)**
  - `mem_request = ceil((관측 RSS × 3) / 64Mi) × 64Mi`
  - `mem_limit = mem_request × 2`
  - 추가로 retention/스크랩 범위를 비용/자원 상한으로 제어

> 용어:
> - **RSS**: 프로세스가 실제로 RAM에서 점유하는 물리 메모리(Resident Set Size)
> - **in-flight**: 처리 중(응답 완료 전)인 동시 요청 수. 증가 시 버퍼/객체로 메모리 사용이 순간적으로 튐.
> - **ceil**: 올림 함수(부족하지 않게 다음 단위로 올림)

#### 8.2.3 서비스별 requests/limits (AI-Model 제외 반영)
| 서비스 | CPU request | CPU limit | Mem request | Mem limit | 근거 요약 |
|---|---:|---:|---:|---:|---|
| BFF (Next.js) | 300m | 700m | 384Mi | 768Mi | 120Mi×3≈360Mi → 64Mi 올림=384Mi |
| BE (Spring) | 900m | 1500m | 896Mi | 1536Mi | 700Mi×1.3≈910Mi → 64Mi 정규화(896Mi) + JVM 여유 |
| AI API (FastAPI) | 500m | 1200m | 512Mi | 1024Mi | RSS는 작지만 in-flight/버퍼 여유로 512Mi부터 시작 |
| AI Worker | 400m | 1000m | 512Mi | 1024Mi | 비동기 작업 특성상 적체/버스트 여유 |
| PLG/Ingress(대략) | 600m | 1200m | 768Mi | 1536Mi | prometheus 200Mi×3≈600Mi → 운영 여유 반영 |

---

### 8.3 파드 수(초기 운영용 min/max)

> 600 RPS를 “상시 min”으로 모두 커버하면 상시 비용이 증가한다.  
> 따라서 예산 내에서는 **상시(min) 최소 운영 + 피크는 HPA로 scale-out**, 노드는 **CA로 scale-out**하는 구조를 기본으로 둔다.

- FE/BFF: min 2, max 8
- BE: min 4, max 16
- AI API: min 2, max 6
- AI Worker: min 0~1, max 6
- PLG/Ingress: 고정(1개)

---

### 8.4 노드 사이징(상시 3노드 + 피크 자동 확장)

#### 8.4.1 상시(베이스라인) 노드: 3노드 stacked kubeadm
- 예산 30만원에서 N+1(노드 1대 장애)을 만족하려면 **최소 3노드**가 필요
- control-plane을 별도 3대(HA)로 분리하면 worker까지 더 필요해 예산 초과 위험이 큼
- 따라서 초기에는 **3노드 stacked(control-plane + worker 겸용)** 으로 시작

#### 8.4.2 상시 노드 스펙(추천)
- `t4g.large (2 vCPU, 8Gi)` × 3
- headroom 20% 적용 시 allocatable 가정:
  - 1노드: `1.6 vCPU / 6.4Gi`
  - 3노드 합: `4.8 vCPU / 19.2Gi`

#### 8.4.3 상시(min) 수용 가능성(주의점)
예: FE2 / BE4 / AI API2 / Worker0 / PLG1 기준 CPU request 합계:
- FE 0.3×2=0.6 + BE 0.9×4=3.6 + AI 0.5×2=1.0 + PLG 0.6=0.6
→ 총 **5.8 vCPU** (상시 3노드 allocatable 4.8 vCPU 초과)

**해석**
- “상시 3노드 고정”을 유지하려면 아래 중 하나를 적용해야 함:
  1) **BE min=3으로 시작**(예산 우선) + 피크는 HPA/CA로 흡수  
  2) ASG minSize를 4로 올려 상시 비용 증가(안정성 우선)

> 권장(월 30만원 제약): 초기 운영은 **BE min=3**으로 시작하고 1~2주 실측 후 조정

#### 8.4.4 피크 확장(ASG + Cluster Autoscaler)
- HPA가 maxReplicas까지 확장
- 노드 부족으로 `Pending` 발생 시 CA가 ASG를 스케일아웃하여 노드 추가

---

### 8.5 비용 예측 — 상시 3노드 기준

#### 8.5.1 EC2(노드) 비용(상시 3대)
- t4g.large 월 비용(730시간 기준): 약 $60.74 / 노드·월
- 3대: 약 $182.22 / 월

#### 8.5.2 스토리지(EBS gp3) 비용(가정)
- 노드당 30Gi 가정 → 90Gi
- 예: $0.091/GB-month 가정 시 → 약 $8.19 / 월

#### 8.5.3 총합(대략)
- EC2 + EBS = 약 **$190.4 / 월**
- 오늘 환율(USD→KRW): 1 USD = 약 1,460.54 KRW
- 환율 적용: 190.4 × 1,460.54 = 약 **278,087원/월** (약 **27.81만원/월**)
