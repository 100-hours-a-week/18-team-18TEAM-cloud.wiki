# IAM 권한 구성 문서 (AWS 계정)

본 문서는 단일 AWS 계정에서 팀 구성원 권한을 **역할(Role) 기반**으로 표준화하기 위해 정의한 IAM 그룹 및 정책 구성을 설명

목표: **운영 안정성(실수/오남용 최소화)** 과 **개발 생산성(필요한 조회/디버깅 권한 제공)** 을 동시에 확보

<br>

**권한 비교 정리 (RBAC 기반)**

| **구분** | **grp-cloud (Cloud 엔지니어)** | **grp-developer (개발자)** |
| --- | --- | --- |
| 주요 목적 | 운영 변경 + 인프라 구성 관리 | 조회 + 디버깅 + 이미지 Pull |
| 변경 권한 | **가능** | **불가** |
| EC2/VPC/네트워크 | 생성/수정/삭제 가능 | 조회만 가능 |
| IAM | ReadOnly | 없음 |
| CloudWatch Metrics | ReadOnly | ReadOnly |
| CloudWatch Logs | ReadOnly | ReadOnly |
| Container Registry | Read + Pull | Read + Pull |
| 위험도 | 높음 (운영 영향) | 낮음 (조회 중심) |
| 운영 역할 | 인프라 운영/변경/장애 대응 | 애플리케이션 디버깅/분석 |
| 최소 구성원 | 소수 (2명) | 다수 (4명) |

---

<br>

## 1. 배경 및 원칙

### 1.1 팀 구성

| **구분** | 인원 | 역할 및 책임 |
| --- | --- | --- |
| Cloud 엔지니어 | 2명 | AWS 인프라 전반 운영/변경 담당 |
| Developer(FE/BE/AI) | 4명 | 애플리케이션 개발 및 장애 분석(로그/지표 확인) 
컨테이너 이미지 조회/다운로드 필요 |

### 1.2 설계 원칙

1. **역할 기반(Role-based) 권한**
    - 개인별 정책 부여가 아니라 **IAM Group 단위**로 권한을 부여하여 권한 드리프트를 방지
2. **최소 권한(Least Privilege) + 분리(Separation of Duties)**
    - 개발자는 “운영 변경”이 아니라 **조회/디버깅 중심 권한**만 부여
    - 운영 변경 권한은 Cloud 그룹에 집중
3. **운영 관측(Observability) 권한은 공통 제공**
    - 장애 대응/원인 분석을 위해 CloudWatch 로그/지표 조회 권한은 역할에 맞게 공통 제공

---

<br>

## 2. IAM 그룹 구조

- `grp-cloud` : 클라우드 엔지니어(운영/인프라 변경 담당)
- `grp-developer` : 개발자(서비스 조회/디버깅 및 컨테이너 이미지 조회/다운로드 중심)

---

<br>

## 3. grp-cloud (클라우드 엔지니어) 권한 구성

### 3.1 부여 정책 목록

- `PowerUserAccess`
- `SecurityAudit`
- `IAMReadOnlyAccess`
- `CloudWatchReadOnlyAccess`
- `CloudWatchLogsReadOnlyAccess`

### 3.2 정책별 목적 / 가능해지는 작업

1. **PowerUserAccess**
    
    **목적:** 운영자가 대부분의 AWS 리소스를 생성/수정/삭제할 수 있도록 허용
    
    **가능:** EC2/VPC/ALB/S3/ECS/EKS/CodeDeploy 등 인프라 및 서비스 리소스 운영 변경 전반
    
    **의도:** Cloud 엔지니어가 실제 운영 변경을 수행해야 하므로 광범위한 변경 권한을 제공
    
    **주의:** 매우 강한 권한이므로 멤버를 최소화하고, 변경 작업은 가급적 PR/런북 기반으로 수행
    
2. **SecurityAudit**
    
    **목적:** 보안 관점 구성 점검(감사/검토)을 위한 읽기 권한 제공
    
    **가능:** 보안 설정/리소스 구성을 조회하여 위험 요소(개방 SG, 과도한 정책 등) 식별
    
    **의도:** 운영 변경뿐 아니라 “현재 보안 상태 점검/감사”를 정기적으로 수행하기 위함
    
3. **IAMReadOnlyAccess**
    
    **목적:** IAM 사용자/그룹/역할/정책 구성의 조회 권한 제공
    
    **가능:** 누가 어떤 권한을 갖고 있는지, 어떤 Role/Policy가 존재하는지 확인
    
    **의도:** 권한 운영을 Cloud 팀이 책임지되, **변경(Write)**은 신중히 수행하기 위해 ReadOnly로 제한
    
