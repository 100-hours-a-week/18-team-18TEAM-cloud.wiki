 # 1. IaC 도입 배경

BizKit은 핵심 기능인 **명함첩 검색**과 **전체 사용자 검색**에서 다음과 같은 요구사항을 가짐.

| **기능** | **특성** | **요구사항** |
| --- | --- | --- |
| 명함첩 검색 | 조회 중심(READ), 업무 시간대 집중 사용 | 응답 지연 최소화 |
| 전체 사용자 검색 | 동시 연결 증가, 장기 커넥션 유지 | 동시 사용자 증가에도 안정적 |
- **확장성**: 피크 트래픽 구간에서 인스턴스를 수평 확장할 수 있어야 함
- **가용성**: 인프라 장애 시 빠르게 복구 가능한 구조
- **신뢰성**: 롤백이 쉽고 변경 이력을 추적할 수 있어야 함

> 특히 업무 시간대 트래픽 집중은 “스케일 아웃을 전제로 한 인프라 확장과 안정적 재현성”을 요구
> 

## 1.1 IaC 도입 이유

**1. 멱등성 문제**

명령형 스크립트(shell, AWS CLI 등)는 실행 순서와 횟수에 따라 결과가 달라져 수평 확장 시 문제가 발생

- 중복 실행 → 리소스 생성 실패
- 일부 실패 시 중단 → 상태 일관성 깨짐
- 재실행 시 side-effect 발생

> IaC 중 선언형 도구는 최종 상태를 정의하고 도구가 reconcile을 수행하기 때문에 “N개를 확장하면 실제로 N개의 인스턴스가 안정적으로 존재하는 상태”가 보장됨.
> 
1. **인력 규모 및 운영 관리성**
    
    초기 배포/인프라 담당 인력은 **2명**이었고, 명령형 방식은 다음과 같은 문제 발생
    
    - 누가 언제 변경했는지 추적 불가
    - PR 기반 리뷰 부재
    - 롤백 불가 혹은 재현 불가
    - 환경별 스크립트 드리프트 발생
    
    > 운영 리스크 감소와 장애 대응 속도 향상
    > 

## 1.2 선언형 도구 도입 이유

### **1.2.1 환경적 조건**

당시 BizKit은 다음 조건 하에서 운영되었다:

- **특정 클라우드 종속 방지**
    - 현재 AWS를 사용하지만, 서비스 특성상 향후 **AI inference workload**가 클라우드별로 분리될 가능성 존재
    - AI 모델은 자체 호스팅 방식이 아니지만, GPU 활용이 필요해질 경우 GCP로 이전하는 전략 고려
    - 따라서 **멀티클라우드 활용 가능성이 열려 있는 상태**

즉 IaC 도구는 다음 조건을 충족해야 했다:

> “멀티클라우드를 지원하는 선언형 도구일 것”
> 

### 1.2.2 도구 비교 및 선택 기준

**“멀티클라우드를 지원하는 선언형 도구일 것”이라는 기준을 토대로 Pulumi와 Terraform을 비교**

- **Pulumi**
    - TypeScript/Python과 같은 일반 언어 기반으로 높은 표현력을 가짐
    - 하지만, 명령형 흐름, 조건/반복 기반 실행, side-effect 발생 가능성이 있음
    - 초기 IaC 도입 팀에는 과도한 복잡성을 가질 것이라 판단
- **Terraform**
    - HCL 기반 선언형 DSL을 제공
    - 코드 실행 흐름을 고려하지 않아도 되고 인프라 상태가 직관적으로 표현
    - 이로 인해 side-effect 사이드 이팩트 발생 가능성을 줄일 수 있다는 점에서 IaC 도입 초기 팀에 적합하다고 판단하여 Terraform을 선택

# 2. IaC 개요

## 2.1 디렉토리 구조

```yaml
terraform/
└── envs/
    └── dev/
    └──prod/

└── modules/
    └── sg/
		    ├── main.tf
		    ├── outputs.tf
		    └── variables.tf
		└── compute/
		└── ...

└── globals/
	  └── network/
	       ├── provider.tf
	       ├── subnet.tf
	       ├── outputs.tf
	       └── terraform.tfstate
```

