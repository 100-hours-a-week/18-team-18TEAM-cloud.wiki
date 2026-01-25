# 1. CI/CD 파이프라인

## 1.1 환경별 CI/CD 목표

| **환경** | **목적** | **검증 수준** |
| --- | --- | --- |
| dev | 개발 속도 및 통합 피드백 | 가볍고 빠른 검증 |
| prod | 운영 안정성 확보 | 강화된 검증 및 승인 기반 |

**CI (Continuous Integration)**: **빠른 검증 및 통합 피드백**

**CD (Continuous Deployment/Delivery)**: **실제 서버 반영 및 실행 검증**

- 현재 운영 환경(dev/prod) 모두 동일 파이프라인을 사용
- 하지만 dev가 **개발 속도 중심**, prod가 **운영 안정성 중심**이라는 목적 차이를 반영하여 향후 확장할 계획
- 확장할 요소
    - **Code Smell 분석**
    - **Unit Test**
    - **Integration Test**
    - **Coverage 측정**

## 1.2 운영 확장성과 안정성을 위한 CD 설계

- **배포 안정성 확보**
    - 배포 성공 판정
- **즉각적인 롤백 지원**
    - 실패 시 symlink 기반으로 이전 버전에 즉시 복귀
- **불변 아티팩트 저장**
    - 빌드 결과물은 버전별로 저장되고 수정되지 않음
- **환경 분리 및 재사용**
    - 런타임 ENV 주입

## 1.3 CI/CD 파이프라인
<img width=50% alt="caro 다이어그램-CI drawio" src="https://github.com/user-attachments/assets/c62bf4f5-5dec-457c-b8ba-aa610cd55101" />

---

<br>

# 2. CI

- FE CI 파이프라인의 목적은 배포용 산출물 생성이 아니라, PR 단위의 코드 검증(Code Validation) 에 초점을 둠.
- 이를 통해 운영 환경에 영향을 주지 않고 빠르게 품질을 확보하며, 병합 전에 검증 가능한 상태를 유지

## 2.1 역할

- 코드의 정적 품질 및 일관성 검증
- 빌드 가능 여부 검증
- 운영 환경의 실행 호환성 검증
    - CI 환경의 Node 버전은 운영 및 배포 환경과 동일하게 구성하여 환경 차이로 인한 실행 불일치 문제를 제거

> 즉, 병합 전 “실행 가능한 상태인지”를 보장
> 

## 2.2 트리거

- pull_request 이벤트 기반
    
    → 병합 전 코드 검증
    

## 2.3 도구

| **구성** | **역할** |
| --- | --- |
| pnpm | 빠른 설치 & deterministic 환경 |
| ESLint | 정적 코드 품질 검증 |
| Prettier | 코드 포맷 일관성 유지 |
| Build | 빌드 가능 여부 검증 |
| Test(비활성) | 향후 unit test 확장 여지를 보존 |
| Discord Webhook | 실패 시 알림 |

### 2.3.1 Lint & Formatting 도구

- 리뷰 이전 품질 일관성 확보 및 팀 내 스타일 논쟁 제거를 통해 리팩토링 비용 감소

## 2.4 리소스 최적화

### 2.4.1. 빌드 경량화 전략

- 패키지 설치 최적화 (pnpm + frozen lockfile)
- Node 환경에서 필요한 최소 빌드만 수행

### **2.4.2 Concurrency 적용**

```yaml
concurrency:
  group: fe-dev-ci-${{ github.head_ref || github.ref }}
  cancel-in-progress: true
```

- 동일 브랜치의 중복 CI 실행 방지 및 오래된 CI 취소
- 리소스 절약 및 queue blocking 방지

## 2.5 CI 파이프라인

- 현재 dev/prod 파이프라인은 동일한 검증 구성 요소를 사용
- 원래는 prod 환경에서 Code Smell 검증을 강화할 계획이었으나, Organization 보안 정책 상 관련 도구 연동 권한(Code Analysis / Code Quality Tool)이 부여되지 않아 적용하지 못한 상태
- 권한 확보 이후 다음 단계로 확장될 예정
    - dev: 기본 검증 (lint + build + unit test)
    - prod: 강화 검증 (lint + build + unit test + code smell + coverage)

```yaml
name: CI - DEV (FE)

on:
  pull_request:
    branches: [ "develop" ]

concurrency:
  group: fe-dev-ci-${{ github.head_ref || github.ref }}
  cancel-in-progress: true

env:
  APP_NAME: "BizKit-FE"
  APP_STAGE: "dev"

jobs:
  setup:
    runs-on: ubuntu-latest 
    timeout-minutes: 15

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set Up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "24"

      - name: Install pnpm
        run: npm install -g pnpm@9

      - name: Install Dependencies
        run: pnpm install --frozen-lockfile --prefer-offline

      - name: Lint Check 
        run: pnpm lint
        env:
          ESLINT_USE_FLAT_CONFIG: "false"

      - name: Prettier Check
        run: pnpm prettier
      
      - name: Test
        if: false
        env:
          NODE_ENV: "test"
        run: pnpm test -- --watch=false

      - name: Build
        run: pnpm build
      
      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          MESSAGE="FE Dev PR CI 실패
          Repo: \`${{ github.repository }}\`
          Branch: \`${{ github.head_ref || github.ref_name }}\`
          Workflow: \`${{ github.workflow }}\`
          Job: \`${{ github.job }}\`
          Author: \`${{ github.actor }}\`
          Stage: \`${APP_STAGE}\`
          링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"

          JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python3 -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')

          curl -X POST \
            -H "Content-Type: application/json" \
            -d "$JSON_MESSAGE" \
            "$DISCORD_WEBHOOK_URL"
```
---

