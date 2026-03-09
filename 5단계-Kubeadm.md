# Kubernetes 도입 설계 문서

> 본 문서는 v3 전환(검색/채팅/AI 워크로드 증가)에 대비하여 서비스 가용성(HA), 응답 지연(SLO), 탄력 확장(Scale-out) 을 확보하기 위한 Kubernetes 도입 방향을 정리
> 
> 
> 핵심 목표는 “서버 개수 유지”가 아니라 서비스 수준(SLO)을 유지하는 운영 모델로 전환하는 것
> 

---

# 1. 프로젝트 현황

## 1.1 프로젝트 현 상황

### 서비스 구성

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

## 1.2 현재 규모에서의 최대 트래픽

### 처리량 관점

- 현재 인프라는 약 **300~340 RPS** 범위에서 구조적 한계가 관측됨

| 구간 | RPS | 특징 |
| --- | --- | --- |
| C=50x4 | 341.17 RPS | 안정 |
| C=100x4 | 343.64 RPS | 증가 없음 |
| C=200x4 | 322.54 RPS | 처리량 감소(-6.1%) |
- 340 RPS 이상에서는 동시성을 올려도 처리량이 증가하지 않고, 오히려 감소
- 따라서 현재 구조의 처리량 상한은 약 340 RPS로 판단

### Latency 관점

- 340 RPS 근처에서 p95 지연이 급격히 상승

| 구간 | p95 범위 |
| --- | --- |
| C=50 | 0.24 ~ 0.33s |
| C=100 | 0.39 ~ 0.60s |
| C=200 | 0.71 ~ 0.97s |
- p95 ≤ 500ms를 안정 기준으로 둘 경우, 실질 안정 처리 범위는 **약 300 RPS 이하**로 정의 가능

## 1.3 현재 서비스에서 예상되는 취약점

### 1.3.1 BFF 집중 구조로 인한 병목 집중

- 340 RPS 부근에서 처리량 동결 및 p95 급상승은, 요청이 특정 계층(BFF/BE)에 집중될 때 전체 지연이 빠르게 악화될 수 있음
- BFF(Next.js Server) 는 인증/조합/fan-out 호출을 수행하는 중앙 계층이므로 트래픽 증가 시 내부 호출이 증폭되고, tail latency가 급격히 커질 가능성이 높음
- 결론적으로 BFF가 확장되지 않으면 전체 서비스 지연으로 직결되는 구조적 취약점 존재

### 1.3.2 동시성 증가로 해결되지 않는 구조적 한계

- C=100 → C=200 구간에서 처리량이 증가하지 않고 감소
- 이는 단순 CPU 포화가 아니라 큐잉 압력, 스레드 경쟁, 커넥션 풀 대기, 메모리 여유 감소 등이 복합적으로 발생했을 가능성이 큼
- 현재 구조에서는 이를 흡수할 자동 확장 메커니즘이 부재

### 1.3.3 SLO 관점 위험 구간 존재

- p95 ≤ 500ms 기준 안정 범위가 300 RPS로 좁음
- 트래픽 급증 시 사용자 체감 지연이 급격히 증가할 가능성이 높고, 운영 여유 버퍼가 크지 않음

---

# 2. Kubernetes 필요성

v3는 단순 CRUD 확장이 아니라 CPU Burst가 높은 AI 요청, 세션 유지가 필요한 채팅를 함께 동반함.

현재 구조에서 서버 단위 증설만으로는 아래 문제가 해결되지 않음.

1. 병목 계층(BFF/BE)만 서비스 단위로 자동 확장하기 어려움
2. 장애/느린 인스턴스를 트래픽 경로에서 자동 제외하기 어려움
3. 워크로드별(웹/AI) 확장 속도와 기준을 분리하기 어려움

따라서 우리 서비스는 서버 증설을 넘어 서비스 단위 탄력성, 자동 확장, 상태 기반 운영이 필요하다고 판단함.

## 2.1 서비스별 수평 확장

