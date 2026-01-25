# EC2 + CodeDeploy Runtime

> **목표:** “배포 스크립트와 hooks가 안정적으로 돌도록” EC2 측 런타임 조건을 표준화한다.  
> ※ 본 항목은 이미 세팅 완료(태그만 배포그룹에서 맞추면 됨).

---

## 1. CodeDeploy 대상 인스턴스 선택 방식

- 배포 그룹(Deployment Group)에서 **EC2 Tag 기반**으로 대상 인스턴스를 선택한다.
- 인스턴스에는 환경별 태그가 부여되어 있어야 한다.
  - `CodeDeploy=caro-dev` / `CodeDeploy=caro-prod`
- **주의**
  - Tag Key/Value는 **대소문자 구분**되므로 배포그룹 설정과 정확히 일치해야 한다.
  - 동일 태그를 여러 Deployment Group에서 사용하면, 해당 그룹들이 **같은 인스턴스**를 대상으로 잡을 수 있다(의도된 공유인지 확인).

---

## 2. IAM Role (권한 주체 구분)

> Runtime 문서에서 가장 헷갈리기 쉬운 지점이라, “누가 어떤 권한을 쓰는지”를 분리해 명시한다.

### 2.1 CodeDeploy Service Role (서비스 측 Role)
- CodeDeploy 서비스가 AWS 리소스와 상호작용할 때 사용하는 Role
- 예: `codedeploy-service-role-*` (프로젝트 표준에 맞춤)

### 2.2 CD 실행 주체(Role/권한) — GitHub Actions 등
- CD 워크플로우가 `create-deployment`, `get-deployment` 등을 호출할 때 사용하는 권한
- (OIDC Role이든 AccessKey든) **CodeDeploy API 호출 권한**이 필요

### 2.3 EC2 Instance Profile(Role) — 인스턴스 측 Role
- CodeDeploy Agent 및 배포 과정에서 인스턴스가 사용하는 Role
- 예: `role-cd-deployer` 또는 `role-cd-developer` (프로젝트 표준에 맞춤)
- **필요 권한(방식에 따라 달라짐)**
  - CodeDeploy revision을 S3에서 내려받는 방식이면: `s3:GetObject` (bundle zip 경로)
  - CD에서 presigned URL을 만들고 EC2에서 curl로 받는 방식이면: EC2의 S3 권한 요구가 줄어들 수 있음
  - (선택) 로그 전송/모니터링을 붙이면 CloudWatch/SSM 권한이 추가될 수 있음

---

## 3. EC2 필수 구성요소

### 3.1 CodeDeploy Agent
- `codedeploy-agent` 설치 및 실행 상태 정상
- 장애/배포 실패 시 확인 위치
  - Agent 로그: `/var/log/aws/codedeploy-agent/codedeploy-agent.log`
  - 배포 작업 디렉토리: `/opt/codedeploy-agent/deployment-root/`

### 3.2 Hooks 실행에 필요한 기본 도구(권장 표준)
- hooks/start.sh/validate.sh에서 공통으로 의존하는 최소 도구를 EC2에 보장한다.
  - 예: `curl`, `jq`, `tar`, `unzip`
  - (선택) `awscli` (S3 직접 접근/디버깅에 필요)

### 3.3 systemd 서비스 유닛(1회 생성)
- systemd 서비스 유닛은 BE/AI 각각 1회 생성(불변)
- 배포마다 override.conf만 갱신(가변)

---

## 4. 서비스 파일 구조(불변/가변 개념)

### 4.1 불변(수동 1회)
- `/etc/systemd/system/bizkit-backend.service`
- `/etc/systemd/system/bizkit-ai.service`
- 역할
  - “서비스 뼈대(유닛)”만 고정해두고, 실행 대상은 override에서 주입하도록 설계

### 4.2 가변(배포마다 자동 갱신)
- `/etc/systemd/system/<service>.service.d/override.conf`
  - 배포 스크립트(deploy-*.sh)가 `ExecStart`, `WorkingDirectory` 등을 갱신
- 실행 흐름(요약)
  - `CodeDeploy(ApplicationStart hook)` → `start.sh` → `deploy-*.sh` → `override.conf 갱신` → `systemctl restart`

---

## 5. 런타임 점검(운영/장애 대응 시 빠른 확인)

- 서비스 상태
  - `systemctl status bizkit-backend`
  - `systemctl status bizkit-ai`
- 서비스 로그(journald)
  - `journalctl -u bizkit-backend -f`
  - `journalctl -u bizkit-ai -f`
- CodeDeploy Agent 상태/로그
  - `systemctl status codedeploy-agent`
  - `tail -n 200 /var/log/aws/codedeploy-agent/codedeploy-agent.log`

---