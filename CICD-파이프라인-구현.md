# CI/CD Overview

> **목표:** PR 기반으로 ReleaseID(버전) 단위의 “단일 산출물”을 만들고, PR Merge 시 **동일 산출물**을 승격(promote)하여 **CodeDeploy로 배포**한다.  
> **핵심:** “빌드(=CI)와 배포(=CD)를 분리”하고, CD에서는 **재빌드하지 않는다**.

---

# 1. CI/CD 도입 배경

빅뱅 배포 단계에서는 “빠른 기능 검증”을 우선했지만, 배포 횟수가 늘고 구성 요소가 분리되면서 다음 문제가 빠르게 드러났다.

1. **배포 성공/실패 판정이 수동**
   - “재기동 성공”과 “요청 처리 가능”이 동일하지 않음에도 사람이 판단해야 함
2. **로그/운영 인터페이스가 분산**
   - 서비스별 로그 파일/명령어/경로가 다르고, 상태 확인이 표준화되어 있지 않음
3. **멀티레포 환경에서 버전 불일치 위험**
   - FE/BE/AI가 각각 독립 배포되며, “어떤 버전이 운영 중인지” 추적이 어려워짐

따라서 CI/CD 단계에서는 **배포 단위를 ReleaseID로 고정**하고, **CI 산출물 그대로 CD에서 배포**하며, **CodeDeploy 훅에서 시작/종료/검증을 표준화**하는 방향으로 전환한다.

---

# 2. 우리가 선택한 배포 방식 한 줄 요약

- **Trigger:** PR 이벤트 기반 (CI: PR 생성/업데이트, CD: PR merge)
- **Artifact:** S3에 업로드(Premerge) → Merge 시 Release로 승격(copy)
- **Deploy:** CodeDeploy + hooks + systemd override
- **Safety:** Healthcheck 실패 시 직전 버전으로 자동 롤백 시도 + Discord 알림

---

# 3. 공통 규칙 (BE / AI 동일)

## 3.1. ReleaseID(버전) = PR Body에서 강제

- PR 본문에 아래 형식을 포함해야 함

```
Release: v0.2.6
```

- **이유**
  - “배포 가능한 단위”를 PR에 명시하여 사람/도구 모두가 동일한 식별자(ReleaseID)로 추적 가능
  - 운영 환경에서 “현재 배포된 버전”과 “배포 이력”을 명확히 남김

---

## 3.2. S3 Key 규칙: premerge → releases 승격

- 공통 prefix: `artifacts/<stage>/...`

- **Premerge(검증 산출물)**
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/...`

- **Release(배포 산출물)**
  - `artifacts/<stage>/releases/<ReleaseID>/...`

- **이유**
  - CI에서 만든 결과를 CD에서 **그대로** 배포(재빌드/불일치 방지)
  - “Merge 되지 않은 PR 산출물”과 “실제 배포된 산출물”을 분리해 추적/감사/롤백이 쉬움

---

## 3.3. 배포 단위와 운영 단위 분리

- **CI:** 빌드/패키징/산출물 업로드
- **CD:** 산출물 승격 + CodeDeploy로 배포 트리거
- **EC2:** hooks 실행 + systemd로 프로세스 관리

> 빅뱅 배포에서 뒤섞여 있던 “배포 수행”과 “운영 제어”를 분리하여, 자동화 품질과 운영 안정성을 확보한다.

---

## 4. 전체 플로우(공통)

```mermaid
flowchart TD
  PR["PR 생성 또는 업데이트"] --> CI["CI: Build and Package"]
  CI --> S3P["S3 업로드: premerge (stage, release, sha)"]

  PRM["PR Merge (closed and merged)"] --> CD["CD: Promote and Deploy"]
  S3P --> CD

  CD --> S3R["S3 승격: releases (stage, release) copy"]
  CD --> PRESIGN["Presigned URL 생성"]
  CD --> BUNDLE["CodeDeploy bundle 생성 (appspec, hooks, deploy)"]
  BUNDLE --> S3B["S3 업로드: codedeploy bundle zip"]

  S3B --> CODEDEPLOY["CodeDeploy Deployment"]
  CODEDEPLOY --> EC2["EC2 hooks 실행"]

  EC2 --> OVERRIDE["systemd override 갱신"]
  OVERRIDE --> RESTART["서비스 재시작"]
  RESTART --> HEALTH["헬스체크"]

  HEALTH -->|"fail"| ROLLBACK["이전 버전 롤백"]
  HEALTH -->|"ok"| DONE["배포 성공"]
