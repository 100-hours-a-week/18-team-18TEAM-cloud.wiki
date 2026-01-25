# EC2 + CodeDeploy Runtime

> **목표:** “배포 스크립트와 hooks가 안정적으로 돌도록” EC2 측 런타임 조건을 표준화한다.  
> ※ 본 항목은 이미 세팅 완료(태그만 배포그룹에서 맞추면 됨).

---

## 1. CodeDeploy 대상 인스턴스 선택 방식

- 배포 그룹(Deployment Group)에서 **EC2 Tag 기반**으로 대상 인스턴스를 선택한다.
- 인스턴스에는 환경별 태그가 부여되어 있어야 한다.
  - `CodeDeploy=caro-dev` / `CodeDeploy=caro-prod`

---

## 2. EC2 IAM Role

- CodeDeploy 에이전트 및 배포 동작을 위한 Role 부여
  - 예: `role-cd-developer` (프로젝트 표준에 맞춤)

---

## 3. EC2 필수 구성요소

- `codedeploy-agent` 설치 및 실행 상태 정상
- systemd 서비스 유닛 1회 생성(BE/AI 각각)

---

## 4. 서비스 파일 구조(불변/가변 개념)

### 4.1 불변(수동 1회)
- `/etc/systemd/system/bizkit-backend.service`
- `/etc/systemd/system/bizkit-ai.service`

### 4.2 가변(배포마다 자동 갱신)
- `/etc/systemd/system/<service>.service.d/override.conf`
  - 배포 스크립트(deploy-*.sh)가 ExecStart/WorkingDirectory를 갱신

---