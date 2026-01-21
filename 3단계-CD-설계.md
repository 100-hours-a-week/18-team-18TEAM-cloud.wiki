# **1. CD 적용 범위 및 방식 결정**

## CD 도입 배경

### 현재 개발 단계에서의 문제점

- 현재 배포 방식은 단일 서버 환경에서 각 서버(Frontend, Backend, AI)를 순차적으로 재배포하는 빅뱅 배포 방식이다. 
기존 방식에서는
    - 특정 Release 단계에서 순차적으로 기존 서버 중단 후 신규 서버 배포 프로세스로 진행되기 때문에 다운타임이 3분 간 발생하는 것
    - 환경변수가 변경되었을 때 수동으로 변경 후 주입을 시켜야 하는 것
    - 배포 담당자가 실수를 하거나 배포할 서버에 문제가 생기는 경우 전체 서버를 또 수동으로 롤백을 해야하는 것
    
    등 다양한 문제가 발생할 수 있다.
    

### CD 도입 목적

- MVP 첫 배포 이후 사용자가 증가하는 상황에서, 단일 서버 환경에서 운영에 대한 문제점들을 해결하고 수동으로 배포하는 과정으로 인한 생산성 저하와 오류 발생 가능성을 저하시키는 것, 또한 피크타임에 배포를 진행하게 되면 다운타임으로 인한 사용자 경험 저하를 방지하고자 한다.

## CD 도구 선택

### 해결하고자 하는 목표

- 무중단 배포
    - 기존 빅뱅 배포에서 구성요소(Frontend/Backend/AI)를 순차 재기동하며 발생하던 수 분 단위 다운타임을 줄이기 위해, 배포 시점에 트래픽을 안전하게 전환(또는 점진 전환)할 수 있어야 한다.
- 배포 표준화 및 휴먼 에러 감소
    - 배포 담당자의 수작업(업로드/실행/검증/롤백)에 의존하지 않고, 동일한 절차를 자동으로 수행하여 배포 품질 편차를 줄여야 한다.
- 환경 변수(.env) 변경의 일관된 반영
    - 환경 변수 변경이 필요할 때 수동 수정/주입이 아니라, 보안적으로 관리되는 저장소(Secrets/Parameter Store 등)에서 불러와 배포 과정에서 일관되게 적용할 수 있어야 한다.
    - 변경 이력 추적 및 롤백 가능성이 확보되어야 한다.
- 검증 및 실패 대응(중단/롤백) 내장
    - 배포 후 헬스 체크를 자동 수행하고, 실패 시 즉시 배포를 중단하거나 이전 버전으로 되돌리는 절차를 포함해야 한다.
- 확장 가능한 아키텍처 지원
    - MVP 이후 서버/인스턴스가 확장되는 상황을 전제로, 멀티 인스턴스 환경에서 Rolling/Blue-Green/Canary 등 배포 전략 적용이 가능해야 한다.
    - 배포 결과(오류율/지연/자원 사용량)를 관측할 수 있는 지표/로그 연동이 용이해야 한다.

### CD 도구 선정 기준

1. AWS와의 통합성을 첫 번째로 본다. 가용성을 위한 ALB 사용 및 Auto Scaling Group 사용 시 CD 과정에서 추가로 늘어난 서버에 대응할 수 있어야 한다.
2. 비용을 두 번째로 본다. CD 도구를 사용할 때 라이센스 비용이 없어야 하고 만약 비용이 발생하더라도 팀에서 확보한 AWS 비용(100만원)에 포함될 수 있어야 한다.
3. 서비스 가용성을 위한 무중단 배포 진행 가능 여부를 세 번째로 본다. 기존 빅뱅배포 방식에서 문제되었던 다운타임 문제를 해결하기 위해 무중단 배포가 가능해야 한다.
4. CI 도구(github actions)와의 통합성을 네 번째로 본다. CI 도구에서 트리거를 생성하여 CD 과정까지 자동으로 이어져야 한다.
5. 난이도를 마지막으로 본다. 팀에서 각 개발자들을 위해 CI/CD 파이프라인을 배포와 더불어 빠르게 완성하기 위해 파이프라인을 구축한 이후 발생한 문제점을 빠르게 해결할 수 있어야 한다.

### CD 도구

1. AWS CodeDeploy
2. AWS Elastic Beanstalk
3. Spinnaker
4. Ansible
5. Octopus Deploy
6. github actions

### 결론 및 기대효과