- ASG는 인스턴스 단위 확장
- Kubernetes는 Deployment/Replica 기반으로 서비스 단위로 확장(HPA) 가능

## 2.2 Readiness/Liveness을 활용한 세션 유지·연속 요청 대응

- 채팅/스트리밍 응답은 세션 유지 특성상 느린 인스턴스/파드가 tail latency를 크게 만듦.
- Kubernetes는 readiness로 느린 파드를 자동 제외하고, liveness 실패 시 자동 재시작하여 서비스 수준 유지에 유리

## 2.3 혼합 워크로드 피크 대응

- ASG는 인스턴스 부팅/초기화/TargetGroup 등록으로 확장까지 시간이 필요
- Kubernetes는 파드 단위 확장을 통해 더 빠른 대응이 가능

## 2.4 서비스 수준 확장

- ASG는 서버 수 유지 중심
- Kubernetes는 desired state(서비스별 replica 수/상태) 유지 중심
→ 서비스 단위로 복구/배포/확장이 표준화됨

---

# 3. 적용 대상 선정 및 순서

## 3.1 선정 기준

1. 트래픽 증가에 빠르게 대응할 수 있는 서비스 단위 확장 구조가 필요한가?
2. 항상 일정한 서비스 수준(SLO)을 유지해야 하는가?
3. 자원 상황을 반영한 자동 증설이 필요한가?
4. 자원 격리/정책이 선언적으로 관리되어야 하는가?

## 3.2 서비스 선정

| 기술 스택 | 전환 결정 | 이유 |
| --- | --- | --- |
| FE/BFF(Next.js) | O | 서비스 단위 확장 필요 |
| BE(Spring) | O | 서비스 단위 확장 필요 |
| AI API(FastAPI) | O | CPU 집약 요청 증가 대응 |
| AI-Worker | O | 큐 적체 기반 자동 확장(KEDA) |
| AI-Model | O | 모델 워크로드 분리/확장 필요 |
| Redis  | O | 세션/캐시 안정성을 위해 센티널 구축 예정, HA를 보장하기 위해 통합 결정 |
| MySQL | X | Failover/Promotion/replication lag/PITR 등 운영 책임 증가 |
| VectorDB(Milvus) | X | etcd+minio 포함 복합 운영 난이도 높음 |
| Kafka + Debezium (CDC) | O | CDC 파이프라인을 K8s 네트워크/관측/보안 정책 안에서 일관 운영 필요 |
| PLG 스택 | O | 서비스 디스커버리/라벨 기반 수집 자동화 |
| VPN(WireGuard) | X | 네트워크 경계/UDP/CNI/고정 IP 운영 책임 증가 |

## 3.3 단계적 적용 순서

1. **K8s 플랫폼 기초 구축**
    - 네트워크(CNI), Ingress, DNS, RBAC, HPA/KEDA, 관측 기초
    - 이유: 정책/관측 없는 상태에서 앱부터 이전하면 장애 원인 추적이 어려움
2. **경량/무상태 서비스 우선 전환**
    - AI API, AI Worker,
    - 이유: 데이터 정합 리스크가 상대적으로 낮고, 오토스케일 효과를 빠르게 검증 가능
3. **핵심 트래픽 계층 전환**
    - BE -> FE/BFF -> AI Model 순
    - 이유: 사용자 요청 경로를 단계적으로 옮겨 SLO 영향 범위를 통제
4. **상태성 데이터 계층 전환**
    - Redis(Master/Replica + Sentinel), Kafka + Debezium(CDC),  PLG 스택
    - 이유: 1차 플랫폼 안정화 이후 정책/스토리지/관측 기준으로 상태성 워크로드를 통합
5. **점진적 트래픽 전환**
    - 10% -> 30% -> 70% -> 100%, 실패 시 즉시 롤백
    - 이유: 한 번에 전환 시 원인 분리가 어려워 단계별 지표 검증이 필요

---

# 4. 클러스터 토폴로지 및 사이징

