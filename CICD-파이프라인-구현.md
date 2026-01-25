**바로가기**  
- [Frontend CI/CD](FE-CI-CD-파이프라인)
- [Backend CI/CD](Backend-CI-CD-(CodeDeploy))
- [AI CI/CD](AI-CI-CD-(CodeDeploy))

# 1. CI/CD 도입 배경

## 1.1.  **서비스 특성상 롤백/검증/안정성이 중요한 이유**

- 우리가 제공하는 서비스는 AI 기반 명함 생성 및 분석 서비스로, 사용자에게 반환되는 응답의 안정성과 지연 여부가 곧 신뢰도와 서비스 품질로 직결됨
- 배포 실패는 다음 흐름으로 이어질 수 있음
    - 배포 실패 → 응답 지연/오류 → 사용자 경험 악화 → 서비스 신뢰도 훼손
- 운영 환경에서의 발생하는 요구 사항
    - 즉각적인 롤백 가능, 무중단 배포, 운영 상태 명확한 확인, 검증 가능한 배포 과정

## 1.2. 기존 nohup 기반 운영에서 드러난 한계

1. **상태 확인 비표준**
    - PID/포트 기반으로 확인하며 `systemctl status` 같은 통합 관찰 지점 부재
2. **로그 관리 수동화**
    - 로그 파일 경로가 서비스별로 분산되고 보존 정책도 수동
3. **배포 성공 여부 판정의 수동성**
    - “재시작 성공”이 곧 “정상 서비스 제공”을 의미하지 않음

> 초기 개발 단계에서는 허용 가능했으나, 운영 단계에서는 장애 대응·원인 분석·재현이 어려워 신뢰성과 운영 효율을 저해
> 

## **1.3.  기능 개발 속도 & 브랜치 병합 관리 요구**

- 기능이 빠르게 증가하는 시점에서 다수의 PR·병합·충돌·릴리즈 단위 조정을 수동으로 처리하는 것은 비효율적이며 오류 위험이 큼
- CI/CD 도입 시
    - 병합 시점을 기준으로 semantic versioning 및 릴리즈 단위 관리 가능
- 빠른 개발 사이클 + 운영 안정성을 동시에 충족하며 “배포가 개발의 병목이 되지 않도록” 구성 가능

## **1.4. 운영 난이도는 낮추고, 인프라 안정성 수준은 높일 수 있도록 설계**

- 서비스 특성상 **운영 안정성은 높여야 하나**, 운영자가 직접 다루는 난이도는 낮출 필요가 있음
- 이를 위해 목표는 다음과 같음:
    - 운영 단계의 수동 개입 최소화 → 배포/검증/롤백 자동화 → 인프라 레벨에서 안정성 강화
- 이후 확장(예: Multi-AZ, 고가용성 구성 등)을 고려하면, 배포는 단순할수록 운영 효율이 높음

| **기능** | **기술 요소** |
| --- | --- |
| 상태 관리 표준화 | systemd (로그·실행·상태) |
| 자동 검증/롤백 | CodeDeploy (hook + rollback) |
| 릴리즈 단위 관리 | S3 artifact + versioning |
| 환경 재사용 | runtime env 주입 방식 |
| 릴리즈 추적성 | semantic versioning |

## **1.5. CI/CD 도입에 따른 개선 방향**

- **로그 표준화**
    - systemd 기반 운영으로 journalctl 중심 조회 일원화
- **검증 자동화**
    - CodeDeploy의 ApplicationStop/Start/ValidateService hook에서 헬스체크를 필수 단계로 강제
- **헬스체크 역할 분리**
    - Liveness(프로세스 생존) / Readiness(트래픽 수용 가능) 분리
- **배포 실패 시 안전장치 확보**
    - 실패 시 자동 롤백 또는 직전 릴리즈 복구가 가능하도록 release 단위 아티팩트 관리
- **환경 분리 및 재사용**
    - 동일 artifact로 dev/stage/prod를 운용하고 환경은 runtime 주입

---

# 2. CI/CD 개요

## 2.1 **멀티 레포지토리 기반 CI/CD 및 버저닝**

> FE/BE/AI는 멀티 레포지토리 구조에 따라 **레포 단위로 독립 배포하며**, 각 레포는 자체적인 semantic versioning 버전을 유지
> 

## 2.2  **dev/main의 독립적 빌드**

| **환경** | **목적** | **책임** |
| --- | --- | --- |
| dev | 개발자 통합 및 빠른 피드백 | 기능 검증 및 충돌 해결 |
| main/prod | 사용자에게 서비스 제공 | 운영 안정성 확보 |
- dev는 개발 통합 환경이고, main은 실제 운영 환경이므로 두 환경은 목적과 책임이 다름
- 환경의 목적이 다르면 릴리즈 단위도 분리되어야 함
- 동일한 이미지나 동일 CI 파이프라인을 사용할 경우 문제 발생 가능
    - dev에 포함된 테스트 기능 또는 미완성 기능이 prod에 노출될 위험
    - 운영 환경 안정성 확보 실패
- 즉, 환경의 목적이 다르면 릴리즈 단위도 분리함
- 운영 환경은 더 높은 수준의 안정성을 요구하므로 main에서 한 번 더 검증하는 구조로 설계

---

# 3. 공통 CI/CD 파이프라인 구성 요소

## 3.1 브랜치 전략 및 배포 환경

- 각 레포는 develop → dev, main → prod 환경으로 이어지는 공통 파이프라인을 사용
- 안정적인 롤백을 위해 Artifact는 공통 레지스트리에서 버전 단위로 관리

```yaml
develop ──→ dev ──→ (검증 후 main으로 PR 및 merge) ──→ main ──→ prod
						│                                        │
						artifact                                 artifact
						(S3)                                     (S3 Release)
```