- 설정한 기준(통합성 → 비용 → 무중단 배포 진행 가능 여부 → CI 도구와의 통합성 → 난이도)에 따라
    - Octopus Deploy는 프리티어를 제공하지만 30일 제한이라 제외하였다.

    - Ansible은 오픈소스에 무중단 배포는 가능하지만 AWS에서 지원하는 ELB, ASG와의 통합을 위해선 별도의 설정을 따로 해야한다. 러닝커브와 빠른 구축을 위해 제외하였다.

    - github actions로 배포를 진행할 때도 AWS에서 지원하는 ELB, ASG와의 통합을 별도로 관리해야 하기에 제외하였다.

    - AWS Elastic Beanstalk의 경우에는 PaaS 단위로 제공되어 인프라 운영 자체를 AWS에 맡길 수 있다. 하지만 인프라 아키텍처가 바뀌는 경우 구성한 환경에 종속된 서비스는 모두 영향을 받기에 데이터베이스 스냅샷 저장 등 추가적인 조치가 필요하다. 
      클라우드 담당 팀원들은 클라우드 인프라 관련 지식이 있고, 아키텍처 수정도 무리 없이 진행 가능하므로 배포 프로세스만 진행하고 무중단 배포 서비스도 지원하는 AWS CodeDeploy가 적합하다.
- 기대 효과
    1. 기존 배포 방식을 통해 발생하던 다운타임을 CodeDeploy를 사용하며 무중단 배포를 도입함으로써 사용자 경험을 향상시킬 수 있다.
    2. 파이프라인을 통해 배포 단계를 획일화함으로써 배포 책임자의 실수로 인한 운영 실수를 줄일 수 있다.
    3. 배포 직후 헬스체크를 훅을 통해 자동화하여 자동 롤백까지 포함하는 구성을 통해 안전하게 배포 과정을 진행할 수 있다.
    4. MVP 이후 서버가 늘어나는 상황에서도 ASG와 배포 그룹 단위로 관리가 되어 배포 책임자의 운영 부담을 줄이고 동일한 배포를 통해 서비스의 가용성을 높일 수 있다.

## CD 설계 설명서

### CD 도입에 따른 배포 프로세스 변화

- 기존 프로세스
    1. Cloud Engineer가 버전관리시스템(github)에 올라온 코드 취합
    2. Release 버전 확인 및 배포 여부 결정
    3. 로컬 PC에서 코드 빌드 후 SFTP/Rsync로 EC2 인스턴스에 전송
    4. 빅뱅배포 프로세스에 따라 기존 서버 중단 및 신규 서버 배포 진행
        
        4-1. 데이터베이스 백업
        
        4-2. 프론트엔드 중단 및 재배포
        
        4-3. 백엔드 중단 및 재배포
        
        4-4. AI 서버 중단 및 재배포
        

### 배포 전략 선택(Continuous Delivery vs. Continuous Deployment)

- Frontend/Backend/AI는 멀티저장소로 관리되며 각 저장소의 개발 속도가 다르다.
- 따라서 각 저장소의 머지 이벤트를 곧바로 환경 배포로 연결하면, “조합이 고정되지 않은 상태”로 환경이 계속 흔들려 운영 직전 검증의 의미가 약해진다.
- 본 프로젝트는 개발 서버(통합 배포 환경)를 별도로 두지 않고, 서비스 저장소에서는 CI 검증과 아티팩트 생성까지만 수행한 후 Cloud 저장소에서 이벤트 발행을 받은 이후 배포를 진행한다.
- 운영 직전 검증(스테이징)과 운영 배포는 Cloud 저장소에서 Release ID 통합 파일(Release Manifest)을 기준으로 수행한다.
- 정리
    - 서비스 저장소: Continuous Integration 중심(테스트/빌드/아티팩트)
    - Cloud 저장소: Continuous Delivery 중심(Manifest 기반 스테이징 배포 → 승인 후 운영 배포)

### 배포 방식 선택(중단/무중단)

- 서비스 현황
    1. 저장소: 멀티 레포지토리로, Frontend, Backend, AI 각 서버가 따로 보관되고 있다.
    2. 스테이징 서버: 운영 직전 검증(Release Candidate) 환경이다.
    3. Prod 서버: 실제 사용자 트래픽을 받는 운영 환경이며, 검증된 조합만 배포한다.
- 기준
    1. 사용자가 느낄 수 있는 불편(다운타임 등)을 최소로 한다.
    2. 배포 과정이 실패 시 자동으로 중단 및 롤백이 되어야 한다.
    3. 데이터 보존/프록시 패스 등 핵심 기능의 안정성이 깨지면 안 된다.
- 결론
    - 스테이징은 운영 직전 검증 환경이므로, 기능/헬스체크/스모크 테스트를 수행한다.
    - 운영은 사용자 경험과 가용성을 최우선으로 하므로 무중단 배포(Blue/Green)를 적용한다.

### 배포 방식 선택(Blue/Green, Rolling, Canary)

