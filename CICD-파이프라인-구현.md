# CI/CD Overview

> **목표:** PR 기반으로 **ReleaseID(버전) 단위의 “단일 산출물”**을 만들고, PR Merge 시 **동일 산출물**을 승격(promote)하여 **CodeDeploy로 배포**한다.  
> **핵심:** “빌드(=CI)와 배포(=CD)를 분리”하고, CD에서는 **재빌드하지 않는다**.

---

## 1. 우리가 선택한 배포 방식 한 줄 요약

- **Trigger:** PR 이벤트 기반 (CI: PR 생성/업데이트, CD: PR merge)
- **Artifact:** S3에 업로드(Premerge) → Merge 시 Release로 승격(copy)
- **Deploy:** CodeDeploy + hooks + systemd override
- **Safety:** Healthcheck 실패 시 직전 버전으로 자동 롤백 시도 + Discord 알림

---

## 2. 공통 규칙 (BE / AI 동일)

### 2.1 ReleaseID(버전) = PR Body에서 강제
- PR 본문에 아래 형식을 포함해야 함

```
Release: v0.2.6
```

- **이유**
  - “배포 가능한 단위”를 PR에 명시하여, 사람/도구 모두가 동일한 식별자(ReleaseID)로 추적 가능
  - CD에서 “무슨 버전을 배포했는지”를 명확히 남김

### 2.2 S3 Key 규칙: premerge → releases 승격
- 공통 prefix: `artifacts/<stage>/...`

- **Premerge(검증 산출물)**
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/...`

- **Release(배포 산출물)**
  - `artifacts/<stage>/releases/<ReleaseID>/...`

- **이유**
  - CI에서 만든 결과를 CD에서 **그대로** 배포(재빌드/불일치 방지)
  - “Merge 되지 않은 PR의 산출물”과 “실제 배포된 산출물”을 분리해 감사/추적이 쉬움

### 2.3 배포 단위와 운영 단위 분리
- CI: 빌드/패키징/산출물 업로드
- CD: 산출물 승격 + CodeDeploy로 배포 트리거
- EC2: hooks 실행 + systemd로 프로세스 관리

---

## 3. 전체 플로우(공통)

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

## 4. 구성 요소(요약)

### 4.1 GitHub Actions
- CI: PR 단위로 산출물 생성 + S3 업로드
- CD: PR merge 시 산출물 승격 + CodeDeploy 배포 실행

### 4.2 S3 (단일 아티팩트 저장소)
- `premerge`: PR 검증 산출물(커밋/PR 기반)
- `releases`: 실제 배포된 산출물(ReleaseID 기반)
- `codedeploy/*`: CodeDeploy bundle(zip)

### 4.3 CodeDeploy (배포 오케스트레이션)
- lifecycle hook으로 배포 단계 분리
  - ApplicationStop → ApplicationStart → ValidateService

### 4.4 systemd override (프로세스 실행 안정화)
- 서비스 유닛 파일은 고정
- 배포마다 override.conf만 갱신하여 “실행 대상”을 바꾼다

---

## 5. 실패/알림 정책

- CI/CD 실패 시 **Discord 알림**
- Healthcheck 실패 시:
  - deploy 스크립트 내부에서 **직전 버전으로 자동 롤백 시도**
  - CodeDeploy는 실패 처리되지만, 서비스 복구를 우선한다

---

## 6. 페이지 링크

- [[Frontend CI/CD (CodeDeploy)]]
- [[Backend CI/CD (CodeDeploy)]]
- [[AI CI/CD (CodeDeploy)]]
- [[EC2 + CodeDeploy Runtime]]
- [[Runbook - Deploy, Rollback, Troubleshooting|Runbook]]

---