## 4.1 Control Plane 사이징

- 구성요소
    1. `kube-apiserver`
    2. `etcd`
    3. `kube-controller-manager`
    4. `kube-scheduler`
- 노드 수: 1대
- 노드 사이즈: 2vCPU / 4Gi / 60Gi
- 운영 원칙: 비용 절감을 위해 1대로 시작하되, 안정성 저하 신호가 확인되면 3대로 증설
    1. 현재 단계는 비용 제약이 크므로 초기 고정비를 최소화해야 함
    2. 제어면 안정성은 실측 지표로 관리하고, 기준 이탈 시 3대로 즉시 확장하여 메트릭 기반 증설로 리스크를 관리하는 전략
- `apiserver_request_duration_seconds` p95/p99가 10분+ 지속 상승, `etcd_disk_wal_fsync_duration_seconds` 지연 반복, CP 컴포넌트 restart 빈도 증가, `etcd_server_has_leader` 불안정 시 업사이징

## 4.2 Worker NodePool 구성

기본 노드 프로파일

- app/ai/system pool 기본 노드: **2vCPU / 8Gi**
- data-pool 기본 노드: **4vCPU / 16Gi**

노드풀 계획

| 노드풀 | 역할 | 노드 사이즈(초기) | 시작(min) | 최대(max) |
| --- | --- | --- | --- | --- |
| app-pool | FE/BE/FastAPI | 2vCPU / 8Gi | 2 | 5 |
| ai-serving-pool | AI Worker/AI Model | 2vCPU / 8Gi | 1 | 4 |
| system-pool | CoreDNS/NodeLocal/metrics-agent | 2vCPU / 8Gi | 1 | 2 |
| data-pool | Redis/Sentinel/Kafka/Debezium | 4vCPU / 16Gi | 1 | 3 |

운영 시작값

1. 상시 핵심 트래픽 수용은 `app-pool 2대`를 기준으로 시작
2. 요청/피크 증가 시 Cluster Autoscaler로 필요한 시점에만 증설
- `FastAPI`를 `app-pool`에 둔 이유:
    - BFF/BE와 왕복 경로가 짧아야 하는 온라인 API 특성이 강함
    - 초기 단계에서 ai-serving-pool 과도 격리 시 스케줄 복잡도만 증가할 수 있음
- `AI Worker/Model`를 별도 풀로 둔 이유:
    - 배치/모델 워크로드가 온라인 트래픽 파드 자원을 잠식하는 것을 방지
- `data-pool`을 별도 풀로 둔 이유:
    - Redis/Kafka는 메모리/디스크 민감도가 높아 app/ai와 자원 경합 시 장애 반경이 커짐
    - CDC(Debezium)와 broker 리소스를 분리해 핵심 API 경로와 독립적으로 운영

## 4.3 Node Reserved / Eviction 정책

초기 적용 기준(2vCPU/8Gi 노드)

- `kubeReserved`: `cpu 150m`, `memory 400Mi`, `ephemeral-storage 1Gi`
- `systemReserved`: `cpu 150m`, `memory 600Mi`, `ephemeral-storage 1Gi`
- 합계 예약: `CPU 300m / Memory 1Gi / Ephemeral 2Gi`
- 예상 allocatable: 약 `1700m / 7Gi`

운영 원칙:

1. 시스템 안정성을 위해 reserved를 0으로 두지 않음
2. system 파드는 우선 보장
3. 노드 타입이 바뀌면 reserved 프로파일을 별도 관리

eviction:

1. `memory.available < 500Mi`
2. `nodefs.available < 10%`
3. `imagefs.available < 15%`
4. `nodefs.inodesFree < 5%`

## **4.4 Cluster-Node-Pod 구성**

