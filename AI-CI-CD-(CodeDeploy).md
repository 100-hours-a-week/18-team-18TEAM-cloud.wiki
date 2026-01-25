# AI CI/CD (CodeDeploy)

> **대상:** FastAPI (AI)  
> **핵심:** CI에서 tar.gz 패키징 → premerge 업로드 → Merge 시 releases 승격 → CodeDeploy로 내려받아 압축 해제 후 uvicorn 실행

> ※ 현재 FastAPI 적용 논의로 운영 반영은 2026-01-26 예정

---

## 1. Repo 구조

```bash
<repo-root>/
├─ .github/workflows/
│  ├─ ai-dev-ci.yml
│  ├─ ai-dev-cd.yml
│  ├─ ai-prod-ci.yml
│  └─ ai-prod-cd.yml
├─ deploy-ai.sh
└─ codedeploy/ai/
   ├─ appspec.yml
   └─ hooks/{start.sh,stop.sh,validate.sh}
```

---

## 2. 트리거

### 2.1 Dev
- **CI:** `pull_request` → `develop`
- **CD:** `pull_request` `types: [closed]` + `merged == true` → `develop`

### 2.2 Prod
- **CI:** `pull_request` → `main`
- **CD:** `pull_request` `types: [closed]` + `merged == true` → `main`

---

## 3. 입력/출력

### 3.1 CI 출력물
- `bizkit-ai-<ReleaseID>.tar.gz` (app + requirements.txt)
- `manifest.json`

### 3.2 S3 저장 위치
- premerge:
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/bizkit-ai-<ReleaseID>.tar.gz`
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/manifest.json`
- releases:
  - `artifacts/<stage>/releases/<ReleaseID>/bizkit-ai-<ReleaseID>.tar.gz`
  - `artifacts/<stage>/releases/<ReleaseID>/manifest.json`

---

## 4. 배포 플로우(AI)

```mermaid
flowchart TD
  PR["PR"] --> CI["tar.gz 패키징"]
  CI --> VER["ReleaseID 추출 (PR body)"]
  VER --> S3P["S3 premerge 업로드 (tar.gz, manifest)"]

  MERGE["PR merged"] --> CD["CD 시작"]
  CD --> PROMOTE["S3 copy: premerge -> releases"]
  PROMOTE --> PRESIGN["Presigned URL 생성"]
  PRESIGN --> BUNDLE["CodeDeploy bundle 생성"]
  BUNDLE --> DEPLOY["CodeDeploy create-deployment and wait"]

  DEPLOY --> STOP["ApplicationStop (stop.sh)"]
  STOP --> START["ApplicationStart (start.sh)"]
  START --> DL["start.sh: tar.gz 다운로드"]
  DL --> EXTRACT["start.sh: 압축 해제"]
  EXTRACT --> DEPLOYSH["deploy-ai.sh 실행"]
  DEPLOYSH --> VENV["venv 준비 및 requirements 설치"]
  VENV --> OVERRIDE["systemd override (uvicorn)"]
  OVERRIDE --> RESTART["서비스 재시작"]
  RESTART --> HEALTH["헬스체크 (/ai/health)"]

  HEALTH -->|"fail"| ROLLBACK["이전 릴리즈로 롤백"]
  HEALTH -->|"ok"| VALIDATE["ValidateService (validate.sh)"]
```

---

## 5. EC2 런타임 규칙(불변/가변)

### 5.1 불변(수동 1회)
- `/etc/systemd/system/bizkit-ai.service`
  - 기본 유닛만 두고 “override required” 형태로 둔다(override에서 실제 ExecStart 주입)

### 5.2 가변(배포마다 자동 갱신)
- `/etc/systemd/system/bizkit-ai.service.d/override.conf`
  - deploy-ai.sh가 매 배포마다 WorkingDirectory/ExecStart(uvicorn)를 갱신

### 5.3 파일 시스템(요약)
```yaml
/home/ubuntu/
├─ .env-ai
├─ artifact/ai/
│  ├─ <RELEASE_ID>/
│  │  ├─ app/
│  │  └─ requirements.txt
│  └─ .current_version
└─ caro-ai-venv/
```

---

## 6. 로그 및 헬스 체크 (CI/CD 단계)

### 6.1 로그 수집

> **목표:** 배포/장애 시 모델 로드/의존성 문제를 빠르게 식별 + 운영 인터페이스 표준화

- **수집 방식:** uvicorn 로그는 stdout 기반으로 systemd/journald 에 수집
- **조회 방식:** `journalctl -u bizkit-ai.service ...` 로 단일화
- **권장 로그 항목:** timestamp, level, endpoint, latency(ms), model_load(ms), (가능 시) request-id

- **조회 명령(예시)**
  - 실시간: `journalctl -u bizkit-ai.service -f`
  - 최근 200줄: `journalctl -u bizkit-ai.service -n 200 --no-pager`

### 6.2 헬스 체크

| 구분 | 엔드포인트 | 의미 |
| --- | --- | --- |
| Liveness | `GET /ai/health` | uvicorn 라우팅/프로세스 응답 |
| Readiness(계획) | `GET /ai/ready` | 모델 로드/초기화 완료 여부 |

- **판정 기준(기본):** 2xx 응답이면 통과
- **실패 시:** ValidateService 단계에서 배포 실패 처리 + deploy 스크립트에서 롤백 시도

---

## 7. 실패/롤백 동작

- **배포 실패 판정은 CodeDeploy `ValidateService (validate.sh)`에서 수행**한다.
  - ValidateService에서 헬스체크가 실패하면 CodeDeploy는 배포 실패로 종료한다.
  - 다만 서비스 복구를 우선하기 위해 deploy-ai.sh 내부에서 **직전 릴리즈로 자동 롤백을 시도**한다.
- Healthcheck 실패 시:
  - `.current_version` 기반으로 이전 릴리즈 디렉토리로 override를 되돌린 뒤 재시작(롤백 시도)

---

## 8. GitHub Secrets

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `S3_BUCKET`
- `DISCORD_WEBHOOK_URL`
- `CODEDEPLOY_APP_AI_DEV`, `CODEDEPLOY_DG_AI_DEV`
- `CODEDEPLOY_APP_AI_PROD`, `CODEDEPLOY_DG_AI_PROD`

---