<br>

# 3. CD

**과정: Build → Artifact → Release → Deploy → Healthcheck → Rollback → 서비스 반영**

## 3.1 Next.js의 환경 변수 런타임 주입

- 런타임 주입 방식은 환경이 달라도 아티팩트를 단일하게 유지할 수 있어, 재빌드 없이 배포 및 롤백이 가능
- 이 방식은 빌드는 불변, 환경은 가변이라는 원칙을 충족하며 구성 관리가 단순
- 환경 정보를 코드에 하드코딩하지 않기 때문에 **보안상 유리**
- 추가 환경 구성(e2e/stage)이 용이

## 3.2 버저닝 (Semantic Release)

- semantic-release를 통해 릴리즈 단위로 관리
- package.json의 version은 semantic-release 규칙에 따라 자동 증가
- S3 key 구조 역시 version을 기준으로 폴더가 구성
- semantic-release가 Git 태그/릴리즈/이슈/PR 등을 자동 관리하기 위해 GitHub Actions에 다음 권한을 부여
    - contents: write
    - issues: write
    - pull-requests: write

## 3.3 Build 아티팩트 생성 및 s3 업로드

- 빌드가 끝난 FE는 bizkit-fe-${VERSION}.tar.gz 형태의 **버전이 포함된 아카이브**로 S3의 releases 영역에 업로드

## 3.4 CodeDeploy를 이용한 배포

### 3.4.1 CodeDeploy 번들 생성

```yaml
•	appspec.yml
•	deploy-fe.sh
•	deploy/start.sh
•	deploy/stop.sh
•	deploy/validate.sh
•	deploy/env.sh 
```

- env.sh에는 RELEASE_ID와 ARCHIVE_URL (S3 presigned URL)를 저장
- CodeDeploy의 create-deployment를 호출해 배포를 트리거

### **3.4.2 appspec.yml과 Hook 순서**

```yaml
artifact/
 ├── releases/
 │     ├── 1.2.1/
 │     ├── 1.2.2/
 │     └── 1.2.3/
 ├── current -> releases/1.2.3/
 ├── .current_version
 └── backup/
```

**CodeDeploy는 appspec.yml을 기준으로 아래 순서로 스크립트를 실행**

| **단계** | 순서 | **역할** |
| --- | --- | --- |
| ApplicationStop | 1 | 기존 서비스 종료 (systemd stop) |
| ApplicationStart | 2 | 새 버전 artifact 반영 & 서비스 시작 |
| ValidateService | 3 | healthcheck & sanity test |
1. **deploy/stop.sh**
    - 실행 중인 FE 서비스 중지 (systemd 기반)
2. **deploy/start.sh → deploy-fe.sh**
    - env.sh에서 RELEASE_ID와 ARCHIVE_URL을 읽고, s3에서 아티팩트를 다운로드 ( /home/ubuntu/artifact/fe/bizkit-fe-${RELEASE_ID}.tar.gz 위치)
    - deploy-fe.sh ${RELEASE_ID}를 실행
    - 이전 버전 정보 (.current_version)을 읽고 tar 및 env 백업
    - 새 버전 tar를 releases/{RELEASE_ID}에 압축 해제
    - current symlink를 releases/{RELEASE_ID}로 업데이트
        
        → 항상 동일 경로(/home/ubuntu/artifact/fe/current)를 통해 실행
        
    - bizkit-fe.service를 재시작
    - 헬스 체크 수행
    - 실패 시, current를 이전 버전으로 되돌리고 서비스 재시작
3. **deploy/validate.sh**
    - 헬스 체크를 통한 검증

