# 1. CI 파이프라인 구축 개요

## 빅뱅 배포의 한계

현재 Caro는 **빅뱅 배포 전략**을 선택하고 있으며, 다음과 같은 구조적 한계를 가진다.

**빅뱅 배포의 구조적 한계**

| 항목 | 설명 | 영향 |
| --- | --- | --- |
| 버전 관리 | 버전/롤백 지점 수동 관리 | 롤백·추적 비용 증가 |
| 배포 범위 | 변경 테스트 및 검증 증가 | 장애 리스크 증가 |
| 휴먼 의존 | 결정·검증 수동 수행 | 휴먼 에러 증가 |


<br>


1. **버전 관리의 어려움**
    - 배포 버전 및 롤백 지점을 수동으로 관리해야하기 때문에 변경 추적이 어렵다.
    - 여러 변경을 동시에 배포하기 때문에 버전 선택 과정에서 혼선이 발생한다.
    
    → 롤백/재배포의 리스크와 의사 결정 비용이 증가

<br>

2. **배포 범위 증가**
    - 변경 범위가 넒어 테스트 및 검증 부담이 증가한다.
    - 장애가 동시다발적으로 발생할 수 있어, 원인 추적이 어려워지고 롤백 부담이 커진다.
    
    → 배포 리스크 및 검증 비용의 증가

<br>

3. **휴먼 리소스 의존성**
    - 배포 버전 결정, 조율, 검증 등이 모두 수동으로 이뤄진다.
    
    → 의사소통 오류 및 휴먼 에러 발생 가능성이 높아짐.

<br>
<br> 

## CI 도입의 필요성

Caro는 2주 단위 스프린트 내에서 MVP → v1 →v2로 기능을 확장하는 방식으로 개발을 진행하고 있다.

이 과정에서 변경 사항이 많고 통합 주기가 짧아지기 때문에 병합 지연이나 테스트 누락이 발생하면 다음 스플린트로 영향이 전파된다. 

이를 방지하기 위해 **CI 도입으로 빠른 통합 및 조기 검증을 통한 배포 품질 확보가 가능한 체계**를 구축하고자 한다.

<br>

### **CI 도입의 목적**

1. **지속적인 통합**
    - 변경 단위를 작게 유지하고 검증 주기를 확보할 수 있다.
    - 기능 병합 과정에서 발생하는 충돌 및 통합 오류를 조기에 탐지할 수 있다.
    - 오류 발생 시 즉시 개발자가 인지하여 수정 리드타임을 단축할 수 있다.
    
<br>

2. **자동화된 검증**
    - 사전에 정의된 품질 기준을 자동 검증 절차로 적용하여 배포 품질을 **일관된 기준**으로 확보할 수 있다.

<br>
    
3. **재현 가능한 결과**
    - 동일한 커밋에서 동일한 빌드 및 아티팩트를 생성할 수 있는 환경을 확보하여, 배포 과정의 **재현성·추적성**을 보장한다.

<br>

### **CI 도입의 기대 효과**

<br>

| **항목** | **Before(CI 미도입)** | **After(CI 도입)** |
| --- | --- | --- |
| 변경 통합 | 큰 단위 병합 | 작은 단위 지속 통합 |
| 오류 발견 | 스프린트 후반 또는 운영 단계 | 병합 시점에서 조기 발견 |
| 검증 방식 | 수동 검증 | 자동 검증 (Test / Lint) |
| 검증 일관성 | 사람 의존 | 기준 기반 일관된 검증 |
| 재현성 | 보장되지 않음 | 동일 커밋으로 동일 아티팩트 재현 가능 |
| 롤백/추적 | 어려움 | 빌드/버전 추적 가능 |
| 배포 방식 | 빅뱅 배포 중심 | 점진적 배포 가능 |

<br>

**CI 도입을 통해 빌드·검증 단계가 자동화하고 변경의 일관성, 재현성, 추적 가능성이 확보한다. 또한, 서비스의 배포 안정성과 운영 효율성을 향상시키고자 한다.**


<br>
<br>

---

<br>

# 2. CI 도구/ 플랫폼 선택

## 기술 스택 및 코드 베이스