## 2.2 Terraform 설계 원칙

### 2.2.1 공통 요소는 globals 에서 관리

- 글로벌 단위에서 단 한 번만 존재해야 하는 리소스는 globals/ 디렉터리에서 정의
- 현재 VPC는 환경 별로 구분되지 않기 때문에, VPC/Subnet/IGW/RT는 globals에 정의

### 2.2.2 Module 기반 추상화

- 주요 리소스는 module로 추상화하고, 환경별에서는 해당 모듈에 변수만 주입하는 방식으로 다음을 달성하고자 함
- **구조 일관성 유지**
    
    (환경이 늘어나도 동일한 아키텍처를 유지)
    
- **확장 시 복제 비용 최소화**
    
    (prod 복제를 위해 모듈 호출만 추가하면 됨)
    
- **환경 간 drift 방지**
    
    (스크립트 복사로 인해 dev/prod가 달라지는 문제 제거)
    

### 2.2.3 환경별 (State 분리) 전략

- 각 환경은 **별도의 state**를 가짐
    - 환경 간 영향을 제거 (실험 → 장애 전파 방지)
    - 롤백 및 배포 단위 분리
    - 환경별 스펙 분리 가능 (예: RDS size, instance count 등)
    - 운영/검증/릴리즈 flow와 자연스럽게 맞음
- tfvars 로 환경에 따른 값을 주입

## 2.2 네이밍 규칙

```yaml
{project}-{env}-{component}-{role}
```

## 2.3 Module interface 규칙

- 모듈은 Input(variables)과 Output(returns) 두 인터페이스로 구성

```yaml
modules/{component}/
  ├── main.tf
  ├── variables.tf
  └── outputs.tf
```

### **2.3.1 모듈 설계 원칙**

