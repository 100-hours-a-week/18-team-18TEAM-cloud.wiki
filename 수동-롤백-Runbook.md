# 수동 롤백 Runbook (ReleaseID 기반)

> 본 문서는 “실행 절차” 중심이다.
> 
> 
> 롤백의 원칙/범위/트리거는 **[수동 롤백 개요](수동-롤백-Overview)** 문서를 따른다.
> 

---

## 0. 환경/구조

- 대상: 단일 EC2 + systemd + CodeDeploy 기반 배포
- 구성요소
    - BE: `bizkit-backend.service` (port 8080)
    - FE: `bizkit-fe.service` (port 3000, 앞단 OpenLiteSpeed)
    - AI: `bizkit-ai.service` (uvicorn, port 8000, venv 사용)
- 호스트 기준 주요 경로
    - `/home/ubuntu/artifact/<component>/releases/<ReleaseID>/...`
    - `/home/ubuntu/artifact/<component>/current -> .../releases/<ReleaseID>`
    - `/home/ubuntu/backup/<component>/...`
- ReleaseID: semantic-release tag (`vX.Y.Z`) 또는 동일 의미의 버전 문자열

---

## 1. 롤백 실행 전 체크

### 1.1 롤백 후보 ReleaseID 확정

아래 중 하나로 “정상 동작했던 직전 ReleaseID”를 확정한다.

- S3 releases 경로에서 직전 버전 확인
- 인스턴스의 현재/이전 버전 파일 확인

### 1.2 롤백 금지/주의 조건

- DB 스키마/데이터가 비가역적으로 변한 배포라면 → 롤백 보류 또는 롤백 범위 축소(앱만 롤백 등)
- 같은 장애가 배포 이전부터 있던 정황이면 → 롤백이 효과 없을 수 있음(그래도 빠른 복구 수단이면 진행)

---

## 2. 표준 롤백 절차

> 실행자는 반드시 “대상 컴포넌트 + 목표 ReleaseID”를 선언하고 시작한다.
> 

### 2.1 현재 상태 스냅샷

- systemd 상태
    
    ```bash
    systemctl status <service> -l --no-pager
    ```
    
- 최근 로그
    
    ```bash
    journalctl -u <service> -n 200 --no-pager
    ```
    
- 포트 리스닝
    
    ```bash
    sudo ss -lntp | egrep ':8080|:3000|:8000' || true
    ```
    

---

## 3. 컴포넌트별 롤백 절차

아래는 “수동 롤백 스크립트” 실행을 기본으로 한다.

---

### 3.1 BE 롤백

- SERVICE = `bizkit-backend.service`
- TARGET_RELEASE_ID = 예: `v0.11.0`

실행

```bash
sudo /home/ubuntu/deploy/rollback-be.sh <TARGET_RELEASE_ID>
```

검증

- 헬스 체크
    
    ```bash
    curl -fsS --max-time 2 http://127.0.0.1:8080/actuator/health
    ```
    
- 포트 확인
    
    ```bash
    sudo ss -lntp | grep ':8080' || true
    ```
    
- 실패 시 로그
    
    ```bash
    journalctl -u bizkit-backend.service -n 300 --no-pager
    ```
    

---

### 3.2 FE(Next.js) 롤백

- SERVICE = `bizkit-fe.service`
- TARGET_RELEASE_ID = 예: `1.0.0-dev.25` (예시)

실행

```bash
sudo /home/ubuntu/deploy/rollback-fe.sh <TARGET_RELEASE_ID>
```

검증

- FE 서비스 상태
    
    ```bash
    systemctl status bizkit-fe.service -l --no-pager
    ```
    
- 로컬 체크
    
    ```bash
    curl -I http://127.0.0.1:3000/ || true
    ```
    

---

### 3.3 AI(FastAPI/Uvicorn) 롤백

- SERVICE = `bizkit-ai.service`
- TARGET_RELEASE_ID = 예: `0.4.0` (예시)

실행

```bash
sudo /home/ubuntu/deploy/rollback-ai.sh <TARGET_RELEASE_ID>
```

검증

- 로컬 체크
    
    ```bash
    curl -fsS --max-time 2 http://127.0.0.1:8000/ai/health || true
    ```
    
- 서비스 로그
    
    ```bash
    journalctl -u bizkit-ai.service -n 300 --no-pager
    ```
    

---

## 4. 롤백 후 확인(공통)

### 4.1 증상이 사라졌는지 확인

- 장애 지표(5xx/latency)가 롤백 전 대비 빠르게 회복되는지 확인
- Core Flow 기준으로 최소 1개씩 수동 확인(조회/저장 등)

### 4.2 버전 변경 여부 확인

- current 링크가 목표 ReleaseID를 가리키는지 확인
    
    ```bash
    ls -al /home/ubuntu/artifact/<component>/current
    ```
    
- 서비스가 목표 아티팩트를 실행 중인지 확인
    
    ```bash
    ps -ef | egrep 'java|node|uvicorn' | grep -v grep
    ```
    

---

## 5. 실패 시(롤백이 안 먹거나, 롤백 후에도 장애 지속)

> 원인 분석은 별도로 진행한다.
> 

### 5.1 최고 우선순위 점검

1. systemd 실행 실패(Exit code 반복)
    
    ```bash
    systemctl status <service> -l --no-pager
    journalctl -u <service> -n 300 --no-pager
    ```
    
2. 포트 미바인딩(프로세스가 안 뜸/바인딩 실패)
    
    ```bash
    sudo ss -lntp | egrep ':8080|:3000|:8000'
    ```
    
3. 환경파일/권한/경로 문제
- env 파일 존재/권한
- current 링크 파손 여부

### 5.2 즉시 복구 플랜 B

- 목표 ReleaseID를 “직전 버전”으로 변경해서 재시도
- 단일 인스턴스라면 서비스 stop/start로 안정화
    
    ```bash
    sudo systemctl stop <service>
    sudo systemctl start <service>
    ```
    

---

## 6. 스크립트/정책(별도 페이지 참조)

- 수동 롤백 스크립트 상세(파일 경로, 로직, 정책, 예외 케이스)는 **[수동 롤백 스크립트](수동-롤백-스크립트)** 문서에서 관리한다.