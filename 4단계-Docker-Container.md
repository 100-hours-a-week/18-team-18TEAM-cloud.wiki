# 1. 서비스 개요

- CARO는 디지털 명함 서비스로서 **사용자가 찾는 정보를 정확하게 제공**하고(정확성), **필요한 순간 언제든 응답**할 수 있도록 서비스 가용성을 확보하며(가용성), 업무 시간대 **집중 트래픽에도 지연 없이 처리**할 수 있도록 탄력적으로 확장 가능한 구조(확장성)로 설계
- 또한 신뢰성을 위해 장애·배포 실패 발생 시 빠른 롤백이 요구 됨.

### 주 고객층

- 개발 회사의 인사팀 (HR)
- 타 회사와 협업하며 외부 담당자와 빈번히 연락이 필요한 실무자

### 고객이 주로 사용하는 핵심 기능

> “필요한 순간에 특정 인물을 빠르게 찾아 연락할 수 있어야 한다”
> 
1. **명함을 교환한 사람 검색 (명함첩 검색)**
    - 요구사항: 응답 지연 최소화
    - 특성: 조회 중심 (READ), 업무 시간대 사용 집중
2. **조건에 맞는 사람 검색 (전체 서비스 사용자 내 검색)**
    - 요구사항: 동시 사용자 증가에도 안정적으로 동작 (동시 연결 유지)
    - 특성: 채팅 및 AI 기능은 연결 유지 시간이 길고, 사용자 증가 시 동시 연결 수가 급격히 증가
    - 리스크: 인스턴스 당 동시 연결 / 메모리 / 커넥션 자원 한계로 병목 발생 가능

### 수평적 확장을 선택한 이유 (제한된 클라우드 운영비)

- 목표
    - 제한된 운영비 하에서 **업무 시간대 피크 트래픽에도 성능을 유지(확장성)** 하고, 장애 발생 시에도 **서비스가 지속되도록(고가용성/내결함성)** 아키텍처를 구성하는 것.
- 수평적 확장을 선택한 이유
    1. 확장성 (탄력성): 수직 확장(고사양 단일 인스턴스)은 피크 기준으로 상시 비용이 발생함. 반면 수평 확장은 트래픽 변동에 맞춰 인스턴스를 증설/축소할 수 있어 **피크 시간대 성능을 확보하면서 비피크 비용을 절감** 가능
    2. 신뢰성 (SPOF 제거): 단일 인스턴스 구조는 서비스 장애 시 서비스 전체가 중단되는 SPOF. 수평 확장(다중 인스턴스) 구조는 일부 장애가 발생해도 **서비스를 지속**할 수 있고, 무중단 배포에도 유리

---
<br>

# 2. 컨테이너화 도입

버전 1.

- 주 고객층인 인사팀이나 외부 담당자와 빈번히 연락해야 하는 실무자들이 서비스를 주로 이용하는 이유는
    1. 빠른 연락
    2. 필요한 인재 연결
    
    이라고 판단
    
- 주 사용자가 직장인이므로 일과 시간 내 피크가 요동치는 성격을 띌 것이라고 판단
- 피크가 요동치는 상황에서 서버를 안정적으로 운영하기 위해 스케일아웃 속도와 서버 안정성이 중요할 것
- jar 등 빌드 산출물로 배포를 할 경우 운영환경 세팅(java 설치 등)에 시간이 오래 걸릴 것이므로 운영환경이 패키징된 컨테이너 도입이 필요하다고 판단

버전 2. 

- 서비스의 특성이 수평적 확장에 유리한 구조가 필요
- 빌드 산출물을 직접 배포하는 방식은 직접 서버에 환경을 구성하므로 OS, PATH, timezone 등의 영향으로 환경 재현성이 낮고 배포 실패 가능성이 높음.
- 가상화 이미지를 통한 배포는 실행 환경을 이미지 단위로 패키징하여 직접 배포 형식에 반해 이식성이 높고 수평 확장에 유리한 구조임
- 이때, **제한된 클라우드 운영비 내에서 서비스 확장성과 신뢰성을 확보가 가능한 가상화 방식을 선정**하고자 함.

## 가상화 도구
<img width="100%" alt="image (4)" src="https://github.com/user-attachments/assets/c58591db-b5b2-42e4-a445-5043a1d41c05" />