- Rolling 배포와 Canary 배포는 다수의 인스턴스에서 진행할 수 있는 방식이므로 Code Deploy에서 제공하는 In-Place 방식과 Blue/Green 방식을 비교해보기로 한다.
    1. In-Place
        - 장점
            - 인프라 변경이 최소(추가 인스턴스/로드밸런서 없이도 가능)
        - 단점
            - 단일 인스턴스에서는 배포 순간에 서비스 중단이 생긴다.
            - 실패 시 롤백이 “이전 프로세스 재기동” 형태로 단순해도, 다운타임 자체는 해결 불가하다.
    2. Blue/Green
        - 필요 인스턴스 개수: 2
        - 장점
            - 배포 중에도 Blue가 살아있어 사용자 다운타임 최소화
            - 검증 실패 시 트래픽 전환을 하지 않거나 즉시 되돌려 위험을 낮출 수 있다.
        - 비용/운영 포인트
            - “상시 2대 운영”이 아니라 배포 시점에만 2대가 된다.
            - 단, Blue/Green을 하려면 로드밸런서 연동이 필수에 가깝다.
- 결론
    - In-Place는 추가 인스턴스가 없이 가능하지만 기존 빅뱅 배포와 마찬가지로 다운타임이 발생하여 사용자 경험 저하가 발생할 수 있다. 또한 배포 과정에서 실패가 발생할 경우 롤백 프로세스까지 포함되어 다운타임이 더 길어질 수 있다.
    - 따라서 배포 과정에서 기존 서버가 살아서 요청을 처리하고, 인스턴스 1대와 로드밸런서가 추가로 필요하지만 기존 방식에서 가장 문제가 되었던 다운타임 최소화가 가장 중요하다는 기준 하에 트래픽 전환을 통한 쉬운 롤백과 다운타임이 최소화된다는 점을 고려하여 Blue/Green 배포 방식을 적용하기로 한다.
- 추가로 고려할 점
    - 기존에는 단일인스턴스 내부에 데이터베이스를 포함하였지만, Blue/Green 배포 방식을 적용하며 “데이터 보존”이라는 기준이 깨지게 된다.
    - 이를 해결하기 위해 데이터베이스는 인스턴스 내부에서 제외하고, AWS에서 제공하는 RDS 서비스를 이용하기로 결정한다.

### 신규 배포 프로세스

- 단일 EC2에서 ALB + EC2(Blue/Green 전환) 구조로 변경한다.
    - 평소에는 EC2 한 대로 운영하지만 배포 시점에 추가로 한 대를 띄워 총 2대를 사용한다.
- DB는 EC2 내부에서 제외 후 RDS로 변경한다.
- 배포 트리거(프로덕션 기준, Continuous Delivery 흐름 유지)
    1. 배포책임자가 Cloud 저장소(소스 레포지토리)에서 Release ID 확정(배포 승인) 후 스테이징 배포를 시도(repository dispatch)한다.
    2. 각 저장소(대상 레포지토리)가 GitHub Actions에서 빌드 산출물(zip) 생성하여 S3에 업로드한 파일이 있는지 확인한다.
    3. GitHub Actions에서 CodeDeploy를 호출(S3의 번들을 배포 리비전으로 지정)한다.
- 스테이징 배포
    1. 스테이징 배포가 완료되면 헬스체크와 스모크 테스트를 진행한다.
    2. 헬스체크와 스모크 테스트 미통과 시 배포 과정은 중지한다.
    3. 헬스체크와 스모크 테스트 통과 시 배포책임자가 Cloud 저장소(소스 레포지토리)에서 Prod 배포를 시도(repository dispatch)한다.
    4. Cloud 저장소의 Github Actions에서 CodeDeploy를 호출(스테이징 배포 때 사용한 S3의 번들을 배포 리비전으로 지정)한다.
- CodeDeploy Blue/Green 배포 진행
    1. Green 환경(교체 인스턴스) 프로비저닝
    2. Green 인스턴스에 배포 번들 설치 후 서버 기동
        - appspec.yml 기준으로 파일 배치 및 훅 실행을 진행한다.
    3. 배포 검증
        - ValidateService를 통해 헬스체크와 통합테스트를 진행한다.
    4. 트래픽 전환
        - 검증 성공 시, CodeDeploy가 로드밸런서 연동으로 트래픽을 Green으로 라우팅한다.
    5. 배포 실패 처리(자동 중단/롤백)
    6. Blue 인스턴스 종료 후 삭제

### 기대 효과

1. 다운타임을 거의 0에 가깝게 감소시킬 수 있다.
2. 배포 실패 시 자동 중단/자동 롤백으로 운영 리스크 감소시킬 수 있다.
3. 배포 표준화를 통해 개발자의 실수로 인한 배포 실패 및 운영 리스크를 줄일 수 있다.
4. DB를 RDS로 분리하여 데이터 보존과 복구를 자동화할 수 있다.


---