```

---

# 5. 구성 요소(요약)

## 5.1. GitHub Actions
- CI: PR 단위로 산출물 생성 + S3 업로드
- CD: PR merge 시 산출물 승격 + CodeDeploy 배포 실행

## 5.2. S3 (단일 아티팩트 저장소)
- `premerge`: PR 검증 산출물(커밋/PR 기반)
- `releases`: 실제 배포된 산출물(ReleaseID 기반)
- `codedeploy/*`: CodeDeploy bundle(zip)

## 5.3. CodeDeploy (배포 오케스트레이션)
- lifecycle hook으로 배포 단계 분리
  - ApplicationStop → ApplicationStart → ValidateService

## 5.4. systemd override (프로세스 실행 안정화)
- 서비스 유닛 파일은 고정(불변)
- 배포마다 override.conf만 갱신(가변)하여 “실행 대상(버전)”을 바꾼다

# 6. 로그 및 헬스 체크 (빅뱅 배포 대비 변경점)

## 6.1. 운영 방식 변화 요약

- **로그 수집:** 서비스별 파일 로그 → systemd/journald 중심(표준화)
- **배포 판정:** 사람이 수동 curl 확인 → CodeDeploy ValidateService에서 자동 판정
- **프로세스 제어:** PID/포트 기반 → systemctl 기반(표준 인터페이스)

---

## 6.2. 개발 환경 (Dev)

### 로그 수집

> **목표:** 디버깅/통합에 대한 빠른 확인 및 인스턴스 자원 절약

- **수집 방식:** 애플리케이션 로그는 stdout 기반으로 systemd/journald에 수집 후 `journalctl`로 확인
- **로그 레벨 운영**
  - 기본은 `INFO`
  - 장애/이슈 재현 시에만 일시적으로 `DEBUG`로 상향 후 원복
- **필수 로그 항목(권장)**
  - timestamp, log level, service(BE/AI), endpoint, latency(ms)

```bash
journalctl -u bizkit-backend.service -f
journalctl -u bizkit-ai.service -f
```

### 헬스 체크

| 구성 요소 | 엔드포인트 |
| --- | --- |
| Spring Boot | GET `/actuator/health` |
| FastAPI | GET `/ai/health` |
| Next.js | GET `/healthz` |

- 실패 시: 로그로 원인 분석 → 필요 시 직전 버전 롤백(자동/수동) 후 재확인

## 6.3. 운영 환경 (Prod)

### 로그 수집

> **목표:** 원인 추적 가능한 형태로 서비스 흐름 가시화 확보

- **구성 요소 별 로그 분류**
  1. **OpenLiteSpeed 접근/에러 로그**: 외부 요청 단에서 4xx/5xx, 응답시간, 라우팅 문제 추적
  2. **Spring Boot 앱 로그(systemd/journald)**: 비즈니스 로직/예외/외부 호출(AI/Redis) 추적
  3. **FastAPI 앱 로그(systemd/journald)**: 모델 호출/처리시간/예외 추적
- 문제 발생 시 흐름을 추적하기 위해 OLS에서 `X-Request-Id`를 생성하여 OLS → BE → AI 흐름에서 그대로 로깅(가능한 범위에서 적용)
- (선택) 파일 로그가 필요한 경우 `logrotate`로 일 단위 보관 정책 적용

### 헬스 체크

#### (1) Liveness

| 구성 요소 | 엔드포인트 | 설명 |
| --- | --- | --- |
| Spring Boot | GET `/actuator/health` | JVM/Thread 상태 확인 |
| FastAPI | GET `/ai/health` | uvicorn 상태 및 라우팅 확인 |
| Next.js | GET `/healthz` | FE 프로세스 확인 |

#### (2) Readiness

| 구성 요소 | 엔드포인트 | 설명 |
| --- | --- | --- |
| Spring Boot | GET `/api/ready` | DB/Redis 등 종속성 Ready 여부 |
| FastAPI | GET `/ai/ready` | 모델 로드/초기화 완료 여부 |
| Next.js | (미사용) | 현재 시점에 API 의존이 없어 필요 없음 |

- 운영 기준
  - **Liveness 실패:** 즉시 재기동/롤백 검토(서비스 중단 가능성 높음)
  - **Readiness 실패:** 배포 실패 처리(ValidateService) + 롤백 우선

---

# 7. 실패/알림 정책

- CI/CD 실패 시 **Discord 알림**
- Healthcheck 실패 시
  - deploy 스크립트 내부에서 **직전 버전으로 자동 롤백 시도**
  - CodeDeploy는 실패 처리되지만, 서비스 복구를 우선한다

---

## 8. 페이지 링크

- [[Frontend CI/CD (CodeDeploy)]]
- [[Backend CI/CD (CodeDeploy)]]
- [[AI CI/CD (CodeDeploy)]]
- [[EC2 + CodeDeploy Runtime]]
- [[Runbook - Deploy, Rollback, Troubleshooting|Runbook]]

---