```
[Control Plane]
- cp-1 (2vCPU/4Gi/60Gi, start)
- cp-2 (2vCPU/4Gi/60Gi, scale-out target)
- cp-3 (2vCPU/4Gi/60Gi, scale-out target)

[Worker Plane]
- app-pool: 2 nodes (2vCPU/8Gi each), min 2 / max 5
- ai-serving-pool: 1 node (2vCPU/8Gi), min 1 / max 4
- system-pool: 1 node (2vCPU/8Gi), min 1 / max 2
- data-pool: 1 node (4vCPU/16Gi), min 1 / max 3
```

- Control Plane 증설 정책
    1. 시작: `cp-1` 단일 운영
    2. 안정성 저하 신호 발생 시 `cp-2`, `cp-3`를 추가해 3대 quorum 구조로 전환
    3. `app-node-a/b`: FE, BE, FastAPI 분산 배치
    4. `ai-node-1`: AI Worker, AI Model
    5. `sys-node-1`: CoreDNS, NodeLocalDNS, metrics/log agents
    6. `data-node-1`: Redis master/replica, Sentinel(3), Kafka broker, Debezium
- 증설 시나리오
    1. app-pool request 초과 -> Pending -> autoscaler로 app-node 추가
    2. model pod pending -> ai-serving node 추가
    3. Redis/Kafka 디스크·메모리 압박 또는 broker pending -> data-node 추가

## 4.5 Pod 규칙 및 리소스 정책

### 4.5.1 Pod 리소스 기본값(request/limit)

| 워크로드 | Request CPU | Request Mem | Limit CPU | Limit Mem |
| --- | --- | --- | --- | --- |
| FE (Next.js) | 300m | 512Mi | 700m | 1Gi |
| BE (Spring) | 700m | 1.2Gi | 1500m | 2Gi |
| FastAPI (AI API) | 500m | 800Mi | 1200m | 1.5Gi |
| AI Worker | 400m | 700Mi | 1000m | 1.2Gi |
| AI Model | 800m | 2Gi | 1800m | 4Gi |
| Redis Master | 400m | 1Gi | 1000m | 2Gi |
| Redis Replica | 300m | 768Mi | 800m | 1.5Gi |
| Redis Sentinel | 100m | 128Mi | 200m | 256Mi |
| Kafka Broker | 1000m | 2Gi | 2000m | 4Gi |
| Debezium Connector | 400m | 1Gi | 1000m | 2Gi |

## 4.5.2 Pod 배치 규칙

1. FE/BE replica 최소 2노드 분산(anti-affinity)
2. AI Model은 전용 노드(`taint/toleration`)에만 배치
3. system workload는 우선순위 보장(`PriorityClass`) 적용
4. 동일 Deployment replica의 단일 노드 편중 금지
5. Redis master/replica는 동일 노드 배치 금지(anti-affinity)
6. Sentinel 3개는 가능하면 2개 이상 노드로 분산
7. Kafka broker는 data-pool 고정 + broker 간 anti-affinity 적용
8. Debezium은 data-pool에 배치하고 connector restart 정책 고정

## 4.5.3 운영 금지 규칙

1. 임시 toleration으로 model 전용 노드 우회 배치 금지
2. 수동 patch로 affinity/anti-affinity 제거 금지
3. request/limit 미기재 파드 운영 금지
4. Redis/Kafka를 app/ai 노드에 임시 배치하는 우회 운영 금지

## 4.6 노드/파드 스펙과 비용

### 4.6.1 노드 스펙 인스턴스 타입 매핑

| 구분 | 노드 스펙 | 인스턴스 종류 | 비고 |
| --- | --- | --- | --- |
| Control Plane | 2vCPU / 4Gi / 60Gi | `t4g.medium` | 시작 1대, 필요 시 3대로 증설 |
| app-pool | 2vCPU / 8Gi | `t4g.large` | FE/BE/FastAPI 수용 |
| ai-serving-pool | 2vCPU / 8Gi | `t4g.large` | Worker/Model 전용 |
| system-pool | 2vCPU / 8Gi | `t4g.large` | CoreDNS/NodeLocal/agent |
| data-pool  | 4vCPU / 16Gi | `t4g.xlarge` | Redis/Sentinel/Kafka/Debezium |