# 2. **CD 파이프라인 설계**

## 브랜치/저장소 역할 및 배포 트리거

| 구분 | 대상 | 하는 일 | 트리거 | 배포 대상 |
| --- | --- | --- | --- | --- |
| 서비스 저장소 (Frontend/Backend/AI) | dev 브랜치 | 테스트/빌드 검증 + 아티팩트 생성(S3 업로드) | PR merge 또는 push | 배포 없음 |
| 서비스 저장소 (Frontend/Backend/AI) | main 브랜치 | 운영 후보 버전 고정 + 아티팩트 생성(S3 업로드) | PR merge 또는 tag | 배포 없음 |
| Cloud 저장소(오케스트레이터) | release manifest (staging) | ReleaseID 조합 고정 + 스테이징 배포 + 검증 | manifest 생성/변경 | 스테이징(운영 직전 검증 환경) |
| Cloud 저장소(오케스트레이터) | release manifest (production) | 스테이징에서 검증된 동일 조합 운영 배포 | 승인(manual) 후 실행 | 운영(Blue/Green) |

개발 서버(통합 배포 환경)는 현재 운영하지 않는다.

- 비용/운영 부담(서버 1세트 추가 유지 및 트러블 슈팅)
- 멀티저장소 특성상 “조합이 고정되지 않은 상태”로 서버를 운영하면, 무엇을 검증한 건지 기록이 흐려진다.
- 대신 로컬 환경 + PR 단위 테스트/통합 테스트로 개발 단계 피드백을 확보하고, 운영 직전 검증은 Cloud 저장소의 Release Manifest 기반 스테이징에서 수행한다.

## **CD 파이프라인 흐름도**
<img width="1321" height="1271" alt="CD흐름도 drawio" src="https://github.com/user-attachments/assets/a561b49e-a983-423a-b92f-607274c38d5c" />


---

# 3. **파이프라인 구성 명세**

## 3-0. 공통 명세(ReleaseID / 트리거 / 아티팩트 / 시크릿)

본 프로젝트는 멀티저장소(Frontend/Backend/AI) 환경에서 서로 다른 개발 속도로 인해 각 저장소 단독 배포가 아닌, 배포 책임자가 검증 가능한 단위로 묶은 ReleaseID를 기준으로 배포를 진행한다.

### 1) 저장소 역할 분리

- Frontend / Backend / AI 저장소
    - 책임: CI 검증 + 배포 가능한 산출물(아티팩트) 생성 및 배포를 위한 이벤트 수신
    - 결과물: S3에 업로드된 아티팩트(또는 이미지)
    - 원칙: 운영 배포를 위해 다시 빌드하지 않고, 한 번 만들어진 산출물을 그대로 배포한다.
- Cloud(배포 오케스트레이터) 저장소
    - 책임: ReleaseID 확정 + 스테이징 배포 및 운영 배포를 위한 이벤트 발신
    - ReleaseID에 포함되는 FE/BE/AI 조합을 Manifest로 고정하고, 해당 Manifest를 기준으로 배포한다.

### 2) ReleaseID 규칙(배포 단위의 식별자)

- ReleaseID는 배포 책임자가 기획단계에서 약속한 동작이 보장되는 조합을 기준으로 확정한다.

운영 장애 대응 시, 어떤 조합이 배포되었는지를 ReleaseID 하나로 역추적 가능해야 한다.

### 3) Release Manifest(배포 조합 고정 파일)

- 멀티저장소 조합을 문서로만 남기면 재현/롤백이 어렵기 때문에, Cloud 저장소에서 Manifest 파일로 배포 조합을 고정한다.
- 스테이징에서 검증한 Manifest는 운영으로 그대로 배포하며(동일 아티팩트), 운영은 검증된 조합만 배포하는 방식으로 안정성을 확보한다.

예시:

```yaml
releaseId: "Release-20260111-01"
services:
  frontend:
    ref: "a1b2c3d4"
    artifact: "s3://<bucket>/releases/frontend/a1b2c3d4.zip"
  backend:
    ref: "e5f6g7h8"
    artifact: "s3://<bucket>/releases/backend/e5f6g7h8.zip"
  ai:
    ref: "11223344"
    artifact: "s3://<bucket>/releases/ai/11223344.zip"
```

### 4) 트리거 규칙(Release Manifest 기반)

- 서비스 저장소(Frontend/Backend/AI)
    - dev / main 브랜치에서는 배포를 수행하지 않는다.
    - 역할은 CI 검증과 아티팩트 생성(S3 업로드)까지로 한정한다.
    - 아티팩트는 커밋 SHA 기반 경로로 업로드하여 불변성을 보장한다.