4. **CloudWatchReadOnlyAccess**
    
    **목적:** 운영 지표/알람/대시보드 조회 권한 제공
    
    **가능:** 메트릭 확인, 알람 상태 확인, 대시보드 조회
    
    **의도:** 장애 탐지 및 성능 분석을 Cloud 팀이 수행할 수 있도록 함
    
5. **CloudWatchLogsReadOnlyAccess**
    
    **목적:** 운영 로그 조회 권한 제공
    
    **가능:** 로그 그룹/스트림 조회, 로그 검색 및 확인
    
    **의도:** 장애 분석 시 Cloud 팀이 로그 기반 트러블슈팅을 수행하기 위함
    

### 3.3 grp-cloud 권한 설계의 핵심 의도

- **운영 변경을 책임지는 역할**이므로 `PowerUserAccess`로 인프라 변경을 가능하게 함
- 단, IAM 변경은 사고 영향 범위가 매우 커서 **조회 권한만(`IAMReadOnlyAccess`)** 부여
- 운영 안정성을 위해 **관측(CloudWatch Logs/Metrics)** 권한을 포함하여 장애 대응을 표준화

---

<br>

## 4. grp-developer (개발자) 권한 구성

### 4.1 부여 정책 목록

- `AmazonEC2ReadOnlyAccess`
- `CloudWatchReadOnlyAccess`
- `CloudWatchLogsReadOnlyAccess`
- `AmazonEC2ContainerRegistryReadOnly`
- `AmazonEC2ContainerRegistryPullOnly`

> NOTE: ReadOnly와 PullOnly는 중복 영역이 있을 수 있으나, 운영 상 “조회 + Pull” 기능을 확실히 보장하기 위해 함께 포함했습니다.
> 
> 
> 향후 최소권한 재정리가 필요하면 하나로 통합 가능(아래 “개선 포인트” 참고).
> 

### 4.2 정책별 목적 / 가능해지는 작업

1. **AmazonEC2ReadOnlyAccess**
    
    **목적:** 인스턴스/네트워크 등 EC2 관련 리소스 조회 권한 제공
    
    **가능:** 인스턴스 상태 확인, 인스턴스 상세 정보 조회, SG/VPC 등 관련 구성 조회
    
    **의도:** 개발자가 배포 상태/인스턴스 헬스/서비스 구성을 “보기”만 할 수 있도록 제공
    
    **제한:** 생성/수정/삭제 불가(운영 변경은 Cloud 팀 담당)
    
2. **CloudWatchReadOnlyAccess**
    
    **목적:** 성능/장애 분석을 위한 메트릭/알람 조회
    
    **가능:** CPU/메모리/ALB 지표, 커스텀 메트릭, 알람 상태 확인
    
    **의도:** 개발자가 장애 원인 파악(증상 확인)을 빠르게 수행하도록 지원
    
3. **CloudWatchLogsReadOnlyAccess**
    
    **목적:** 애플리케이션 로그 조회(디버깅 필수)
    
    **가능:** 로그 그룹/스트림 조회 및 검색, 특정 시간대 로그 확인
    
    **의도:** 개발자는 코드 레벨 원인 분석을 위해 로그 접근이 필요하므로 “읽기 전용”으로 제공
    
4. **AmazonEC2ContainerRegistryReadOnly**
    
    **목적:** ECR 리포지토리/이미지 메타데이터 조회
    
    **가능:** 리포지토리 목록 확인, 이미지 태그/다이제스트 확인, 이미지 정보 조회
    
    **의도:** 개발자가 배포 대상 이미지가 무엇인지 확인하고, 버전/태그 확인을 할 수 있도록 함
    
5. **AmazonEC2ContainerRegistryPullOnly**
    
    **목적:** ECR에서 컨테이너 이미지 다운로드(Pull)
    
    **가능:** docker pull 등 이미지 다운로드
    
    **의도:** 개발/테스트 환경에서 이미지 기반 검증 또는 로컬 디버깅에 필요
    

### 4.3 grp-developer 권한 설계의 핵심 의도

- 개발자는 운영 인프라 변경이 아니라 **관측 + 확인 + 디버깅**이 주 역할
- 따라서 EC2/CloudWatch는 **조회 전용**, ECR은 **조회 + Pull**로 제한
- 운영 변경(생성/수정/삭제)은 Cloud 팀에 집중하여 **실수로 인한 장애 전파를 최소화**

---

<br>

## 5. 운영 가이드

### 5.1 권한 변경 원칙

- 정책 추가/변경은 반드시 Cloud 팀이 검토 후 적용
- 개인 사용자에게 직접 정책을 부여하는 방식은 지양(예외 상황만 허용)

### 5.2 개발자의 운영 변경 요청 흐름(예시)

1. 개발자가 로그/지표/EC2 상태 확인 후 필요한 변경 사항 정리
2. Cloud 팀에 변경 요청(작업 범위, 영향도, 롤백 포함)
3. Cloud 팀이 변경 수행 및 결과 공유