| **구분** | **VM** | **Container** |
| --- | --- | --- |
| 가상화 방식 | 하이퍼바이저 기반 가상화 | **애플리케이션 가상화** |
| 이미지 내 패키징 구성 요소  | App + Runtime + Lib + Guest OS | App + Runtime + Lib |
| 격리 단위 | 게스트 OS 단위 격리 | 프로세스 단위 격리 |
| OS 의존성 | 의존성 없음. | 리눅스 기반의 기능과 호스트 OS에 의존성 |
| 운영 모델의 Mutable | O ( 실행 중 서버 상태 변경 가능) | X (이미지 교체 기반 변경) |
| 실행 관리 | 명령형 운영 | **선언적 운영** |
| 환경의 재현성 및 일관성 | 구성 드리프트 발생 가능 | **변경 불가한 이미지 기반 배포로 일관성 확보** |
| 이미지 용량 | 일반적으로 GB 단위 | 일반적으로 MB 단위 |
| 수평 확장 | 부적합 (OS 단위 확장) | 적합 (프로세스 단위 확장) |
| 배포/롤백 난이도 | 높음 (스냅샷/재설치, mutable) | **낮음 (태그 전환, immutable)** |
| CI/CD 통합 | 상태 변경이 가능해 적합하지 않음.  | 태그 기반의 전환이 빨라 적합 |
| 클라우드 사용 목적 | 인프라 레벨 가상화  | **애플리케이션 레벨 가상화** |
| 주요 사례 | DB, GPU, Multi-tenant 보안 | Web, API, Microservice, Worker |

### 컨테이너 선택

- 배포 비용이 작고 운영 비용 최적화
    - VM은 OS 레벨 격리로 메모리/CPU 비용이 더 큰데, 애플리케이션 레벨 배포로 필요하지 않음
    - 수평 확장에 유리한 이식성
    - 비교적 가벼운 이미지를 활용한 환경 재현성 확보
- 선언적 구성 방식으로 배포/롤백/확장/복구 등의 운영 절차 자동화 가능

**애플리케이션 배포와 운영의 부담을 줄이고 CI/CD 기반의 운영 효율을 확보하기 위해 컨테이너를 선택**

## 컨테이너화 도구 선정

### **선정 기준**

- 제한된 클라우드 운영비 내에서 서비스 확장성과 신뢰성을 확보하기 위해 OCI 기반 컨테이너 생태계를 선택
- OCI 표준 준수는 이식성/상호 운용성을 제공하며, 특정 공급업체에 대한 종속성을 완화하고 Build/Run 환경의 분리를 가능하게 함
- CPU·메모리 사용을 최소화를 통한 비용 최적화
- 인스턴스/컨테이너 수평 확장으로 SPOF 제거 및 장애 내성 확보 가능

### **컨테이너화 도구**

| **구분** | **Docker** | **Podman** | **Buildah** | **Kaniko** | **containerd** |
| --- | --- | --- | --- | --- | --- |
| Container Build | O | 🔼 <br> (내부적으로 Buildah 활용) | O | O |  |
| Container Runtime | O <br> (내부적으로 containerd 활용) | O |  |  | O |
| 제공 서비스 | Build + Run + Network + Volume + Logs + Compose | Run + Network(CNI) + Volume + Pod + Logs + Systemd + REST API | Build 전용 | Build 전용 | Runtime 전용 |
| 운영 난이도 | 낮음(개발자·운영 통합형) | 중간(systemd·CNI 조합) | 낮음(CI 친화) | 중간(성능 튜닝 필요) | 높음(운영을 도와주는 기능이 없어 오케스트레이터 없이 사용불편) |
| 표준 OCI 생태계 | OCI Image Spec / OCI Runtime Spec / OCI Distribution 표준 호환 가능 | OCI Image Spec / OCI Runtime Spec / OCI Distribution 표준 | OCI Image Spec 표준 | OCI Image Spec / OCI Distribution 표준 | OCI Runtime Spec / OCI Distribution 표준 |
| 빌드/런타임 분리 설치 가능(통합형) | X | O |  |  |  |

### **Runtime 도구**