- Cloud 저장소(배포 오케스트레이터)
    - 스테이징 배포 트리거
        - Release Manifest 생성 또는 변경 시 스테이징으로 배포한다.
        - 목적: 운영 직전 검증(헬스체크 + 스모크 테스트 + 최소 통합 테스트)
    - 운영 배포 트리거
        - 스테이징에서 검증된 동일 Manifest를 대상으로 승인(manual) 후 운영 배포를 실행한다.
        - 운영은 CodeDeploy Blue/Green 방식으로 무중단 전환하며, 실패 시 자동 중단/자동 롤백을 적용한다.

운영 배포는 각 저장소의 머지 이벤트로 바로 트리거하지 않고, ReleaseID 확정(Manifest 고정) → 스테이징 검증 → 승인 후 운영 배포 순서로 제어한다.

### 5) 아티팩트(산출물) 규칙: 불변/재현 가능해야 함

- 아티팩트는 커밋 SHA 또는 ReleaseID 기반 경로로 저장하여 덮어쓰기를 금지한다.
- 운영 배포 시 재빌드가 아니라 스테이징에서 검증한 동일 아티팩트를 그대로 사용한다.
- 권장 저장 규칙(예시)
    - s3://<bucket>/releases/<service>/<commit-sha>.zip
    - 또는 s3://<bucket>/releases/<release-id>/<service>.zip

### 6) 시크릿/.env 관리 규칙

- .env는 레포지토리에 포함하지 않고, 배포 단계에서만 주입한다.
- 시크릿은 운영 배포를 AWS CodeDeploy에서 관리하므로 AWS Secrets Manager를 통해 배포 시 자동으로 주입시키려 한다.
- 원칙
    - 환경별(dev/prod) 값이 섞이지 않도록 분리한다.
    - 변경 이력 추적 및 롤백 가능성이 확보되어야 한다(최소 이전 값으로 되돌릴 수 있는 구조).

### 7) 검증(배포 성공 기준)과 실패 대응(중단/롤백)

- 배포 성공 기준은 프로세스 기동이 아니라 헬스체크 + 최소 기능 검증(스모크 테스트)까지 포함한다.
- CodeDeploy 훅(예: ValidateService) 단계에서 검증 실패 시
    - 배포 중단
    - 자동 롤백(또는 트래픽 전환 방지)
    - 배포 실패 알림 및 원인 로그 확보
- 롤백은 ReleaseID 기반으로 이전 검증된 조합을 즉시 재배포할 수 있어야 한다.

### 8) 배포 동시성/승인 통제

- 운영 배포는 동시에 2개 이상 실행되지 않도록 제한한다(동시 배포 금지).
- 운영 배포는 승인자를 명확히 남긴다(누가 승인했고, 무엇을 배포했는지 추적 가능).

## 3-1. 서비스 레포 CI 스크립트 명세

### 목적

- 서비스 레포는 “배포 실행”을 하지 않고, 배포 가능한 산출물(zip)을 만들어 S3에 업로드한다.

### 트리거(예시)

- dev/main 브랜치 PR merge 시 실행

### 산출물 규칙

- 산출물: `<commit-sha>.zip`
- 업로드 경로 예시: `s3://<bucket>/releases/<service>/<commit-sha>.zip`
- 주의: `.env`(시크릿)는 zip에 포함하지 않는다.
- CI 문서에서 작성한 대로 진행한다.

## 3-2. Cloud 레포 스테이징 배포 스크립트 명세

### 목적

- Release Manifest(조합 고정 파일)를 기준으로 스테이징에 배포하고 최소 검증(헬스체크 및 스모크 테스트)을 수행한다.

### 트리거

- Release Manifest 파일 변경 시 자동 실행

### 스테이징 배포 흐름

1. Manifest에서 배포할 S3 zip 경로를 읽음
2. CodeDeploy로 스테이징 배포 실행
3. 배포 후 헬스체크(2xx) 확인
4. 성공/실패 결과 기록(로그)

### GitHub Actions 예시(Cloud 레포: 스테이징 배포)