### 4.6.2 파드 리소스와 노드 수용 개념

- 파드 수용은 `요청량(request) 합계 <= 노드 allocatable`로 판단

정의된 자원의 request/limit을 토대로 판단

- FE(300m/512Mi) 2개 + BE(700m/1.2Gi) 1개 = `1300m / 2.2Gi`
- BE 2개만 배치 = `1400m / 2.2 Gi`

### 4.6.3 비용 산정표

| 항목 | 계산식 | 설명 |
| --- | --- | --- |
| EC2 비용 | `시간단가 x 730 x 노드수` | 온디맨드 기준 월 환산 |
| EBS 비용(CP) | `GB-월 단가 x 60Gi x CP 노드수` | CP 노드 디스크 비용 |
| 총합(기본) | `EC2 합 + EBS 합` | 전송/스냅샷/공인IP는 별도 |

운영 시작 구성 월비용 식

1. Control Plane: `t4g.medium x 1대 + EBS 60Gi x 1`
2. Worker: `t4g.large x (app 2 + ai 1 + system 1)`

---

# 5. 네트워크 설계

## 5.1 기본 구조

- 외부 사용자 요청
    - `Client -> Cloudflare -> ALB -> ingress-nginx -> BFF`
- 내부 서비스 호출
    - `BFF -> BE`
    - `BFF -> AI API`
    - `AI API -> AI Model`
- 외부 데이터 계층 호출
    - `BE -> MySQL / Redis`
    - `AI API -> Redis / Milvus 등 필요 계층`
    - `AI Worker -> Queue / Redis / Kafka 등 필요 계층`

## 5.2 Service/노출 원칙

- 내부 통신: `ClusterIP` 기본
    - NodePort 직접 외부 노출 금지
    - API Gateway는 1차 미도입
- `ClusterIP` 선택 이유
    1. BFF/BE/AI 라우팅 규칙을 Ingress 한 곳에서 관리하기 위함
    2. 현재는 BFF + OAuth 구조로 인증/오케스트레이션이 가능하여 API Gateway 필수성이 낮음

## 5.3 Ingress 설계

- Controller: `HAProxy`
- 선정 이유
    1. Web/API 혼합 트래픽을 기본 모델에서 처리
        1. 현재 우리 서비스는 `FE/BFF -> BE / AI API` 와 채팅성 장기 연결이 같이 있는 상황
        2. Host/Path 기반 라우팅은 기본 Ingress로 처리, timeout 계열은 ConfigMap이나 Ingress annotation으로 계층별로 고정
    2. 모니터링 지표 수집의 원활함
        1. HAProxy Ingress는 HAProxy Stats page와 Prometheus endpoint를 제공하므로, ingress 계층에서 오류율/지연/연결 수를 바로 수집 가능
        2. 우리 서비스는 BFF가 fan-out 중심 계층이므로 병목 구간이 ingress인지 application pod인지 분리해서 보기 위함
- 운영 시작 체크포인트(HAProxy Ingress)
    1. timeout 기본값을 ConfigMap으로 기본 고정
    2. 표준 annotation 세트 문서화
    3. Ingress 관측 기본 대시보드 선제 구성
        1. 5xx 비율, 요청 지연, 활성 연결 수, health check 등 앱 지표와 분리

## 5.4 WebSocket 안정성