| **구분** | **Docker** | **Podman** | **containerd** |
| --- | --- | --- | --- |
| Daemon | O | X | O |
| OCI Runtime Spec | O | O | O |
| rootless | X | O | O(제한) |
| 재시작 정책 | docker 기반 제공 | systemd 기반 제공 | 없음 |
| health check | docker 기반 제공 | systemd 기반 제공 | 없음 |
| 모니터링 | docker 기반 제공 | journalctl/cgroups | 없음 |
| CLI UX | docker | podman | ctr |
| UX | 개발자 중심 통합 CLI 제공 | OS 수준 **서비스 운영 경험** | API 통합에 적합 |
| idle cost | 64.4 MB | 거의 없음 | 35.4 MB |
| 운영 난이도 | 좋음 | 좋음 | 높음 <br> ( 재시작 정책, 모니터링 등의 기능 제공 없음) |

**Docker와 podman 실행 시 자원 사용량**

동일한 컨테이너 이미지로 동일 하드웨어 환경에서 빌드·실행하여 자원 사용량을 비교함.

| **항목** | **Docker** | **Podman** |
| --- | --- | --- |
| daemon | O | X  |
| idle RAM | ~148MB | 0 |
| container 당 RAM | ~10MB | ~12MB |
| idle CPU | dockerd + containerd 고정 소모 | 거의 없음 |
| 운영 프로세스 | dockerd/containerd | conmon |

**Runtime 도구 선정**

- Daemonless한 구조로 CPU/MEM 자원 효율성이 더 높은 Podman 선정
- 오케스트레이션을 사용하지 않기 때문에, containerd 대비 systemd 기반 제공 기능으로 운영 난이도도 좋은 Podman 선택

### **빌드 도구 비교**

| 구분 | Docker | Buildah | Kaniko |
| --- | --- | --- | --- |
| Daemon  | 필요 | 불필요 | 불필요 |
| Rootless | 제한적 지원 | 지원 | 지원 |
| OCI 표준 이미지 | X (호환 가능) | O | O |
| 레이어 처리 | 커널 overlayfs | 커널 overlayfs <br> userspace tar/merge | userspace tar/merge |
| Build cache | O <br>: Dockerfile 단계 캐싱 | O<br>: 제한적 사용 | 로컬 캐시는 없음, remote 레이어 비교 기반 활용 |
| 빌드 성능 | 빠름 | 빠름 | 느림 |
| Idle cost | 64.4 MB | 0 | 0 |

**idle cost: 유휴 상태일 때 발생하는 비용

**idle cost 계산**

1. Docker 
    - dockerd + containerd 데몬 상시 실행
    - Mem: 29.0MB(dockerd) + 35.4 MB(containerd), CPU: ~327ms
2. Buildah + Kaniko: daemonless로 빌드 시에만 프로세스 발생

**레이어 처리 방식에 따른 캐시/빌드 성능**

| **방식** | **설명** | **성능 영향** |
| --- | --- | --- |
| **커널 overlayfs 기반** | 커널 레벨에서 파일 변경만 COW(copy-on-write) 방식으로 레이어 병합 | 캐시 활용이 효율적이며 빌드 속도 빠름 |
| **userspace tar/merge 기반** | tarball로 레이어 생성 후 사용자 공간에서 병합 | 레이어가 많거나 파일 수가 많은 경우 비용 증가(CPU, I/O) 및 캐시 비효율 |

**Docker와 Buildah 자원 사용량**

동일 서비스 이미지를 동일 하드웨어 환경에서 빌드·실행하여 자원 사용량을 비교함.

**(1) 빌드 시간 비교**

| **도구** | **모드** | **실행 종료까지의 총 경과 시간** |
| --- | --- | --- |
| **Buildah** | Cold | **3:07.93** |
| **Buildah** | Warm | **2:39.54** |
| **Docker** | Cold | **2:51.07** |
| **Docker** | Warm | **1:34.10** |

**(2) 메모리 사용량 비교**

| **도구** | **모드** | **실행 전 MEM** | **실행 후 MEM** | **증가** |
| --- | --- | --- | --- | --- |
| **Docker** | Cold | 32,248 KB | 39,464 KB | **+7,216 KB** |
| **Docker** | Warm | 38,648 KB | 39,464 KB | **+816 KB** |
| **Buildah** | Cold | 20,082 KB | 27,800 KB | **+7,718 KB** |
| **Buildah** | Warm | 27,803 KB | 34,644 KB | **+6,841 KB** |

> Docker는 **overlayfs 기반 레이어 캐싱 최적화** 로 Warm mode 실행 시 성능이 빨라 반복 빌드에 유리함
> 

**(3) Peak RSS 비교**