```yaml
name: deploy-staging
on:
  push:
    paths:
      - "manifests/staging/*.yml"

concurrency:
  group: staging-deploy
  cancel-in-progress: false

jobs:
  deploy_staging:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Detect changed manifest
        id: mf
        run: |
          git fetch --no-tags --prune --depth=2 origin ${{ github.ref_name }}
          CHANGED=$(git diff --name-only HEAD~1 HEAD | grep '^manifests/staging/.*\.yml$' | head -n 1)
          if [ -z "$CHANGED" ]; then
            echo "No manifest changed" && exit 1
          fi
          echo "path=$CHANGED" >> $GITHUB_OUTPUT

      - name: Install yq
        run: |
          YQ_VERSION=v4.44.3
          sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_amd64
          sudo chmod +x /usr/local/bin/yq

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Deploy all services from manifest (staging)
        env:
          MANIFEST: ${{ steps.mf.outputs.path }}
        run: |
          echo "Manifest=$MANIFEST"
          
          # 서비스 키 목록 (frontend/backend/ai)
          for SVC in backend ai frontend; do
					  ARTIFACT_URI=$(yq -r ".services.${SVC}.artifact" "$MANIFEST")
					  if [ "$ARTIFACT_URI" = "null" ] || [ -z "$ARTIFACT_URI" ]; then
					    echo "Missing artifact for service=$SVC in $MANIFEST"
					    exit 1
					  fi

            BUCKET=$(echo "$ARTIFACT_URI" | sed -E 's|s3://([^/]+)/.*|\1|')
            KEY=$(echo "$ARTIFACT_URI" | sed -E 's|s3://[^/]+/||')

            # 서비스별 CodeDeploy app / staging deployment group 매핑
            case "$SVC" in
              backend) APP="backend"; DG="backend-stg" ;;
              ai)      APP="ai";      DG="ai-stg" ;;
              frontend)APP="frontend";DG="frontend-stg" ;;
              *) echo "Unknown service: $SVC" && exit 1 ;;
            esac

            echo "Deploy $SVC -> app=$APP group=$DG s3=$BUCKET/$KEY"

						DEPLOY_ID=$(aws deploy create-deployment \
						  --application-name "$APP" \
						  --deployment-group-name "$DG" \
						  --deployment-config-name CodeDeployDefault.AllAtOnce \
						  --s3-location "bucket=$BUCKET,bundleType=zip,key=$KEY" \
						  --query "deploymentId" --output text)
						
						echo "deploymentId=$DEPLOY_ID"
						aws deploy wait deployment-successful --deployment-id "$DEPLOY_ID"
          done
```

## 3-3. Cloud 레포 운영 배포 명세(Blue/Green + 승인)

### 목적

- 스테이징에서 검증된 동일 조합을 “승인 후” 운영에 배포한다(Continuous Delivery).

### 트리거(예시)

- 운영 배포는 자동이 아니라 수동 승인(workflow_dispatch)으로 실행

### 운영 배포 핵심 차이(스테이징과 다른 점)

- 배포 방식: CodeDeploy Blue/Green
- 성공 기준: 배포 완료 + 헬스체크 통과 후 트래픽 전환
- 실패 시: 트래픽 전환하지 않고 자동 롤백(원복)

### GitHub Actions 예시(Cloud 레포: 운영 배포)

```yaml
name: deploy-production
on:
  workflow_dispatch:
    inputs:
      manifest:
        description: "production manifest path (e.g. manifests/production/Release-20260111-01.yml)"
        required: true

concurrency:
  group: production-deploy
  cancel-in-progress: false

jobs:
  deploy_prod:
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Install yq
        run: |
          YQ_VERSION=v4.44.3
          sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_amd64
          sudo chmod +x /usr/local/bin/yq

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Deploy all services from manifest (production)
        env:
          MANIFEST: ${{ inputs.manifest }}
        run: |
          for SVC in backend ai frontend; do
					  ARTIFACT_URI=$(yq -r ".services.${SVC}.artifact" "$MANIFEST")
					  if [ "$ARTIFACT_URI" = "null" ] || [ -z "$ARTIFACT_URI" ]; then
					    echo "Missing artifact for service=$SVC in $MANIFEST"
					    exit 1
					  fi
            BUCKET=$(echo "$ARTIFACT_URI" | sed -E 's|s3://([^/]+)/.*|\1|')
            KEY=$(echo "$ARTIFACT_URI" | sed -E 's|s3://[^/]+/||')

            case "$SVC" in
              backend) APP="backend"; DG="backend-prod" ;;
              ai)      APP="ai";      DG="ai-prod" ;;
              frontend)APP="frontend";DG="frontend-prod" ;;
              *) echo "Unknown service: $SVC" && exit 1 ;;
            esac

            DEPLOY_ID=$(aws deploy create-deployment \
						  --application-name "$APP" \
						  --deployment-group-name "$DG" \
						  --deployment-config-name CodeDeployDefault.AllAtOnce \
						  --s3-location "bucket=$BUCKET,bundleType=zip,key=$KEY" \
						  --query "deploymentId" --output text)
						
						echo "deploymentId=$DEPLOY_ID"
						aws deploy wait deployment-successful --deployment-id "$DEPLOY_ID"
          done
```

## 3-4. CodeDeploy 설정 파일(appspec.yml)

- CodeDeploy는 배포 zip 루트에 `appspec.yml`이 있어야 한다.
- hooks는 “배포 후 기동 + 헬스체크” 정도만 최소로 둔다.