```yaml
name: CD - DEV (FE)

on:
  push:
    branches: ["develop"]

permissions:
  contents: write
  issues: write
  pull-requests: write
  
concurrency:
  group: fe-dev-cd-${{ github.ref }}
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-24.04
    timeout-minutes: 20

    env:
      APP_NAME: "bizkit-FE"
      APP_STAGE: dev

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Set Up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "24"

      - name: Install pnpm
        run: npm install -g pnpm@9

      - name: Install Dependencies
        run: pnpm install --frozen-lockfile --prefer-offline

      - name: Build
        run: pnpm build
    
      - name: Semantic Release (dev)
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: pnpm semantic-release

      - name: Read version from package.json
        id: ver
        shell: bash
        run: |
          set -euo pipefail
          
          VERSION=$(node -p "require('./package.json').version")
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Configure AWS Credentials (Access Key)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
    
      
      - name: Build FE Deploy Artifact
        shell: bash
        run: |
            set -euo pipefail
            VERSION=${{ steps.ver.outputs.value }}

            OUT_ARCHIVE="bizkit-fe-${VERSION}.tar.gz"
        
            tar \
                --exclude='.git' \
                -czf "$OUT_ARCHIVE" \
                .next \
                public \
                node_modules \
                package.json \
                pnpm-lock.yaml \
                next.config.* || {
                    echo "Failed to create archive" >&2
                    exit 1 
                }
            
            echo "OUT_ARCHIVE=$OUT_ARCHIVE"
            ls -al
            ls -al "$OUT_ARCHIVE"
            
            echo "OUT_ARCHIVE=$OUT_ARCHIVE" >> "$GITHUB_ENV"

      
      - name: Upload Build Artifact to S3
        shell: bash
        run: |
          set -euo pipefail
          VERSION=${{ steps.ver.outputs.value }}
          BUCKET="${{ secrets.S3_BUCKET }}"

          RELEASE_KEY="${{secrets.S3_PREFIX}}/${APP_STAGE}/releases/fe/${VERSION}/bizkit-fe-${VERSION}.tar.gz"

          aws s3 cp "$OUT_ARCHIVE" "s3://$BUCKET/${RELEASE_KEY}" --cache-control no-cache
          
          echo "BUCKET=$BUCKET" >> "$GITHUB_ENV"
          echo "RELEASE_KEY=${RELEASE_KEY}" >> "$GITHUB_ENV"

      - name: Build CodeDeploy bundle (FE)
        shell: bash
        run: |
          set -euo pipefail

          VERSION=${{ steps.ver.outputs.value }}
          BUCKET="$BUCKET"
          RELEASE_KEY="$RELEASE_KEY"

          rm -rf bundle && mkdir -p bundle/deploy

          # appspec + hooks + deploy script 포함
          cp deploy/appspec.yml bundle/appspec.yml
          cp deploy/deploy-fe.sh bundle/deploy-fe.sh
          cp deploy/start.sh bundle/deploy/start.sh
          cp deploy/stop.sh bundle/deploy/stop.sh
          cp deploy/validate.sh bundle/deploy/validate.sh

          ARCHIVE_URL="$(aws s3 presign "s3://$BUCKET/$RELEASE_KEY" --expires-in 3600)"
          ESCAPED_URL=$(printf "%s" "$ARCHIVE_URL" | sed "s/'/'\\\\''/g")

          cat > bundle/deploy/env.sh <<EOF
          RELEASE_ID='${VERSION}'
          ARCHIVE_URL='${ESCAPED_URL}'
          EOF

          (cd bundle && zip -r ../bundle.zip .)
          unzip -l bundle.zip

      - name: Upload bundle.zip to S3
        shell: bash
        run: |
          set -euo pipefail
          VERSION=${{ steps.ver.outputs.value }}
          BUCKET="$BUCKET"
          BUNDLE_KEY="${{ secrets.S3_PREFIX }}/${APP_STAGE}/codedeploy/fe/${VERSION}/bundle-${{ github.run_id }}.zip"
          
          aws s3 cp bundle.zip "s3://$BUCKET/$BUNDLE_KEY"
          echo "BUNDLE_KEY=$BUNDLE_KEY" >> "$GITHUB_ENV"

      - name: Create CodeDeploy deployment & wait
        shell: bash
        run: |
          set -euo pipefail

          APP="${{ secrets.CODEDEPLOY_APP_FE_DEV }}"
          DG="${{ secrets.CODEDEPLOY_DG_FE_DEV }}"

          echo "BUCKET=$BUCKET"
          echo "BUNDLE_KEY=$BUNDLE_KEY"

          DEPLOY_ID="$(aws deploy create-deployment \
            --application-name "$APP" \
            --deployment-group-name "$DG" \
            --s3-location bucket="$BUCKET",key="$BUNDLE_KEY",bundleType=zip \
            --file-exists-behavior OVERWRITE \
            --query "deploymentId" --output text)"

          echo "deploymentId=$DEPLOY_ID"
          aws deploy wait deployment-successful --deployment-id "$DEPLOY_ID"
          echo "CodeDeploy SUCCESS"

      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          MESSAGE="FE Dev CD실패
          Repo: \`${{ github.repository }}\`
          Branch: \`${{ github.head_ref || github.ref_name }}\`
          Workflow: \`${{ github.workflow }}\`
          Job: \`${{ github.job }}\`
          Author: \`${{ github.actor }}\`
          Stage: \`${APP_STAGE}\`
          링크: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"

          JSON_MESSAGE=$(printf '%s\n' "$MESSAGE" | python3 -c 'import json,sys; print(json.dumps({"content": sys.stdin.read()}))')

          curl -X POST \

```