- WebSocket은 HTTP API보다 연결 유지가 핵심이므로, Ingress에서 아래 항목을 필수로 고정함.
- Cloudflare/ALB/Ingress/App 중 가장 짧은 timeout이 실질 연결 수명을 결정하므로, 계층별 값을 문서로 고정
- 필수 Ingress 설정(HAProxy Ingress)
    1. `timeout-connect: 60s`
        - backend 연결 수립 지연이 길어질 때 빠르게 실패시키기 위한 값
    2. `timeout-client: 1h`
        - client 측 inactivity timeout
    3. `timeout-server: 1h`
        - backend 측 inactivity timeout
    4. `timeout-tunnel: 1h`
        - WebSocket 업그레이드 이후 장기 연결의 실질 idle timeout 기준
    5. `timeout-http-request: 15s`
        - 느린 헤더 전송이나 비정상 연결을 빠르게 정리하기 위한 값
    6. `timeout-http-keep-alive: 300s`
        - 일반 HTTP keep-alive 연결 유지 기준
    7. `option http-keep-alive` 유지
        - 일반 Web/API 요청의 재사용 연결 효율 유지
    8. WebSocket 경로는 **일반 API 경로와 분리된 정책 세트** 로 관리
        - 일반 API는 표준 HTTP timeout
        - 채팅 / 스트리밍 / 장기 연결 경로는 `timeout-tunnel` 기준 적용

## 5.5 CNI 결정

### 5.5.1 서비스 요구사항

1. 비스의 핵심 요청 경로는 `BFF -> BE`, `BFF -> AI API`, `AI API -> Model` 구조로 namespace / label 기준으로 **강한 내부 통신 통제**를 통해 보안 확보
2. 외부 서비스와 연동된 애플리케이션의 **허용 경로를 명시적으로 유지**
    - `app -> ai`, `app/ai -> mysql/redis`, `oauth/jwks/external api -> 443` 등 예외 경로 관리 필요

### 5.5.2 후보별 적합성

| 후보 | 우리 요구사항 적합도 | 판단 |
| --- | --- | --- |
| Calico | NetworkPolicy 기능 성숙, default deny/allow-list 운영에 적합, 운영 자료와 레퍼런스 풍부 | **채택** |
| Cilium | 성능/가시성 장점 큼. 다만 설정 요소가 많아 초기에 도입하기에 많은 시간 소요가 예상됨 | 추후 검토 |
| Flannel | 단순 연결 목적에는 유리하나, Network Policy를 공식적으로 지원하지 않아 현재 필요한 정책 제어 수준에는 한계 | 비채택 |

### 5.5.3 결론과 적용 방식

- **Calico 1차 채택**
- 우리 서비스 기준 핵심 이유
    1. namespace 분리 구조에서 `default deny + allow-list`를 안정적으로 강제 가능
    2. Egress/NAT/OAuth 같은 외부 의존 경로를 정책으로 일관되게 관리 가능
    3. 현재 팀 역량과 운영 비용 제약에서 가장 현실적인 선택
- 데이터플레인 모드: **VXLAN 시작**, 성능/규모 요구 상승 시 BGP 전환 검토

### 5.5.4 Calico 데이터플레인 선택(VXLAN vs BGP)

| 항목 | VXLAN | BGP |
| --- | --- | --- |
| 필수 초기 설정 | Calico `IPPool` 캡슐화 모드(`vxlanMode`)와 `MTU`만 우선 고정 | Calico `BGPConfiguration` + 노드/ToR 피어링, ASN 충돌/라우팅 정책까지 함께 설계 필요 |
| 운영 중 자주 보는 포인트 | `MTU mismatch`로 인한 재전송/지연, encapsulation 오버헤드, 노드 간 터널 상태 | 피어 Down, 잘못된 라우트 광고, 경로 flap, 외부 라우팅 장비 정책과 충돌 |
| 장애 발생 시 확인 경로 | 노드 간 Pod 통신, `IPPool/Felix` 설정, 패킷 단편화 여부 | BGP 세션 상태, 광고된 prefix, ECMP/라우팅 테이블 반영 상태 |
| 현재 우리 환경 적합성 | **높음** (정책/관측 체계 먼저 고정 가능) | 중장기 검토 (네트워크 운영 체계 성숙 이후) |
- 우리 서비스에서 VXLAN으로 시작하는 이유
    1. 지금 단계에서 먼저 고정해야 하는 것은 `default deny`, allow-list, NAT 정합 같은 정책 체계이며, VXLAN은 이 구성을 빠르게 안정화하기 좋음
    2. BGP는 피어링/ASN/라우팅 정책을 잘못 잡으면 클러스터 외부 경로까지 영향이 퍼질 수 있어, 현재 팀 운영 모델에서는 장애 반경이 큼
    3. 현재 구조(`Cloudflare -> ALB -> Ingress`)에서는 네트워크 성능 최적화보다 정책 일관성과 장애 재현 가능성이 우선순위임