1. 모듈은 항상 [variables.tf](http://variables.tf/) + outputs.tf를 가진다
2. 모듈 간 의존성은 리소스를 직접 참조하지 않고 output을 통해 연결
3. 환경별 차이는 input 값으로만 표현
4. 민감정보는 output으로 노출하지 않음
5. output 이름/타입은 안정성 유지

### 2.3.2 Input 규칙

- 네이밍 규칙: snake_case 사용
- 타입/기본값 규칙
    - **필수값**: type만 지정하고 default는 주지 않음
    - **선택값**: 적절한 default 제공
- 민감값(sensitive)은 output으로 다시 내보내지 않기

### 2.3.3 Output 규칙

- 네이밍 규칙: snake_case 사용
- 리소스를 직접 참조하지 않음 (interface만 제공)
- module 연결은 반드시 output을 통해 수행

# 3. **외부 리소스 연결 전략**

- Bizkit 서비스는 단일 VPC 내부에 개발/운영 환경을 통합 구성하며, 환경 간 분리를 Subnet 및 Security Group을 통해 수행.
- 서비스 초기 단계에서 리소스 간 통신 지연 최소화를 위해 단일 AZ 기반으로 구성.

## 3.1 기존 리소스와의 연결

- `import` 를 통해 이미 AWS 콘솔에서 만들었던 리소스를 재생성하지 않고, Terraform 관리하에 연결
- 기존 리소스를 Terraform state에 연결하고, 이후 Terraform이 해당 리소스를 상태 파일을 기반으로 관리하도록 전환

## 3.2 backend 서버 구축

- Terraform의 동작 특성상 “현재 인프라의 상태”는 terraform.tfstate 파일을 기준으로 수행
- 이 상태 파일은 절대 Git에 포함시키지 않으며, 로컬에 둘 경우 문제가 발생
    - 상태 파일 로컬 관리 시 발생하는 문제
        - 개발자마다 서로 다른 state 기준 작업
        - 팀 작업 시 동시 apply로 인프라 상태 불일치 가능

> **S3 + DynamoDB backend 사용을 통한 Terraform 상태 중앙 집중식 관리**
> 

### **3.2.1 S3 버킷**

- 버킷명: bizkit-terraform-state
- 주요 역할:
    - 환경별 state 파일 저장
    - 백업 및 versioning 지원
- **하나의 버킷에서 key 기반으로 환경 구분을 수행**
- 이를 통해 상태 파일의 공통 저장소를 구축하고 상태 일관성을 유지
- 또한, S3 버전 관리를 통해 백업/버전 관리가 AWS에서 자동으로 보장

### 3.2.2. DynamoDB 테이블

- 테이블명: bizkit-terraform-lock
- Terraform은 동시에 두 명이 terraform apply 하면 안됌.
- 이를 방지하기 위해 DynamoDB를 사용하여, Terraform 실행 시 DynamoDB를 통해 락을 검.
- 이를 통해 동시 apply 방지하고 상태 깨짐 방지하여  IaC 안정성 높임.

## **3.3 sensitive.auto.tfvars 와의 조합**

- Terraform의 코드 레벨에서는 변수와 타입을 정의
- 실제 값은 환경에 따라 달라지지만, 이 값은 환경마다 다르고 민감하거나 자주 변경되는 값이라 코드로 관리가 어려움
- `*.auto.tfvars 파일`
    - terraform plan/apply 시 로딩되며, 환경별 상태만 다르게 유지할 수 있음
    - 민감 정보를 코드와 분리할 수 있음

# 4. 인프라 상태 관리

<img width="100%" alt="빅뱅 배포 인프라 아키텍처 drawio" src="https://github.com/user-attachments/assets/ea7a4e98-24ce-4141-bc8f-e83c51689bde" />


## **4.1. 네트워크 레이어 설계**

- Terraform 기반 IaC 전환 시, 네트워크 레이어는 가장 먼저 코드화되었으며 기존 인프라를 삭제하거나 재생성하지 않고 Terraform 관리하에 편입하는 방식으로 설계

### 4.1.1. 공통 모듈(globals/network)

- 공용 네트워크 자원(VPC, Subnet, Route)은 globals 레이어에서 단일로 관리
- VPC
    - 단일 글로벌 VPC 구조 사용
    - 모든 환경(dev/stg/prod)이 동일 VPC 내에서 동작
- subnet
    - 동일 VPC 내 Subnet을 환경 단위로 분리
    - 같은 VPC 내에서 CIDR을 나눠 공통 모듈에서 정의

### 4.1.2  **재사용 네트워크 컴포넌트**

- Security Group과 같이 환경마다 다르게 구성되거나 확장성이 필요한 컴포넌트는 modules 레이어로 추출
- security group, route table 등 정의

## 4.2. Compute 설계

- Compute 레이어는 서비스 중단 없이 기존 운영 환경을 IaC 기반으로 전환하기 위해 가장 리스크가 큰 영역으로 import 활용
- 이후 ASG/ALB 등으로 확장 가능한 기반 확보

### 4.2.1 적용 방식

- 기존 EC2를 `terraform import`로 state에 등록한 뒤, 동일 리소스를 선언형 코드로 맞추는 방식임
- 신규 EC2 생성(create)로 전환 시 중복 리소스/중단 리스크가 커서 import 우선 적용함

### 4.2.2 drift 최소화 전략

- 기존 EC2 설정을 그대로 사용하도록 구성함 (subnet/sg/ami/instance_type/key_name 등)
- AMI는 most_recent 방식 사용하지 않음
    - plan 시점 AMI 변경으로 인한 replace 위험 방지 목적임
- Instance Profile은 새로 만들지 않고 기존 값 유지함
    - IAM 리소스 추가 생성/권한 변경 리스크 최소화 목적임

### 4.2.3 구현 포인트

- `data.aws_instance.existing`으로 기존 EC2 속성 조회 후 모듈 입력값으로 그대로 주입함
- 결과적으로 dev compute는 “신규 생성”이 아니라 **기존 리소스의 관리 주체를 Terraform로 전환**하는 구조임

### 4.2.4 운영 원칙

- import 완료 후 `terraform plan`에서 create/replace가 없는 상태를 우선 확보함
- 의도된 변경만 남긴 뒤에만 apply 수행함 (무중단/리스크 최소화 목적임)