| **도구** | **모드** | **Max RSS** |
| --- | --- | --- |
| **Buildah** | Cold | **6,796 KB** |
| **Buildah** | Warm | **6,796 KB** |
| **Docker** | Cold | **6,884 KB** |
| **Docker** | Warm | **6,820 KB** |

** RSS: OS에서 잡고 있는 물리 메모리

> Docker와 Buildah의 메모리 사용량은 비슷함.
> 

**빌드 도구 선정**

- Podman이 OCI 기반의 실행 환경을 사용하므로, 빌드 단계에서도 OCI Image Spec을 지원하는 Buildah를 선택
- Buildah는 daemonless 구조로 추가 데몬 자원을 사용하지 않으며, overlays 기반의 레이어 빌드 방식으로 빌드 성능과 캐시 활용성을 제공
- Docker는 warm 빌드 시 캐시 효율이 우수하지만, CI/CD 환경은 대부분 cold 빌드가 실행되므로 해당 장점이 제한적

---

<br>

# 3. 서비스 내 컨테이너화

서비스의 핵심 기능은 “사용자가 원하는 상대를 찾는 것” 

1. **내가 이미 연락처를 교환한 사람을 찾는 경우 → 즉시 응답이 필요**
2. **서비스 전체 사용자 중 조건에 맞는 사람을 찾는 경우 → 채팅과 AI 요청이 동반되며 연결 시간이 길어져 사용자 증가에 따라 부하가 누적되는 구조**
3. **디지털 명함 서비스로 신뢰성있는 응답이 중요**

이를 기준으로 컨테이너화 범위를 선택하고자 함

| **기준** | **설명** |
| --- | --- |
| **1. 실행 환경 재현성이 중요한가?** | 환경에 따라 동작이나 결과가 달라지는 리스크를 방지해야함 |
| **2. 수평적 확장이 빈번하거나 필요할 가능성이 큰가?** | 트래픽 증가에 대비하기 위해 수평적 확장을 해야함 |
| **3. 배포 주기가 빠른가?** | 새 버전 배포가 빈번하게 발생함. |
| **4. 롤백/복구 요구가 높은가?** | 장애, 성능 저하, 품질 이슈 발생 시 이전 버전으로 빠르게 되돌려야 할 필요가 있음 |

| **기준** | Next.js | Spring Boot | FastAPI | Redis | MySQL |
| --- | --- | --- | --- | --- | --- |
| **1. 실행 환경 재현성이 중요한가?** | Node + 패키지 버전에 따른 환경 재현 필요 | JVM + Gradle 의존성 + JDK/JRE 버전에 따른 환경 재현 필요 | Python 런타임 + 패키지 버전 영향 | 실행 환경 재현 요구 낮음 | 실행 환경 재현 요구 낮음 |
| **2. 수평적 확장이 빈번하거나 필요할 가능성이 큰가?** | SSR 시 CPU/메모리 부담으로 확장 필요 | 서비스의 RestAPI 뿐만 아니라, 채팅/AI 요청 증가 시 대응하기 위해 확장 필요 | AI 요청 지연 + CPU 부하에 따른 확장 필요 | 특수 확장 필요(Cluster이나 샤딩) | 특수 확장 필요 (리플리케이션이나 샤딩) |
| **3. 배포 주기가 빠른가?** | 기능 확장 및 UI 변경이 잦음 | 기능 확장이 잦음 | 기능 확장이 잦음 | 느림. | 느림 |
| **4. 롤백/복구 요구가 높은가?** | 높음 | 높음 | 높음 | Failover가 중요 | 데이터 무결성 중요 |
| **컨테이너화 적용 결정** | O | O | O | X  | X  |
- MySQL: 데이터 무결성과 신뢰성이 중요하므로, 컨테이너로 직접 운영하기보다 RDS 를 활용하는 것이 운영 비용이 줄어들 것이라고 판단

# 4. 컨테이너 이미지 빌드 및 관리

## **컨테이너 이미지**

### **프론트엔드(Next.js)**

**베이스 이미지 선정**
> Next.js: 15.5 버전 사용 → node 18 이상 필요 <br> 개발 환경: node.js version 24

> 
- 컨테이너 기반 배포에서는 동일 이미지 기반 용량
    - full > slim > alpine 순
- alpine 도입을 고려했지만 대부분의 Linux 서버는 glibc 기반인 반면, alpine은 musl libc 기반
    - 외부 바이너리 또는 언어 런타임이 재빌드 필요한 경우 발생으로 빌드 시간 증가