```yaml
version: 0.0
os: linux

files:
  - source: /
    destination: /home/ubuntu/app # app 대신 각 서버에 맞게 frontend or backend or fastapi

hooks:
  ApplicationStop:
    - location: scripts/stop.sh
      timeout: 60
      runas: ubuntu
  ApplicationStart:
    - location: scripts/start.sh
      timeout: 120
      runas: ubuntu
  ValidateService:
    - location: scripts/healthcheck.sh
      timeout: 60
      runas: ubuntu
```

## 3-5. stop.sh, start.sh, healthcheck.sh

### Backend

- stop.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/backend"
PID_FILE="$APP_DIR/app.pid"

echo "[backend-stop] stopping..."

if [ -f "$PID_FILE" ]; then
  PID="$(cat "$PID_FILE" || true)"
  if [ -n "${PID:-}" ] && kill -0 "$PID" 2>/dev/null; then
    kill "$PID" || true
    for i in {1..20}; do
      if kill -0 "$PID" 2>/dev/null; then
        sleep 1
      else
        break
      fi
    done
  fi
  rm -f "$PID_FILE"
fi

# 혹시 pid 파일이 없거나 꼬였을 때를 위한 보수적 정리
pkill -f "java.*backend.*\.jar" || true

echo "[backend-stop] done"
```

- start.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/backend"
JAR_PATH="$APP_DIR/app.jar"
LOG_FILE="$APP_DIR/app.log"
PID_FILE="$APP_DIR/app.pid"

echo "[backend-start] starting..."

if [ ! -f "$JAR_PATH" ]; then
  echo "[backend-start] ERROR: missing $JAR_PATH"
  exit 1
fi

nohup java -jar "$JAR_PATH" >> "$LOG_FILE" 2>&1 &
echo $! > "$PID_FILE"

echo "[backend-start] pid=$(cat "$PID_FILE")"
```

- healthcheck.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE="http://127.0.0.1:8080"

HEALTH_URL="${BASE}/actuator/health"

SMOKE_URLS=(
  "${BASE}/api/ping"
  "${BASE}/api/version"
)

SMOKE_EXPECTS=(
  "pong"
  "" 
)

MAX_RETRY=30
SLEEP_SEC=2

echo "[backend-validate] health check: $HEALTH_URL"

# ===== 1) Health check (ready) =====
for i in $(seq 1 "$MAX_RETRY"); do
  code="$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL" || true)"
  if [ "$code" = "200" ]; then
    echo "[backend-validate] health OK"
    break
  fi

  if [ "$i" = "$MAX_RETRY" ]; then
    echo "[backend-validate] health FAIL (code=$code)"
    exit 1
  fi

  sleep "$SLEEP_SEC"
done

# ===== 2) Smoke tests =====
echo "[backend-validate] smoke tests..."

idx=0
for url in "${SMOKE_URLS[@]}"; do
  expect="${SMOKE_EXPECTS[$idx]}"
  idx=$((idx+1))

  echo "[backend-validate] smoke -> $url"

  resp="$(curl -sS -m 3 -w "\n%{http_code}" "$url" || true)"
  body="$(echo "$resp" | sed '$d')"
  code="$(echo "$resp" | tail -n 1)"

  if [[ "$code" != 2* ]]; then
    echo "[backend-validate] smoke FAIL: $url (code=$code)"
    exit 1
  fi

  if [ -n "$expect" ] && ! echo "$body" | grep -q "$expect"; then
    echo "[backend-validate] smoke FAIL: $url (missing expect='$expect')"
    exit 1
  fi

  echo "[backend-validate] smoke OK: $url"
done

echo "[backend-validate] ALL OK"
exit 0
```

### AI

- stop.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/ai"
PID_FILE="$APP_DIR/app.pid"

echo "[ai-stop] stopping..."

if [ -f "$PID_FILE" ]; then
  PID="$(cat "$PID_FILE" || true)"
  if [ -n "${PID:-}" ] && kill -0 "$PID" 2>/dev/null; then
    kill "$PID" || true
    for i in {1..20}; do
      if kill -0 "$PID" 2>/dev/null; then
        sleep 1
      else
        break
      fi
    done
  fi
  rm -f "$PID_FILE"
fi

pkill -f "gunicorn.*uvicorn" || true
pkill -f "uvicorn" || true

echo "[ai-stop] done"

```

- start.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/ai"
LOG_FILE="$APP_DIR/app.log"
PID_FILE="$APP_DIR/app.pid"

echo "[ai-start] starting..."

cd "$APP_DIR"

# 전제: 번들에 venv가 포함되어 있거나, 인스턴스에 의존성 설치가 이미 끝났다고 가정
# BeforeInstall/AfterInstall 훅에서 pip install 처리
nohup gunicorn -k uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --workers 2 \
  "main:app" >> "$LOG_FILE" 2>&1 &