## 5.6 kube-proxy 모드

| 항목 | iptables | ~~IPVS~~ deprecated | nftables |
| --- | --- | --- | --- |
| 처리 방식 | 규칙 체인 매칭 기반 | 커널 L4 가상서버 테이블 기반 | Linux nftables ruleset ****기반. iptables 대비 rule 처리와 업데이트 경로를 개선 |
| 운영 특성 | 기본값에 가깝고 단순, 디버깅/운영 레퍼런스 많음 | 서비스/엔드포인트가 많아질수록 처리 효율 이점 가능 | 매우 빠른 맵 조회 시간, 입증되지 않은 안정성 |
| 우리 현재 단계 영향 | 소규모에서는 체감 이점 차이가 제한적 | 규모 증가 구간에서 의미 있는 개선 가능 | kube-proxy와 100% 호환이 되지 않도록 설계되어있어 현재 팀 수준에서 해당 이슈를 해결할 때 시간 소요 예상 |

### 5.6.1 우리 서비스가 iptables로 시작하는 이유

- 리눅스 iptables 기반의 안정된 서비스
- K8s v1.35 사용 예정인데 IPVS가 K8s 서비스 방향에 맞지 않아 deprecated 됨
- nftables는 현재 팀 상황에서 kube-proxy와 호환되지 않는 이슈 발생 시 다른 업무에 영향을 줄 것이라 판단, 또 현재 pod 수가 적은 편이라 iptables로 성능 저하를 느끼기 힘듦

## 5.7 NetworkPolicy / Egress / NAT

- 기본 원칙: namespace별 `default deny`
- allow-list 예외만 허용
- NAT 정합 필수
    - private route table `0.0.0.0/0 -> NAT`
- 우리 서비스 기준 필수 허용 경로 예시
    1. `prod-app -> prod-ai` (내부 AI API 호출)
    2. `prod-app/prod-ai -> mysql/redis` (데이터 접근)
    3. `prod-observability -> 각 namespace metrics endpoint` (관측 수집)
- Egress 명시 기준
    1. 허용 단위: 목적지(서비스/도메인/CIDR) + 포트 + 목적(왜 필요한지)까지 함께 기록
    2. 외부 통신은 기본 `443`만 허용

## 5.8 DNS 런타임

- 구성: **CoreDNS, NodeLocal DNSCache**
- CoreDNS: min 2, anti-affinity, system-pool 우선
- NodeLocal: DaemonSet(모든 worker)
- 선정 이유
    1. BFF/BE/AI 간 내부 호출이 많아 DNS 지연이 바로 API 지연으로 전파됨
    2. NodeLocal cache로 버스트 시 CoreDNS 집중 부하를 완화할 수 있음
    3. 장애 시 확인 지점(CoreDNS/NodeLocal)을 분리해 원인 파악이 쉬움
- 역할 분리
    1. CoreDNS
        - Kubernetes 내부 서비스 디스커버리 전담
        - `.svc.cluster.local` 질의를 Service/Endpoint로 해석
    2. NodeLocal DNSCache
        - 각 노드에서 DNS 질의를 캐시/중계
        - Pod -> NodeLocal -> CoreDNS 순으로 질의해 지연과 타임아웃을 줄임
- Private Route53과의 관계
    1. Kubernetes 내부 서비스 이름(`.svc.cluster.local`) 해석은 Route53이 아니라 CoreDNS/NodeLocal이 담당
    2. Private Route53은 계속 사용하며, 클러스터 내부 서비스 디스커버리 책임을 CoreDNS로 전환