| 직무 | 기술 스택 | 코드 베이스 | 레포지토리 |
| --- | --- | --- | --- |
| FE | Next.js | JavaScript 기반 | [**18-team-18TEAM-fe**](https://github.com/100-hours-a-week/18-team-18TEAM-fe) |
| BE | Spring boot | Java / Gradle 기반 | [**18-team-18TEAM-be**](https://github.com/100-hours-a-week/18-team-18TEAM-be) |
| AI | Fastapi | Python 기반 | [**18-team-18TEAM-ai**](https://github.com/100-hours-a-week/18-team-18TEAM-ai) |

<br>
<br>

## SCM 선택: Github

소스 코드 저장소로 **GitHub**을 선택하였다. 

이미 Organization 환경에서 칸반 보드, 위키, 이슈 관리 등을 GitHub으로 운영하고 있어, GitHub을 선택하는 것이 가장 합리적이라고 판단하였다.

<br>
<br>

## 멀티 레포지토리 구조

서비스는 **FE**, **BE**, **AI**로 구성되어 있으며, 독립적인 기술 스택, 빌드 방식, 테스트 방법, 의존성 환경을 갖는다. 

그렇기 때문에, 단일 저장소인 **모노 레포지토리 구조**보다 저장소를 분리하는 **멀티 레포지토리 구조**가 더 적합하다고 판단하였다.

<br>

### **멀티 레포지토리 선택의 장점**

1. **빌드/배포의 독립성** 
    
    서비스는 FE/BE/AI가 각각 다른 빌드 방식과 배포 경로를 사용한다.
    
    따라서 변경된 구성 요소만 선택적으로 CI/CD를 수행하여, **배포 속도와 운영 효율성을 높일 수 있다.**

<br>

2. **변경 영향 범위 최소화**

   한 구성 요소의 변경만 해당 구성 요소에 영향을 미치므로, 다른 구성 요소에 대한 불필요한 검증이 발생하지 않는다.

<br>
<br>

## CI 도구 선정: Github Actions

### **CI 도구 선정 기준**

| 우선 순위 | 기준 | 내용 |
| --- | --- | --- |
| 1 | 비용 | 유료 도구 제외 |
| 2 | 필수 요건 및 환경 통합성 | GitHub 연동, Node + JVM + Python 멀티 환경 지원, Runner/Agent 지원 |
| 3 | AWS 연동 | AWS 기반 배포 고려 (AWS 선택 이유: ) |
| 4 | 운영 난이도  | Pipeline 구성의 용이성, 레퍼런스의 다양성 |
| 5 | 유틸 도구의 연동성 | Discord(알림) |

<br>

1. **비용, 필수 요건 및 환경 충족 여부**

   충족한 도구는 **GitHub Actions, Jenkins, GoCD, Tekton, Drone CI** 5개였다.

<br>

2. **AWS와의 연동**
    
    GoCD·Tekton·Drone CI는 AWS 공식 연동이 없어 **운영 비용 증가** 및 **추적성/호환성 저하**가 예상되어 제외하였다.
    
    : **GitHub Actions, Jenkins, ~~GoCD, Tekton, Drone CI~~** 

<br>
    
3. **Pipeline 구성의 용이성 및 레퍼런스의 다양성**

   : **GitHub Actions, ~~Jenkins, GoCD, Tekton, Drone CI~~** 
    
    Jenkins는 높은 커스터마이징 능력과 온프레미스 환경 적합성 때문에 대규모 서비스나 복잡한 CI/CD 자동화, 혹은 보안 규제로 인해 자체 인프라를 운영하는 조직에서 강점을 가진다. 
    
    그러나 높은 초기 구축 비용과 운영 복잡성을 유발하기 때문에, 현재 규모에서는 필요하지 않다고 판단하였다.
    
    반면 GitHub Actions는 SaaS 기반으로 Runner 운영 부담이 없고, YAML 기반 Workflow로 구성할 수 있어 설정 및 유지 비용이 낮고 레퍼런스도 풍부하다.
    
<br>

4. **유틸 도구의 연동성**

   현재 협업 도구로 Discord를 사용하고 있다. 

   GitHub Actions, Jenkins 모두 Discord와 연동은 가능하지만, Jenkins는 별도의 스크립트 또는 플러그인 설정이 필요해 운영 비용이 더 컸다. 

   <br>

   이러한 이유로 본 프로젝트는 **설정·운영 비용이 낮고 환경 통합성이 높은 GitHub Actions를 CI 도구로 선택하였다.**

<br>
<br>

## 브랜치 전략

**Git Flow** 선택 (선정 기준: )

```yaml
feature/*   ───→   dev(dev) ─────→    main(prod)
                             ↑            │
                             └── hotfix ──┘
```

<br>

| branch 명 | 용도 | 내용  |
| --- | --- | --- |
| main | - 운영 배포 브랜치 <br> - prod 환경 배포 기준 브랜치 | 운영 환경의 배포 이력을 보존 |
| dev | - 통합 개발/검증 브랜치 <br> - dev 환경 배포 기준 브랜치 | - 개발 환경의 배포 이력을 보존 <br> - 여러 feature 브랜치를 통합하며 테스트 및 검증 수행 |
| feature/ | 기능 개발 브랜치 | 기능·이슈 단위로 분리하여 개발하며, 완료 후 dev 브랜치로 병합 |
| hotfix | 긴급 수정 브랜치 | - 운영 환경(main)에서 발생한 장애나 치명적인 버그를 신속히 수정 <br> - 장애 원인과 수정 내역을 별도의 브랜치로 관리하여 운영 이력의 추적성 확보 <br> - 이후 dev 브랜치에 동기화 |

<br>

### **브랜치 보호 규칙 설정**

- main과 dev 에 **브랜치 보호 규칙**을 설정한다.
- 이를 통해 직접적인 push를 금지하고, 병합 이전에 CI를 통한 빌드/테스트/정적 분석 검증을 거치도록 하여 배포 대상 브랜치의 안정성과 무결성을 보장한다.

<br>
<br>

## CI 트리거

CI 트리거는 **병합 전 통합 검증**과 **병합 후 배포 준비**를 분리하는 방식으로 설계하였다. 

이를 통해 배포 브랜치의 **무결성을 보장**하고, 검증 비용을 최적화하며, 배포 파이프라인의 책임을 명확히 분리할 수 있었다.

<br>

또한 현재 개발 규모는 라벨(label) 기반 배포 트리거나 승인 절차가 오히려 절차적 복잡도를 높여 개발 속도를 저하시킨다고 판단하여 도입하지 않았다.

<br>

PR 단계에서는 병합을 중심으로 통합 가능성을 검증하고, Push 단계에서는 배포를 위한 빌드 및 아티팩트 생성을 수행함으로써 중복 검증을 방지하고 배포 단계의 부담을 줄였다.

<br>

```yaml
[feature/*] 
     │ PR
     ▼
[CI: 빌드/테스트/정적분석]
     │ merge
     ▼
[dev/main] 
     │ push
     ▼
[CI: 빌드 + 아티팩트 생성 + 배포]
```

<br>
<br>

---

<br>

# 3. CI 파이프라인

## CI 파이프라인 다이어그램
<img width="1202" height="1412" alt="caro 다이어그램-CI 파이프라인 drawio" src="https://github.com/user-attachments/assets/930874b9-1b25-481c-bc34-243f4dfcdfbe" />


<br>
<br>

## 빌드 단계

### 도구
| 기술 스택 | 빌드 도구 | 빌드 결과물 |
|---|---|---|
| Next.js | pnpm | .next/ |
| Spring Boot | Gradle (bootJar) | .jar 파일 |
| FastAPI | 별도의 빌드가 필요하지 않음 | 없음 |

<br>

1. **pnpm 선택**
    1. 의존성 관리 방식
        - npm/yarn은 hoisting 기반의 평탄화된 node_modules 구조를 사용하여 Phantom Dependencies 문제가 발생할 수 있다.
        - pnpm은 CAS (Content-addressable storage) 기반으로 패키지를 저장하고 symlink로 연결하는 구조를 사용하여 패키지 충돌 및 의존성 누락 문제를 줄인다.
        
    <br>

    2. 성능
        - pnpm은 설치 속도 및 디스크 사용량 더 우수하다.
            
<img width="670" height="515" alt="스크린샷 2026-01-11 오후 6 32 11" src="https://github.com/user-attachments/assets/bf89a804-baa2-4634-af70-59b1556ce0eb" />

출처: [Benchmarks of JavaScript Package Managers | pnpm](https://pnpm.io/benchmarks) <br> <br> 
  


    3. Next.js와의 적합성
        - Next.js 팀에서도 pnpm을 공식적으로 지원하고 있다.

<br>

2. **gradle 선택** 
    1. **표현력 및 유지보수성**
        - Maven은 XML 기반 설정으로 구조적 안정성이 높으나 설정 파일이 길어지고 유연성이 낮다.
        - Gradle은 Groovy/Kotlin DSL 기반으로 조건문·변수 선언·재사용 등이 용이하여 유지보수성이 높다.
    
    <br>

    2. **빌드 성능**
        - Maven은 빌드 시 전체 프로젝트를 다시 빌드하는 경우가 많다.
        - Gradle은 **증분 빌드** 및 **빌드 캐시**, **데몬 프로세스**를 통해 변경된 파일만 재빌드하거나 실행 환경을 재사용할 수 있다.
    
    <br>

    3. **Spring Boot와의 적합성**
        - Spring 공식 문서에서 Gradle을 공식적으로 지원하며 예시가 많다.

<br>

### 빌드 최적화 전략

빌드 단계의 실행 시간을 단축하고 CI 실행 비용을 줄이기 위해 다음과 같은 최적화 전략을 적용하였다.

<br>

1. **의존성 캐싱**
    
    반복 실행되는 CI 환경에서 프론트엔드(pnpm)와 백엔드(Gradle)의 의존성을 캐싱하여 설치 시간을 단축하였다.
    
    - pnpm: pnpm store 캐싱
    - Gradle: ~/.gradle/caches 및 Wrapper 캐싱

<br>

2. **PR 단계와 Push 단계로 역할 분리**
    
    
    | **단계** | **목적** | **수행 작업** |
    | --- | --- | --- |
    | PR | 통합 검증 | 빌드 · 테스트 · 정적 분석(Lint) |
    | Push(main/dev) | 배포 준비 | main에서는 정적 분석(Code smell ) · 배포용 빌드 & 아티팩트 저장 |
    
    통합 테스트 도입 시, main 의 Push 단계에서만 검증하여 비용 대비 품질 확보 효율을 최적화하는 방향으로 도입할 계획이다.

<br>

3. **중복 워크플로 취소**
    
    PR이 반복적으로 업데이트될 경우 의미 없는 이전 실행을 자동 중지하였다.


<br>   

### **PR 시 빌드**

| 트리거 | **on: pull_request** |
| --- | --- |
| 대상 | dev, main |
| 목적 | 병합 이전 단계에서 변경된 코드가 정상적으로 통합 가능한지 검증하여, dev/main 브랜치가 항상 배포 가능한 상태를 유지하도록 한다. |
| 실행 작업 | 빌드, 단위 테스트, Lint 기반 정적 분석 |
| 성공 조건 | 모든 단계를 성공해야 성공으로 간주한다. |

<br>

### **Push 시 빌드**

| 트리거 | **on: push** |
| --- | --- |
| 대상 | dev, main |
| 목적 | 실제 배포를 위한 빌드 및 아티팩트 생성 단계로, 개발/운영 환경에 반영 가능한 산출물을 생성하고 저장한다. |
| 실행 작업 | 배포용 빌드, 아티팩트 생성 및 메타 데이터를 (버전 / 커밋 SHA / 빌드 시각 / 환경) 포함하여 S3 저장  |
| 성공 조건 | 모든 단계를 성공해야 성공으로 간주한다. |

<br>
<br>

## 테스트 단계

- 현재 서비스는 짧은 기간 내 빠른 기능 개발이 이루어지므로, 서비스 안정성보다 개발 속도를 우선 시 한다. 이에 따라 통합테스트는 적용하지 않는다.

<br>

1. **MVP 시점 이전**
    - 단위 테스트(Unit Test)는 백엔드의 핵심 도메인 로직에 한정하여 적용한다.
    - 프론트엔드와 나머지 백엔드 로직은 MVP 단계 이전에는 테스트를 적용하지 않고, 테스트 커버리지를 검증하지 않는다.
    
2. **MVP 시점 이후**
    - 테스트 커버리지를 점진적으로 확보할 계획이다.
    
3. **통합 테스트 고려 상황**
    - 통합 테스트는 여러 컴포넌트 간 상호작용을 검증하기 위한 테스트이며, 실행 시간이 길고 환경 의존성이 높은 특성을 가진다.
    - 현재 서비스는 짧은 기간 내 기능 개발이 요구되므로 도입하지 않고, 이후 상호작용에서의 검증이 필요할 때 입을 고려할 예정이다.

<br>

### 테스트 도구

| 기술 스택 | 테스트 도구 |
| --- | --- |
| next.js | Jest |
| Spring | JUnit |
| FastAPI | pytest |

<br>

- 테스트 도구는 각 기술 스택에서 공식 문서 또는 생태계에서 사실상의 표준으로 활용되는 도구를 기준으로 선정하였다.
- 프론트엔드는 Jest와 Vitest 중 선택 가능하나, **성숙도와 레퍼런스 측면에서 Jest가 우위**에 있어 선정하였다.
- Spring Boot는 spring-boot-starter-test에 포함된 JUnit 5를 통해 별도 설치 비용 없이 사용 가능하며, Mockito·AssertJ 등과의 확장성이 우수하다.
- FastAPI는 함수 기반 테스트 작성 방식과 pytest-asyncio를 통한 비동기 테스트 지원 측면에서 생태계 표준인 pytest를 선정하였다.

<br>

### 테스트 커버리지

- **MVP 이전**
    - 커버리지 목표 수치는 명시하지 않지만, **백엔드 핵심 도메인 로직** 중심으로 커버리지를 수집만 한다.
- **MVP 이후**
    - 측정된 리포트를 기반으로 모듈별 최소 커버리지 기준을 설정하고, PR 단계에서 서서히 기준을 적용하고자한다.

<br>

| 기술 스택 | 테스트 커버리지 측정 도구 | 작성 |
| --- | --- | --- |
| Next.js | Jest 내장 도구 | app/ , components/, hooks/ 등 업무 로직이 있는 영역 |
| Spring Boot | JaCoCo | 비즈니스 로직이 들어있는 Service 계층 |
| FastAPI | pytest + pytest-cov | app/ 내 비즈니스 로직이 있는 영역 |

<br>
<br>

## 정적 분석 단계

- 정적 분석은 검증 범위에 따라 Lint와 Code Smell 두 단계로 구성하였다.
- Lint는 코드를 실행하지 않고 문법·규칙 위반 등을 빠르게 검출하며, 테스트 코드 작성이 필요 없고 실행 비용도 낮아 스프린트 기반 개발 과정에서도 부담 없이 적용 가능하다.
- 이를 통해 기능 개발 중에도 품질 저하를 조기에 방지할 수 있다.

- 반면 Code Smell 분석은 전체 코드 기준의 구조적 품질 분석을 수행하기 때문에 실행 비용이 높아, Main 브랜치 Push 단계에서만 수행하도록 정책을 분리하였다.

<br>

| **구분** | **목적** | **실행 비용** | **적합 시점** |
| --- | --- | --- | --- |
| Lint | 스타일/규칙 | 매우 낮음 | PR |
| Code Smell | 품질 | 높음 | main push |

<br>

### **Lint 도구 선택: ESLint + Prettier**

ESLint는 포매터 기능이 제한적이기 때문에, JavaScript 코드 Formatting 영역의 표준인 Prettier와 함께 사용하는 조합을 선택하였다.

<br>

| **대표 도구** | **영역** | **설명** |
| --- | --- | --- |
| **ESLint** | **Code Quality (정적 분석)** | 오류·버그·규칙·컨벤션 검증 |
| **Prettier** | **Code Formatting (형식/스타일)** | 들여쓰기·줄바꿈·세미콜론 등 자동 정렬 |

<br>

Quality + Formatting 조합 후보는 ESLint + Prettier, Biome, Rome이었으며, Next.js에서 ESLint를 기본 제공·권고하고 있고 플러그인 생태계가 성숙한 점을 고려하여 ESLint + Prettier를 채택하였다.

<br>

### **Code smell 도구 선택: SonarCloud**

1. **전체 서비스 레벨의 Code Smell과 Maintainability 가 가능한 Code smell 도구**
    
    : DeepScan, SonarQube, SonarCloud, CodeClimate
    
<br>

2. **멀티 언어와 스택을 지원** 
    
    : ~~DeepScan~~, SonarQube, SonarCloud, ~~CodeClimate~~
    
<br>

3. **초기 도입 및 운영의 난이도**
    
    모든 레포지토리가 public으로 관리된다는 점에서 모두 비용이 발생하지 않다. 그렇기 때문에, GitHub Actions와의 연동성이 좋고 운영/관리의 부담이 더 적은 SonarCloud를 선택하였다.  
    
<br>
<br>

## 산출물 저장 단계

CI Push 단계 성공 시, 배포를 위한 빌드 산출물을 메타데이터 ( 버전, 커밋 SHA, 빌드 시각, 환경 등)과 함께 저장하여, 추적성과 재현성을 확보한다. 또한, CD 단계에서 이 아티팩트를 기반으로 배포를 수행한다.

<br>

### 산출물 저장 도구

**선정 기준**

- FE/BE/AI 각각의 빌드 결과물을 모두 수용 가능하고, 환경 분리가 가능할 것
- 롤백 및 재현성을 보장할 수 있도록 장기 보관이 가능할 것
- CD 및 운영 환경과 연동 가능할 것
- 권한 제어가 가능할 것

<br>

CI Push 단계의 배포 아티팩트를 저장하기 위해 GitHub Actions의 Artifact와 Registry를 비교한 결과, 배포 가능한 결과물 보관 목적에는 Registry가 더 적합하다고 판단하였다. 

<br>

이후 서비스가 AWS 기반으로 운영됨에 따라 Github Registry와 AWS S3를 비교하여 선정하였다.

<br>

| **항목** | **GitHub Registry** | **AWS S3** |
| --- | --- | --- |
| 저장 대상 유형 | npm / Maven / NuGet / PyPI / RubyGems / Docker / Container Registry | 비정형 파일 포함 범용 저장 |
| 환경 분리(dev/prod) | 비표준 | Prefix 기반 표준적 분리 |
| CD/운영 연동 | GitHub 중심 | AWS/Lambda/SageMaker 등 연동 자연스러움 |
| 접근 제어 | OAuth/PAT | IAM 기반 세분화 |
| 롤백/재현성 | 가능 | 가능 |

<br>

현재 서비스는 pnpm, gradle을 기반의 빌드 산출물으로 AWS S3가 더 적합하다.

<br>
<br>

## 스크립트

**파일 구조**

```yaml
.github/
  workflows/
    dev-pr-ci.yml
    dev-push-ci.yml
    main-pr-ci.yml
    main-push-ci.yml
```

<br>

### 프론트엔드

- **Dev PR 스크립트: dev-pr-ci.yml**
    
    ```yaml
    name: CI - Dev PR (FE)
    
    on:
      pull_request:
        branches: [ "dev" ]
    
    concurrency:
      group: fe-dev-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-FE"
      APP_STAGE: "dev"
      NODE_ENV: "test"
    
    jobs:
      build-test-lint:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Node.js
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "pnpm"      
    
          - name: Install pnpm
            run: npm install -g pnpm
    
          - name: Install dependencies
            run: pnpm install
    
          - name: Lint
            run: pnpm lint
    
          - name: Test
            run: pnpm test -- --watch=false
    
          - name: Build
            run: pnpm build
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ FE Dev PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Dev Push 스크립트: dev-push-ci.yml**
    
    ```yaml
    name: CI - Dev Push (FE)
    
    on:
      push:
        branches: [ "dev" ]
    
    jobs:
      build-and-upload-artifact:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "Caro-FE"
          APP_STAGE: "dev"
          NODE_ENV: "development"
          ARTIFACT_NAME: fe-dev-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Node.js
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "pnpm"   
    
          - name: Install pnpm
            run: npm install -g pnpm
    
          - name: Install dependencies
            run: pnpm install
    
          - name: Build (Next.js)
            run: pnpm build
    
          - name: Prepare build artifact
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp -r .next build-output/.next
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (dev)
            run: |
              META_PREFIX="fe/dev/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=dev,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ FE Dev Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Main PR 스크립트: main-pr-ci.yml**
    
    ```yaml
    name: CI - Main PR (FE)
    
    on:
      pull_request:
        branches: [ "main" ]
    
    concurrency:
      group: fe-main-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-FE"
      APP_STAGE: "prod"
      NODE_ENV: "test"
    
    jobs:
      build-test-lint:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Node.js
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "pnpm"    
    
          - name: Install pnpm
            run: npm install -g pnpm
    
          - name: Install dependencies
            run: pnpm install
    
          - name: Lint
            run: pnpm lint
    
          - name: Test
            run: pnpm test -- --watch=false
    
          - name: Build
            run: pnpm build
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ FE Main PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Main Push 스크립트: main-push-ci.yml**
    
    ```yaml
    name: CI - Main Push (FE)
    
    on:
      push:
        branches: [ "main" ]
    
    jobs:
      build-smell-and-upload:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "Caro-FE"
          APP_STAGE: "prod"
          NODE_ENV: "production"
          ARTIFACT_NAME: fe-prod-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
          SONAR_PROJECT_KEY: ${{ secrets.SONAR_PROJECT_KEY }}
          SONAR_ORGANIZATION: ${{ secrets.SONAR_ORGANIZATION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Node.js
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "pnpm"          # pnpm 의존성 캐싱
    
          - name: Install pnpm
            run: npm install -g pnpm
    
          - name: Install dependencies
            run: pnpm install
    
          - name: Build (Next.js)
            run: pnpm build
    
          - name: SonarCloud Scan
            uses: SonarSource/sonarcloud-github-action@v2
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}   
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}     
            with:
              projectKey: ${{ env.SONAR_PROJECT_KEY }}
              organization: ${{ env.SONAR_ORGANIZATION }}
    
          - name: Prepare build artifact
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp -r .next build-output/.next
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (prod)
            run: |
              META_PREFIX="fe/prod/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=main,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ FE Main Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```

<br>

### 백엔드

- **Dev PR 스크립트: dev-pr-ci.yml**
    
    ```yaml
    name: CI - Dev PR (BE)
    
    on:
      pull_request:
        branches: [ "dev" ]
    
    concurrency:
      group: be-dev-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-BE"
      APP_STAGE: "dev"
      NODE_ENV: "test"
    
    jobs:
      build-and-test:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up JDK 17
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "17"
              cache: "gradle"      
                
          - name: Grant execute permission for Gradle wrapper
            run: chmod +x gradlew
    
          - name: Run tests
            run: ./gradlew test
    
          - name: Build (bootJar)
            run: ./gradlew bootJar
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ BE Dev PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Dev Push 스크립트: dev-push-ci.yml**
    
    ```yaml
    name: CI - Dev Push (BE)
    
    on:
      push:
        branches: [ "dev" ]
    
    jobs:
      build-and-upload-artifact:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "Caro-BE"
          APP_STAGE: "dev"
    		  NODE_ENV: "development"
          ARTIFACT_NAME: be-dev-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up JDK 17
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "17"
              cache: "gradle"       
              
          - name: Grant execute permission for Gradle wrapper
            run: chmod +x gradlew
    
          - name: Build (bootJar)
            run: ./gradlew clean bootJar
    
          - name: Prepare build artifact (jar)
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp build/libs/*.jar build-output/
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (dev)
            run: |
              META_PREFIX="be/dev/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=dev,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ BE Dev Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Main PR 스크립트: main-pr-ci.yml**
    
    ```yaml
    name: CI - Main PR (BE)
    
    on:
      pull_request:
        branches: [ "main" ]
    
    concurrency:
      group: be-main-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-BE"
      APP_STAGE: "prod"
      NODE_ENV: "test"
    
    jobs:
      build-and-test:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up JDK 17
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "17"
              cache: "gradle"
    
          - name: Grant execute permission for Gradle wrapper
            run: chmod +x gradlew
    
          - name: Run tests
            run: ./gradlew test
    
          - name: Build (bootJar)
            run: ./gradlew bootJar
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ BE Main PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>

- **Main Push 스크립트: main-push-ci.yml**
    
    ```yaml
    name: CI - Main Push (BE)
    
    on:
      push:
        branches: [ "main" ]
    
    jobs:
      build-smell-and-upload:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "18TEAM-BE"
          APP_STAGE: "prod"
    		  NODE_ENV: "production"
          ARTIFACT_NAME: be-prod-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
          SONAR_PROJECT_KEY: ${{ secrets.SONAR_PROJECT_KEY }}
          SONAR_ORGANIZATION: ${{ secrets.SONAR_ORGANIZATION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up JDK 17
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "17"
              cache: "gradle"
    
          - name: Grant execute permission for Gradle wrapper
            run: chmod +x gradlew
    
          - name: Run tests
            run: ./gradlew test
    
          - name: Build (bootJar)
            run: ./gradlew bootJar
    
          # 🔍 Code Smell / 품질 분석 (SonarCloud)
          - name: SonarCloud Scan
            uses: SonarSource/sonarcloud-github-action@v2
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}     # GitHub → Sonar 연동용
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}       # SonarCloud 토큰
            with:
              projectKey: ${{ env.SONAR_PROJECT_KEY }}
              organization: ${{ env.SONAR_ORGANIZATION }}
    
          - name: Prepare build artifact (jar)
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp build/libs/*.jar build-output/
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (prod)
            run: |
              META_PREFIX="be/prod/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=main,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ BE Main Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```

<br>   

### FastAPI

- **Dev PR 스크립트: dev-pr-ci.yml**
    
    ```yaml
    name: CI - Dev PR (AI)
    
    on:
      pull_request:
        branches: [ "dev" ]
    
    concurrency:
      group: ai-dev-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-AI"
      APP_STAGE: "dev"
      NODE_ENV: "test"
    
    jobs:
      test:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Python
            uses: actions/setup-python@v4
            with:
              python-version: "3.11"
              cache: "pip"               
              cache-dependency-path: "requirements.txt"
    
          - name: Install dependencies
            run: pip install -r requirements.txt
    
          - name: Run pytest
            run: pytest
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ AI Dev PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```

<br>   

- **Dev Push 스크립트: dev-push-ci.yml**
    
    ```yaml
    name: CI - Dev Push (AI)
    
    on:
      push:
        branches: [ "dev" ]
    
    jobs:
      package-and-upload:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "18TEAM-AI"
          APP_STAGE: "dev"
          NODE_ENV: "development"
          ARTIFACT_NAME: ai-dev-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Python
            uses: actions/setup-python@v4
            with:
              python-version: "3.11"
              cache: "pip"
              cache-dependency-path: "requirements.txt"
    
          - name: Install dependencies
            run: pip install -r requirements.txt
    
          - name: Prepare build artifact (source bundle)
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp -r app build-output/app || echo "no app/ dir, adjust if needed"
              cp requirements.txt build-output/ || echo "no requirements.txt, adjust if needed"
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (dev)
            run: |
              META_PREFIX="ai/dev/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=dev,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ AI Dev Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```

<br>   

- **Main PR 스크립트: main-pr-ci.yml**
    
    ```yaml
    name: CI - Main PR (AI)
    
    on:
      pull_request:
        branches: [ "main" ]
    
    concurrency:
      group: ai-main-pr-${{ github.head_ref || github.ref }}
      cancel-in-progress: true
    
    env:
      APP_NAME: "Caro-AI"
      APP_STAGE: "prod"
    	NODE_ENV: "test"
    	
    jobs:
      test:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Python
            uses: actions/setup-python@v4
            with:
              python-version: "3.11"
              cache: "pip"
              cache-dependency-path: "requirements.txt"
    
          - name: Install dependencies
            run: pip install -r requirements.txt
    
          - name: Run pytest
            run: pytest
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ AI Main PR CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.head_ref || github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```

<br>    

- **Main Push 스크립트: main-push-ci.yml**
    
    ```yaml
    name: CI - Main Push (AI)
    
    on:
      push:
        branches: [ "main" ]
    
    jobs:
      test-smell-and-upload:
        runs-on: ubuntu-latest
    
        env:
          APP_NAME: "Caro-AI"
          APP_STAGE: "prod"
          NODE_ENV: "production"
          ARTIFACT_NAME: ai-prod-${{ github.sha }}
          S3_BUCKET: ${{ secrets.S3_BUCKET_ARTIFACTS }}
          AWS_REGION: ${{ secrets.AWS_REGION }}
          SONAR_PROJECT_KEY: ${{ secrets.SONAR_PROJECT_KEY }}
          SONAR_ORGANIZATION: ${{ secrets.SONAR_ORGANIZATION }}
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Python
            uses: actions/setup-python@v4
            with:
              python-version: "3.11"
              cache: "pip"
              cache-dependency-path: "requirements.txt"
    
          - name: Install dependencies
            run: pip install -r requirements.txt
    
          - name: Run pytest
            run: pytest
    
          - name: SonarCloud Scan
            uses: SonarSource/sonarcloud-github-action@v2
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
            with:
              projectKey: ${{ env.SONAR_PROJECT_KEY }}
              organization: ${{ env.SONAR_ORGANIZATION }}
    
          - name: Prepare build artifact (source bundle)
            run: |
              rm -rf build-output
              mkdir -p build-output
              cp -r app build-output/app || echo "no app/ dir, adjust if needed"
              cp requirements.txt build-output/ || echo "no requirements.txt, adjust if needed"
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ${{ env.AWS_REGION }}
    
          - name: Upload artifact to S3 (prod)
            run: |
              META_PREFIX="ai/prod/${{ github.sha }}"
              aws s3 sync build-output/ "s3://${S3_BUCKET}/${META_PREFIX}/" \
                --metadata commit_sha=${{ github.sha }},branch=main,env=${APP_STAGE},build_time=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
          - name: Notify Discord on failure
            if: failure()
            env:
              DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
            run: |
              MESSAGE="❌ AI Main Push CI 실패
    Repo: \`${{ github.repository }}\`
    Branch: \`${{ github.ref_name }}\`
    Workflow: \`${{ github.workflow }}\`
    Job: \`${{ github.job }}\`
    Author: \`${{ github.actor }}\`
    Stage: \`${APP_STAGE}\`
    링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    
              JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')
    
              curl -X POST \
                -H "Content-Type: application/json" \
                -d "$JSON_MESSAGE" \
                "$DISCORD_WEBHOOK_URL"
    ```
    
<br>
<br>

---

<br>

# 4. CI 결과

## 빌드 성공

### 추적이 가능한 배포 버전 누적

- dev/main Push 단계에서 빌드한 뒤 S3에 아티팩트를 저장한다.
- 저장 시 메타데이터를 함께 기록하여, 이후 특정 커밋 기반의 재배포·롤백이 가능하게 하고 배포 출처를 명확히 추적할 수 있도록 했다.

<br>

### 품질 검증

- PR에서 빌드 + 테스트 + Lint를 수행하여 병합 이전에 오류를 조기에 차단한다.
- Main Push 단계에서는 SonarCloud 기반의 Code Smell 분석을 추가하여, 구조적 품질과 유지보수성을 확보하였다.

<br>
<br>

## 빌드 실패

### 실패 알림

- CI 과정에서 실패할 경우, 시스템은 즉시 Discord Webhook으로 알림을 전송하도록 구성하였다.
- 알림에는 다음 정보가 포함되어 있어 문제 지점을 명확히 파악할 수 있다.
    
    > 실패한 단계, 브랜치 및 커밋 SHA, 실행자, 실행 링크
    > 
- 문제 감지부터 대응까지의 리드타임이 단축되었으며, 팀 단위의 피드백 루프가 형성되었다.

<br>

### 실패 원인 기록 및 누적

- CI 실패가 해결된 이후에는 원인과 해결 방법을 GitHub Wiki의 Troubleshooting 항목에 기록하여 지식 자산으로 축적하였다.
- 이러한 방식은 동일한 문제가 재발했을 때 대응 시간을 감소시킬 수 있다.