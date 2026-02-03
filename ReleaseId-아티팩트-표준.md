# ReleaseID / 아티팩트 표준 (Semantic Versioning 기반)

> 목적: 배포/롤백의 단일 기준 키를 ReleaseID로 통일하고, 운영자가 “무엇을 어디서 어떻게 되돌릴지”를 ReleaseID 하나로 판단 가능하게 만든다.
> 
> 
> 범위: FE/BE/AI 공통 + S3 저장 규칙 + 불변성(immutable) 규칙 + manifest(추적) 정의
> 

---

## 1. 용어 정의

- **ReleaseID**
    - semantic-release가 생성하는 Git Tag(`vX.Y.Z`) 또는 동일 의미의 버전 문자열
    - 운영에서 “배포/롤백/이력/대시보드”의 공통 키로 사용
- **Release Artifact**
    - “배포 가능한 단일 실행 번들”
    - ReleaseID 단위로 1개가 확정되며, 이후 변경(덮어쓰기) 금지

---

## 2. 표준 목표

- ReleaseID가 **배포 가능한 단 하나의 식별자**가 된다.
- 운영 시점에 “이전 정상 버전”의 기준이 **ReleaseID 하나**로 단순해진다.
- 동일 ReleaseID는 단 한 번만 발행(publish)된다 → **불변(immutable) 아티팩트 운영**.
- “무엇이 배포되었는지(what) / 어디서 만들었는지(where) / 무엇을 근거로 롤백하는지(rollback key)”를 한 번에 확인 가능해야 한다.

---

## 3. ReleaseID 생성 규칙

- ReleaseID는 **semantic-release가 생성하는 Git Tag(`vX.Y.Z`)**를 단일 기준으로 한다.
- 원칙
    - 동일 ReleaseID는 **단 한 번만 발행(publish)** 된다.
    - 릴리즈가 발행되지 않은 커밋은 `releases/` 영역에 아티팩트를 만들지 않는다(rollback 대상 아님).
    - ReleaseID는 “문서/대시보드/배포이력/아티팩트 경로”의 공통 키로 사용한다.

---

## 4. 테스트/빌드 책임 분리

### 4.1 CI(PR)

- 목적: 빠른 피드백(단위 테스트/정적 분석)
- 결과: 배포 기준 아님(롤백 키로 사용하지 않음)

### 4.2 CD(merge)

- semantic-release로 버전 결정 및 Tag 생성
- **단 한 번 빌드**하여 Release Artifact 생성
- 성공 시 `releases/`에 업로드하고 배포한다

### 4.3 불변 조건

- `releases/<component>/<ReleaseID>/...`의 아티팩트는 **배포/롤백 기준**이며, 생성 이후 변경되지 않는다.

---

## 5. Release Artifact 정의

> 실제 운영/스크립트/디렉토리 구조와 “파일명 규칙”은 반드시 일치해야 한다.
> 
- FE: `bizkit-fe-<ReleaseID>.tar.gz`
- BE: `bizkit-be-<ReleaseID>.jar`
- AI: `bizkit-ai-<ReleaseID>.tar.gz`

### 5.1 호스트(EC2) 기준 배치 원칙

- FE/BE/AI는 공통적으로 아래 구조를 따른다.
    - `/home/ubuntu/artifact/<component>/releases/<ReleaseID>/...`
    - `/home/ubuntu/artifact/<component>/current -> .../releases/<ReleaseID>`
    - `/home/ubuntu/artifact/<component>/.current_version`

---

## 6. Manifest(추적 단위) 표준

- 목적: “이 Release Artifact가 어디서/무엇으로 만들어졌는지”를 기록하여 추적성을 확보한다.
- 파일명: `manifest.json`
- 권장 필드
    - component: `fe | be | ai`
    - stage: `dev | prod`
    - releaseId: `vX.Y.Z`
    - git:
        - repository
        - commitSha
        - tag
    - build:
        - buildTime
        - toolchain(node/java/python)
    - artifact:
        - filename
        - sizeBytes
        - sha256

---

## 7. S3 저장 규칙(배포/롤백 기준)

### 7.1 releases(불변, 롤백 키)

- `artifacts/<stage>/releases/<component>/<ReleaseID>/<artifact>`
- `artifacts/<stage>/releases/<component>/<ReleaseID>/manifest.json`

### 7.2 codedeploy bundle(배포 트리거용)

- `artifacts/<stage>/codedeploy/<component>/<ReleaseID>/bundle-<runId>.zip`
- bundle 내부 포함
    - appspec.yml
    - hooks/
    - ReleaseID/다운로드 정보

---

## 8. 불변성(Immutable) 규칙

- `releases/<component>/<ReleaseID>/...`는 생성 후 **덮어쓰기 금지**
- 파이프라인은 업로드 전에 S3 객체 존재 여부를 확인한다.
    - 이미 존재하면 **실패 처리**(중복 발행 방지)
- “배포는 언제든 재시도 가능”하지만,
    - “Release Artifact 자체는 변하지 않는다”를 원칙으로 한다.

---

## 9. 운영 관점 체크리스트

- [ ]  ReleaseID는 Git Tag로 남아있는가?
- [ ]  S3 releases에 `<ReleaseID>` 경로가 존재하는가?
- [ ]  `manifest.json`이 있고, commitSha/sha256로 추적 가능한가?
- [ ]  EC2의 `current` 링크와 `.current_version`이 ReleaseID와 일치하는가?
- [ ]  롤백 스크립트가 기대하는 “파일명/디렉토리 규칙”과 실제가 일치하는가?

---