- **운영 환경과의 호환성과 빌드 효율을 고려하여 slim을 선택**

**레이어 캐시 효율**

- 의존성과 애플리케이션 코드를 분리하여 의존성 레이어 재사용 → **레이어 캐시 효율을 극대화**

```docker
# 의존성 설치
FROM node:24-slim AS deps
WORKDIR /workspace
RUN corepack enable

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

FROM node:20-slim AS builder
WORKDIR /workspace
RUN corepack enable

# 의존성 재사용
COPY --from=deps /workspace/node_modules ./node_modules

COPY . .
RUN pnpm build

FROM node:24-slim AS runner
WORKDIR /workspace
RUN corepack enable

COPY --from=builder /workspace/.next ./.next
COPY --from=builder /workspace/public ./public
COPY --from=builder /workspace/node_modules ./node_modules

EXPOSE 3000
CMD ["pnpm", "start"]
```

### **백엔드(Spring Boot)**

**베이스 이미지 선정**

> Spring Boot: 3.5 버전 사용 → 개발 환경과 동일하게 Java 21버전 사용
> 
> 
> 개발 환경: Java version 21
> 

**빌드/런타임 분리**

- 빌드에는 `jdk`가 필요하지만, 운영에는 `jre`만 필요하므로
- `eclipse-temurin:21-jdk-jammy` → 빌드
- `eclipse-temurin:21-jre-jammy` → 런타임
- 로 운영 이미지를 더 작고 단순하게 유지

**레이어 캐시 효율**

- Gradle 빌드 특성상 “소스 변경”이 가장 잦고, “의존성 정의 파일”은 상대적으로 덜 바뀌므로
    - **의존성 정의 파일 레이어를 먼저** 두고
    - `dependencies` 단계에서 캐시가 최대한 재사용되게 구성 → 빌드 시간 안정화
- 또한 **빌드 결과물(JAR)만 런타임 이미지에 복사**하여 운영 이미지를 깨끗하게 유지

```docker
# backend/Containerfile

# Build Time Stage, 2번 기준에 맞게 빌드타임/런타임 분리
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace

# 1번 기준에 맞게 의존성 먼저 복사
COPY gradlew gradlew.bat settings.gradle* build.gradle* gradle.properties* ./
COPY gradle ./gradle

RUN chmod +x ./gradlew
# Gradle 캐시 저장
RUN ./gradlew --no-daemon dependencies

# 소스 복사
COPY . .

# 빌드, 테스트와 분리할 상황이므로 테스트 제외 빌드
ARG SKIP_TESTS=true
RUN ./gradlew --no-daemon bootJar -x test

# Runtime Stage, 2번 기준에 맞게 빌드타임/런타임 분리
FROM eclipse-temurin:21-jre-jammy AS runtime
WORKDIR /app

# non-root
RUN useradd -r -u 10001 app && chown -R app:app /app
USER app

COPY --from=builder /workspace/build/libs/*.jar /app/app.jar

# 컨테이너 메모리 제한에 따른 JVM 힙 비율 설정
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -Dfile.encoding=UTF-8"
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

### **AI(FastAPI)**

**베이스 이미지 선정**

> FastAPI: 3.12 버전 사용 → 개발 환경과 동일하게 Python 버전 3.12 사용
> 
> 
> 개발 환경: Python version 3.12
> 

**빌드/런타임 분리**

- 의존성 설치(venv 구축)를 빌드 단계에서만 수행하고
- 런타임에는 venv + 앱 소스만 포함하여 운영 이미지를 단순화

**레이어 캐시 효율**

- Python은 `requirements.txt`가 바뀌지 않으면 의존성 설치를 재사용할 수 있으므로
    - **requirements.txt를 먼저 복사**
    - `pip install`을 먼저 수행
    - 이후에 앱 소스를 복사하는 순서로 캐시 효율을 확보

```docker
# fastapi/Containerfile

# Build Time Stage, Debian slim 계열로, 기본 이미지보다 가벼움
FROM python:3.12-slim AS deps
WORKDIR /app

# 1번 기준, requirements.txt 변화 없으면 pip install 스킵
COPY requirements.txt ./

# 이미지에 pip install 캐시 안 남기기 위해 빌드타임에서 진행
RUN python -m venv /opt/venv \
  && /opt/venv/bin/pip install --upgrade pip \
  && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

# 2) Runtime Stage, 이 이미지의 경우 C 확장/시스템 라이브러리 의존성 존재 시 python:3.12 사용 예정
FROM python:3.12-slim AS runtime
WORKDIR /app