## **5.9 OAuth / Runpod 외부 연동 설계**

- 우리 서비스에서 상시 외부 통신이 필요한 핵심 경로는 OAuth / Runpod 경로임.
- 설계 원칙
    1. 외부 연동은 `prod-app`, `prod-ai`에서만 허용
    2. 목적지는 OAuth issuer, Runpod 엔드포인트 도메인으로 제한
    3. 포트는 `443`만 허용, 그 외 외부 포트는 기본 차단
    4. NAT 경유 고정 egress IP 기준으로 외부 연동 정책 관리

---

# 6. 스토리지 및 상태성

## 6.1 PV/PVC/StorageClass 결론

- **OpenEBS**
    - 근거: 환경 이식성 우선
- 선택 이유
    1. 이식성 우선
        - PLG와 Kafka 계열은 장기 운영 시 클러스터/환경 이동 가능성을 열어두고자함.
        - 이 워크로드를 특정 EBS에 강하게 묶으면, 환경 변경 시 마이그레이션 절차와 운영모델이 함께 깨지기 쉽다고 판단
        - 따라서 환경 종속성을 줄이고 Kubernetes 내부 표준으로 운영 일관성을 확보하고자 함
    2. stateful 공통 운영 모델
        - PLG, Redis, Kafka 등 상태성 워크로드에 대해 동일한 StorageClass 운영 모델 적용 가능
        - 워크로드별 PVC 템플릿 표준화를 만들기 쉬움
    3. 팀의 중장기 방향
        - 단기 운영 단순성보다 중장기 이식성과 통제력을 우선하는 선택

## 6.2 운영 원칙

### 6.2.1 StorageClass 표준화

- 목표
    - 서비스마다 다른 스토리지 정책을 쓰지 않도록 고정해 운영/복구 절차를 통일
    - Pod 배치 위치(AZ/노드) 기준으로 바인딩해 불일치 리스크를 줄이고 PVC 삭제 실수 시 데이터 즉시 삭제를 방지하며 운영 중 용량 부족 시 재배포 없이 확장할 수 있어야 함
- 고정 항목
    - `volumeBindingMode: WaitForFirstConsumer`
    - `reclaimPolicy`: 운영은 기본 `Retain`, dev는 필요 시 `Delete`
    - `allowVolumeExpansion: true`

### 6.2.2 PVC 템플릿 표준화

- 목표
    - 상태성 워크로드 PVC 선언 형식을 통일해 리뷰/운영 누락을 줄임
    - 용량/접근모드/백업대상 누락을 사전에 차단하고 백업/점검 자동화에서 라벨 기반 대상 추출이 가능해짐
- 고정 항목
    - `accessModes`: 기본 `ReadWriteOnce`
    - `resources.requests.storage`: 워크로드별 기본값 사전 정의
    - `storageClassName`: 승인된 표준 StorageClass만 사용
    - 라벨: `backup=true`, `data-tier=stateful` 등 백업/운영 분류 라벨 필수

### 6.2.3 StatefulSet + volumeClaimTemplates 필수

- 목표
    - Pod 재시작/재스케줄 시에도 Pod별 데이터 식별성을 유지
    - 수동 PVC 생성/매핑 실수를 줄일 수 있음
- 적용 방식
    - StatefulSet의 `volumeClaimTemplates`로 Pod별 고유 PVC 자동 생성

### 6.2.4 PDB 필수

- 목표
    - 노드 점검/업데이트/드레인 시 상태성 Pod가 동시에 내려가는 상황 방지
    - 유지보수 중에도 가용성 하한을 지키고자 함
- 고정 기준
    - Stateful 워크로드는 `minAvailable` 또는 `maxUnavailable` 반드시 지정

<img width="1171" height="747" alt="k8s architecture" src="https://github.com/user-attachments/assets/7207a9f3-2d7b-4f3d-93a1-5786c1dd25f0" />
