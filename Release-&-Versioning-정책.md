# 1. 공통 버저닝 정책

# 2. FE 자동 버저닝

> BizKit FE 저장소에서 적용되는 **버전 자동관리 규칙**, **브랜치별 릴리즈 정책**, **pre-release 정책**, 그리고 **커밋 메시지 기여 규칙**을 정의
> 

## **2.1 버전 관리 체계**

Semantic Versioning 2.0.0 기반 적용

```yaml
MAJOR.MINOR.PATCH
```

- **MAJOR** — 호환성 깨짐(Breaking Change) 포함 변경
- **MINOR** — 기능 추가 (Backward compatible)
- **PATCH** — 버그 수정 및 성능 개선

## **2.2 자동 릴리즈 시스템**

**릴리즈는 semantic-release에 의해 자동 수행**

- 버전 계산
- GitHub Release 생성
- CHANGELOG.md 업데이트
- package.json version 업데이트
- Git Tag push

## **2.3 브랜치 릴리즈 모델**

현재 프로젝트는 **Dual Release Model**을 적용함

| **Branch** | **용도** | **Version 타입** |
| --- | --- | --- |
| main | 안정 배포 용 | MAJOR.MINOR.PATCH |
| develop | 개발/사전 배포 용 | MAJOR.MINOR.PATCH-dev.N |

## 2.4 커밋 메시지 별 버전 영향

| **type** | **의미** | **버전 영향** |
| --- | --- | --- |
| feat | 기능 추가 | MINOR |
| fix | 버그 수정 | PATCH |
| perf | 성능 향상 | PATCH |
| refactor | 내부 코드 변경 | No release (기본) |
| chore | 빌드/배포 관련 작업 | No release (기본) |
| docs | 문서 변경 | No release |
| test | 테스트 추가/수정 | No release |

## 2. 5. **Breaking Change 정책**

Breaking Change란 Major 버전 증가를 말함.

1. 느낌표 사용

```yaml
feat!: API 변경
```

2. 설명 섹션 사용

```yaml
feat: API 수정

BREAKING CHANGE: 기존 login API 삭제됨
```