# non-root
RUN useradd -r -u 10001 app
USER app

# Build Time 중 만든 venv 복사
COPY --from=deps /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# 앱 소스 복사
COPY --chown=app:app . .

EXPOSE 8000
# 프로젝트 엔트리포인트에 맞게 조정(app.main:app 등)
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 컨테이너 이미지 관리 방식

### 현재 상황

- 기존에는 서비스 저장소(Frontend/Backend/AI)에서 빌드 산출물(zip)을 생성해 S3에 업로드하고,
    
    Cloud 저장소가 Release Manifest(ReleaseID 조합 고정 파일)를 기준으로 CodeDeploy Blue/Green 배포를 트리거
    
- 컨테이너 기반으로 전환하면서 배포 스크립트에서 **[ 레지스트리 인증 → 이미지 pull → 컨테이너 실행 ]** 흐름이 안정적으로 동작해야 함

### 선정 기준

1. CodeDeploy 스크립트 기반 배포 방식에서 인증 및 pull을 안정적으로 자동화할 수 있는가?
2. 별도 구축 없이 바로 사용할 수 있는 관리형 서비스인가?
3. 비용이 과도하지 않고 운영에서 예측 가능한가?
4. 위 3개를 충족한다면 보안(접근통제/감사)과 속도(배포 안정성)를 추가로 고려한다.

### 후보군 비교

| 후보 | 1) 인증·pull 자동화(CodeDeploy/EC2) | 2) 관리형 여부 | 3) 비용 예측성 | 4) 보안/배포 안정성 | 판단 |
| --- | --- | --- | --- | --- | --- |
| **A. ECR Private** | **EC2 IAM Role(인스턴스 프로파일)로 로그인 자동화**가 가장 깔끔함. 장기 토큰(PAT) 저장 불필요 | **완전 관리형** | 저장/트래픽이 AWS 과금체계로 **예측 가능** | 리포지토리 정책/IAM으로 접근통제 명확 + 외부 레이트리밋 변수 적음 | **선택** |
| **B. GHCR** | EC2에서 pull하려면 보통 **PAT/토큰 관리**가 필요(저장/회전/유출 리스크) | 관리형 | 정책/요금이 변할 수 있어 장기 예측성은 ECR보다 약함 | GitHub 장애/정책 변경에 배포 안정성 영향 가능 | 차선 |
| **C. Docker Hub** | 인증 없이도 되지만, 운영에선 결국 계정/토큰 관리가 생김 | 관리형 | 플랜/레이트리밋/정책 영향 큼 | **레이트리밋/정책이 배포 안정성을 직접 흔듦**(pull 실패=배포 실패) | 제외 |
| **D. Self-hosted** | 인증/권한은 통제 가능하지만 **운영 부담이 폭증**(HA/백업/패치/디스크) | 직접 운영 | 인스턴스/스토리지/운영비가 고정+변동으로 복잡 | 레지스트리 자체가 SPOF/운영대상 | 제외 |
| **E. S3 tar + docker load** | 레지스트리 인증은 단순할 수 있으나 **레지스트리 기능 자체가 없음**(레이어/디제스트/동시 pull 최적화/표준 API) | S3는 관리형이지만 레지스트리는 아님 | 전송량/배포시간/디스크 사용량이 커져 예측 어려움 | 롤백/추적/재현성이 약해짐(“이미지 식별/검증”이 취약) | 제외 |

### 결론: AWS ECR (Private) 선택

- ECR은 AWS 관리형 레지스트리로 별도 구축이 필요 없고,
    
    EC2 배포 환경에서는 **인스턴스 프로파일(IAM Role)** 을 통해 레지스트리 인증을 자동화할 수 있어
    
    배포 서버에 장기 토큰(PAT 등)을 저장하지 않고도 안정적으로 pull이 가능
    
- 또한 리포지토리 단위 권한 제어(IAM/리포지토리 정책)로 접근 통제가 명확해 운영 리스크를 줄일 수 있음
- 비용 측면에서도 ECR은 완전 무료는 아니지만 저장비가 예측 가능한 수준($0.10/GB·월)이며,
    
    운영 서비스에서 가장 중요한 **“배포 시 pull 실패/인증 실패로 인한 장애”** 가능성을 낮추는 것이 우선이라 ECR을 최종 선택
    