echo $! > "$PID_FILE"
echo "[ai-start] pid=$(cat "$PID_FILE")"
```

- healthcheck.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE="http://127.0.0.1:8000"

HEALTH_URL="${BASE}/health"

SMOKE_URLS=(
  "${BASE}/api/ping"
)

SMOKE_EXPECTS=(
  "pong"
)

MAX_RETRY=30
SLEEP_SEC=2

echo "[ai-validate] health check: $HEALTH_URL"

# 1) Health
for i in $(seq 1 "$MAX_RETRY"); do
  code="$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL" || true)"
  if [ "$code" = "200" ]; then
    echo "[ai-validate] health OK"
    break
  fi

  if [ "$i" = "$MAX_RETRY" ]; then
    echo "[ai-validate] health FAIL (code=$code)"
    exit 1
  fi

  sleep "$SLEEP_SEC"
done

# 2) Smoke
echo "[ai-validate] smoke tests..."

idx=0
for url in "${SMOKE_URLS[@]}"; do
  expect="${SMOKE_EXPECTS[$idx]}"
  idx=$((idx+1))

  echo "[ai-validate] smoke -> $url"

  resp="$(curl -sS -m 3 -w "\n%{http_code}" "$url" || true)"
  body="$(echo "$resp" | sed '$d')"
  code="$(echo "$resp" | tail -n 1)"

  if [[ "$code" != 2* ]]; then
    echo "[ai-validate] smoke FAIL: $url (code=$code)"
    exit 1
  fi

  if [ -n "$expect" ] && ! echo "$body" | grep -q "$expect"; then
    echo "[ai-validate] smoke FAIL: $url (missing expect='$expect')"
    exit 1
  fi

  echo "[ai-validate] smoke OK: $url"
done

echo "[ai-validate] ALL OK"
exit 0
```

### Frontend

- stop.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/frontend"
PID_FILE="$APP_DIR/app.pid"

echo "[fe-stop] stopping..."

if [ -f "$PID_FILE" ]; then
  PID="$(cat "$PID_FILE" || true)"
  if [ -n "${PID:-}" ] && kill -0 "$PID" 2>/dev/null; then
    kill "$PID" || true
    for i in {1..20}; do
      if kill -0 "$PID" 2>/dev/null; then
        sleep 1
      else
        break
      fi
    done
  fi
  rm -f "$PID_FILE"
fi

pkill -f "node.*server\.js" || true
echo "[fe-stop] done"
```

- start.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/home/ubuntu/frontend"
LOG_FILE="$APP_DIR/app.log"
PID_FILE="$APP_DIR/app.pid"

echo "[fe-start] starting..."

cd "$APP_DIR"

if [ ! -f "$APP_DIR/server.js" ]; then
  echo "[fe-start] ERROR: missing $APP_DIR/server.js (standalone output expected)"
  exit 1
fi

nohup node "$APP_DIR/server.js" >> "$LOG_FILE" 2>&1 &
echo $! > "$PID_FILE"
echo "[fe-start] pid=$(cat "$PID_FILE")"
```

- healthcheck.sh

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE="http://127.0.0.1:3000"

HEALTH_URL="${BASE}/"

SMOKE_URLS=(
  "${BASE}/api/health"
)

SMOKE_EXPECTS=(
  "ok"
)

MAX_RETRY=30
SLEEP_SEC=2

echo "[fe-validate] health check: $HEALTH_URL"

# 1) Health
for i in $(seq 1 "$MAX_RETRY"); do
  code="$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL" || true)"
  if [ "$code" = "200" ] || [ "$code" = "301" ] || [ "$code" = "302" ]; then
    echo "[fe-validate] health OK (code=$code)"
    break
  fi

  if [ "$i" = "$MAX_RETRY" ]; then
    echo "[fe-validate] health FAIL (code=$code)"
    exit 1
  fi

  sleep "$SLEEP_SEC"
done

# 2) Smoke
echo "[fe-validate] smoke tests..."

idx=0
for url in "${SMOKE_URLS[@]}"; do
  expect="${SMOKE_EXPECTS[$idx]}"
  idx=$((idx+1))

  echo "[fe-validate] smoke -> $url"

  resp="$(curl -sS -m 3 -w "\n%{http_code}" "$url" || true)"
  body="$(echo "$resp" | sed '$d')"
  code="$(echo "$resp" | tail -n 1)"

  if [[ "$code" != 2* ]]; then
    echo "[fe-validate] smoke FAIL: $url (code=$code)"
    exit 1
  fi

  if [ -n "$expect" ] && ! echo "$body" | grep -q "$expect"; then
    echo "[fe-validate] smoke FAIL: $url (missing expect='$expect')"
    exit 1
  fi

  echo "[fe-validate] smoke OK: $url"
done

echo "[fe-validate] ALL OK"
exit 0
```