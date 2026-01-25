# Backend CI/CD (CodeDeploy)

> **대상:** Spring Boot (BE)  
> **핵심:** CI에서 만든 JAR을 premerge에 저장 → Merge 시 release로 승격 → CodeDeploy로 배포

---

## 1. Repo 구조

```bash
<repo-root>/
├─ .github/workflows/
│  ├─ be-dev-ci.yml
│  ├─ be-dev-cd.yml
│  ├─ be-prod-ci.yml
│  └─ be-prod-cd.yml
├─ deploy-be.sh
└─ codedeploy/be/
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
- `bizkit-be-<ReleaseID>.jar`
- `manifest.json` (component, stage, version, prNumber, commit)

### 3.2 S3 저장 위치
- premerge:
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/bizkit-be-<ReleaseID>.jar`
  - `artifacts/<stage>/premerge/<ReleaseID>/<SHORT_SHA>/manifest.json`
- releases:
  - `artifacts/<stage>/releases/<ReleaseID>/bizkit-be-<ReleaseID>.jar`
  - `artifacts/<stage>/releases/<ReleaseID>/manifest.json` *(선택: 추적성 강화용)*

---

## 4. 배포 플로우(Backend)

```mermaid
flowchart TD
  PR["PR"] --> CI["Gradle bootJar"]
  CI --> VER["ReleaseID 추출 (PR body)"]
  VER --> S3P["S3 premerge 업로드 (jar, manifest)"]

  MERGE["PR merged"] --> CD["CD 시작"]
  CD --> PROMOTE["S3 copy: premerge -> releases"]
  PROMOTE --> PRESIGN["Presigned URL 생성"]
  PRESIGN --> BUNDLE["CodeDeploy bundle 생성"]
  BUNDLE --> DEPLOY["CodeDeploy create-deployment and wait"]

  DEPLOY --> STOP["ApplicationStop (stop.sh)"]
  STOP --> START["ApplicationStart (start.sh)"]
  START --> DL["start.sh: jar 다운로드"]
  DL --> DEPLOYSH["deploy-be.sh 실행"]
  DEPLOYSH --> OVERRIDE["systemd override 갱신"]
  OVERRIDE --> RESTART["서비스 재시작"]
  RESTART --> HEALTH["헬스체크"]

  HEALTH -->|"fail"| ROLLBACK["이전 버전 롤백"]
  HEALTH -->|"ok"| VALIDATE["ValidateService (validate.sh)"]
```

---

## 5. EC2 런타임 규칙

### 5.1 불변(수동 1회)
- `/etc/systemd/system/bizkit-backend.service`
  - 유닛은 기본 뼈대만 유지

### 5.2 가변(배포마다 자동 갱신)
- `/etc/systemd/system/bizkit-backend.service.d/override.conf`
  - deploy-be.sh가 매 배포마다 `ExecStart=/usr/bin/java -jar <versioned-jar>`로 갱신

### 5.3 파일 시스템
```yaml
/home/ubuntu/
├─ .env-be
├─ artifact/be/
│  ├─ bizkit-be-<RELEASE_ID>.jar
│  └─ .current_version
└─ backup/be/
   ├─ bizkit-be-<PREV_ID>.jar
   └─ bizkit-be-<PREV_ID>.env
```

---

## 6. 로그 및 헬스 체크 (CI/CD 단계)

### 6.1 로그 수집

> **목표:** 배포/장애 시 원인 추적 + 운영 인터페이스 표준화

- **수집 방식:** Spring Boot 로그는 stdout 기반으로 systemd/journald 에 수집
- **조회 방식:** `journalctl -u bizkit-backend.service ...` 로 단일화
- **권장 로그 항목:** timestamp, level, endpoint, latency(ms), (가능 시) request-id

- **조회 명령(예시)**
  - 실시간: `journalctl -u bizkit-backend.service -f`
  - 최근 200줄: `journalctl -u bizkit-backend.service -n 200 --no-pager`

### 6.2 헬스 체크

| 구분 | 엔드포인트 | 의미 |
| --- | --- | --- |
| Liveness | `GET /actuator/health` | JVM/프로세스 응답 여부 |
| Readiness(계획) | `GET /api/ready` | DB/Redis 등 종속성 준비 완료 여부 |

- **판정 기준(기본):** 2xx 응답이면 통과
- **실패 시:** ValidateService 단계에서 배포 실패 처리 + deploy 스크립트에서 롤백 시도

---

## 7. 실패/롤백 동작

- deploy-be.sh는 배포 성공(헬스체크 통과) 시에만 `.current_version`을 갱신한다.
- **배포 실패 판정은 CodeDeploy `ValidateService (validate.sh)`에서 수행**한다.
  - ValidateService에서 헬스체크가 실패하면 CodeDeploy는 배포 실패로 종료한다.
  - 다만 서비스 복구를 우선하기 위해 deploy-be.sh 내부에서 **직전 버전으로 자동 롤백을 시도**한다.
- Healthcheck 실패 시:
  - `.current_version`의 이전 버전을 읽어 override.conf를 이전 jar로 되돌린 뒤 재시작(자동 롤백 시도)

---

## 8. GitHub Secrets (BE 공통)

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `S3_BUCKET`
- `DISCORD_WEBHOOK_URL`
- `CODEDEPLOY_APP_BE_DEV`, `CODEDEPLOY_DG_BE_DEV`
- `CODEDEPLOY_APP_BE_PROD`, `CODEDEPLOY_DG_BE_PROD`

---