## 이미지 구분 방식 (Release 단위 고정)

### 현재 상황

- FE/BE/AI가 각각 따로 빌드되고, 최종 배포는 배포 책임자가 동일 개발 선상 조합을 골라 Manifest로 고정해서 스테이징 → 운영으로 올림
- 즉, 배포 단위는 서비스 1개 이미지가 아니라 **릴리즈(조합) 1개**

### 이미지를 구분할 수 있어야 하는 이유

- 어떤 코드/의존성으로 빌드된 건지 추적이 필요
- ReleaseID 기준으로 조합 고정이 필요
- 장애 시 원인 추적/롤백을 빠르게 하려면, 현재 운영 이미지 식별자가 명확해야 함.

### 이미지 구분(식별) 방식

- 각 서비스(Frontend/Backend/AI)는 CI에서 빌드 시점에 **커밋 SHA(또는 빌드번호) 기반 태그**로 이미지를 식별
- 배포 시에는 태그만 사용하는 대신 **이미지 digest 기반으로 고정**하여,
    
    동일 ReleaseID에서 항상 동일 이미지를 재현 가능
    

### Release Manifest(조합 고정) 운영 방식

- 배포 책임자는 서비스별 이미지 식별자(tag/digest)를 조합하여 **Release Manifest(ReleaseID)** 로 고정
- 스테이징 검증(헬스체크/스모크) 통과 시 **동일 Manifest를 운영에 그대로 적용**하여 무중단 배포 및 롤백을 단순화

| 구분 | 식별자 | 목적 |
| --- | --- | --- |
| 서비스 빌드(개별) | tag (commit SHA / build number) | 추적성(어떤 코드로 빌드됐는지) |
| 배포 고정(재현) | digest | 동일 Release에서 동일 이미지 보장 |
| 릴리즈 단위(조합) | Release Manifest(ReleaseID) | FE/BE/AI 조합 고정, 스테이징→운영 동일 적용 |

## 환경 변수 관리

- 목표
    - 이미지에는 비밀값을 넣지 않고, 배포 시점에 주입해 유출 리스크를 최소화
    - 인스턴스가 늘어나도(수평 확장) 동일한 방식으로 설정이 재현되도록 함
    - CodeDeploy 배포 흐름에서 **[설정 조회 → env 파일 생성 → 컨테이너 실행]** 을 표준화해 운영 복잡도를 줄임
- 분류
    1. **민감정보(Secrets)**
        - DB 비밀번호, JWT secret, 외부 API Key(OpenAI/RunPod), Redis AUTH 등
    2. **비민감 설정(Config)**
        - 내부 서비스 주소(FastAPI endpoint), 로그 레벨, 타임존, feature flag 등
    3. **프론트엔드 공개 설정(Next.js의 NEXT_PUBLIC_*)**
        - 브라우저로 내려가도 되는 값(API Base URL 등)
        
        → **대부분 빌드 타임에 고정**
        
- 배포 도구
    - 시크릿은 운영 배포를 AWS CodeDeploy에서 관리하고, 스케일아웃을 고려했을 때 중앙화된 관리가 필요하다고 판단하여 AWS Secrets Manager를 통해 배포 시 자동으로 주입 예정.
- 원칙
    - 환경별(dev/prod) 값이 섞이지 않도록 분리.
    - 변경 이력 추적 및 롤백 가능성이 확보되어야 함 (최소 이전 값으로 되돌릴 수 있는 구조).

# 5. 배포 전략 변화

|  | BEFORE | AFTER |
| --- | --- | --- |
| 배포 아티팩트 변경 | 빌드파일(zip) | 컨테이너 이미지 |
| 배포 아티팩트 저장소 변경 | S3(빌드파일에 배포스크립트/설정 번들 포함) | 컨테이너 이미지는 AWS ECR<br>배포 스크립트/설정 번들은 S3 |
| 운영 배포 훅 변경 | (1) S3에서 배포 번들(zip) 다운로드/압축해제 <br>(2) appspec.yml 기준 파일 배치 <br>(3) 기존 프로세스 중단<br>(4) 신규 프로세스 기동<br>(5) 헬스체크/스모크 테스트(ValidateService) | (1) ECR 로그인(IAM Role 기반)<br>(2) Release Manifest 로드<br>(3) 서비스 이미지 pull(tag/digest)<br>(4) 컨테이너 실행/교체 |

** 자세한 내용은 참고 문서 안에 있습니다. (링크)