## 3.2 Github Actions 선택

[선정 이유](https://github.com/100-hours-a-week/18-team-18TEAM-cloud/wiki/2%EB%8B%A8%EA%B3%84-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#ci-%EB%8F%84%EA%B5%AC-%EC%84%A0%EC%A0%95-github-actions)

## **3.3 단일 아티팩트 저장소 (S3)**

| **폴더** | **용도** |
| --- | --- |
| premerge/ | PR 검증 산출물 (commit 단위) |
| releases/ | 운영/배포 기준 Artifact (version 단위) |
| codedeploy/ | CodeDeploy bundle(zip) |

## **3.4 배포 오케스트레이션 (CodeDeploy)**

- 배포 성공 여부를 “검증 가능한 상태”로 처리할 수 있음
    - ApplicationStop → ApplicationStart → ValidateService

## **3.5 프로세스 실행 안정화(systemd)**

- systemd는 다음 문제를 해결:
    - nohup 운영의 상태 모니터링 부재
    - 재시작/로그/상태 확인 비표준화 문제
- systemd 도입 효과:
    - Restart, Status, Logs 표준화
    - journalctl로 로그 통합
    - 서비스 단위 restart 제어
    - Deploy 시 override 파일만 교체하여 실행 대상 변경

## **3.6 실패 시 알림 정책**

- CI/CD 실패 시 Discord 알림
- 레포지토리 단위 채널로 전송하여 원인 파악 용이

## 3.7 로그 및 헬스 체크

### 3.7.1 운영 방식 변화

| **항목** | **기존(빅뱅 배포)** | **CI/CD 이후** |
| --- | --- | --- |
| 로그 | 서비스별 파일 로그 | journald(systemd) 통합 |
| 배포 판정 | 수동 curl 확인 | ValidateService 자동 확인 |
| 프로세스 제어 | PID/포트 기반 | systemctl 기반 |
| 롤백 | 수동 백업 복원 | symlink 기반 자동 롤백 |
| 헬스 기준 | Liveness만 | Liveness + Readiness |

### 3.7.2. 개발 환경 (Dev)

**로그 수집**

> 목표: 디버깅/통합에 대한 빠른 확인 및 인스턴스 자원 절약
> 
- **변경 전:** 로그 파일 직접 tail 확인
- **변경 후:** 모든 로그를 stdout → journald로 수집
- **로그 레벨 운영**
    - 기본은 `INFO`
    - 장애/이슈 재현 시에만 일시적으로 `DEBUG`로 상향 후 원복
- **필수 로그 항목(권장)**
    - timestamp, log level, service(BE/AI), endpoint, latency(ms)

**헬스 체크**

| 구성 요소 | 엔드포인트 |
| --- | --- |
| Spring Boot | GET `/actuator/health` |
| FastAPI | GET `/ai/health` |
| Next.js | GET `/healthz` |
- 실패 시: 로그로 원인 분석 → 필요 시 직전 버전 롤백(자동/수동) 후 재확인

### 3.7.3. 운영 환경 (Prod)

**로그 수집**

> 목표: 장애 발생 시 요청 흐름을 추적 가능한 형태로 확보
> 
- **구성 요소 별 로그 분류**
    1. **OpenLiteSpeed 접근/에러 로그**: 외부 요청 단에서 4xx/5xx, 응답시간, 라우팅 문제 추적
    2. **Spring Boot 앱 로그(systemd/journald)**: 비즈니스 로직/예외/외부 호출(AI/Redis) 추적
    3. **FastAPI 앱 로그(systemd/journald)**: 모델 호출/처리시간/예외 추적
- 요청 흐름 추적을 위해 **X-Request-Id** 기반 추적 적용 → OLS → BE → AI 흐름이 동일 식별자로 연결
- 파일 로그가 필요한 경우 logrotate로 일 단위 보관

**헬스 체크**

**(1) Liveness**

| 구성 요소 | 엔드포인트 | 설명 |
| --- | --- | --- |
| Spring Boot | GET `/actuator/health` | JVM/Thread 상태 확인 |
| FastAPI | GET `/ai/health` | uvicorn 상태 및 라우팅 확인 |
| Next.js | GET `/healthz` | FE 프로세스 확인 |

**(2) Readiness**

| 구성 요소 | 엔드포인트 | 설명 |
| --- | --- | --- |
| Spring Boot | GET `/api/ready` | DB/Redis 등 종속성 Ready 여부 |
| FastAPI | GET `/ai/ready` | 모델 로드/초기화 완료 여부 |
| Next.js | (미사용) | 현재 시점에 API 의존이 없어 필요 없음 |
- **Liveness 실패:** 즉시 재기동/롤백 검토(서비스 중단 가능성 높음)
- **Readiness 실패:** 배포 실패 처리(ValidateService) + 롤백 우선

---

# 4. CodeDeploy 설정

## 4.1 **IAM 구성**

- CodeDeploy가 S3에서 bundle.zip 읽고 EC2에 배포하기 위해 필요함.

## 4.2 EC2에서 수행되는 Hook 구성

```yaml
appspec.yml
 ├── BeforeInstall → stop.sh
 ├── Install       → deploy-fe.sh
 ├── AfterInstall  → start.sh
 └── Validate      → validate.sh (health check)
```

---

# 5. 서비스 별 CI/CD

## 5.1. Frontend CI/CD
- [Frontend CI/CD](FE-CI-CD-파이프라인)

## 5.2 Backend CI/CD
- [Backend CI/CD](Backend-CI-CD-(CodeDeploy))

## 5.3 AI(FastAPI) CI/CD
- [AI CI/CD](AI-CI-CD-(CodeDeploy))