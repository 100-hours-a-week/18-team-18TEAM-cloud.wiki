# 1. VPN 도입 배경

현재 BizKit 인프라 환경은 외부 접근 제어 측면에서 다음과 같은 보안적 한계를 가짐

- 서버 접근 제어가 충분히 엄격하지 않음
- SSH 접근을 개발자별 IP 화이트리스트 방식으로 관리하고 있으나 → **개발자 추가/변경 시 수동 관리 비용이 큼**
- 동일한 카카오테크 부트캠프 소속 인원이라면 **서버에 접근 가능한 구조**
- 결과적으로, **“누가, 언제, 어떤 경로로 접근하는지”에 대한 통제가 어려움**

> **서버 접근을 VPN 내부 네트워크로 한정하여 보안 경계를 명확히 분리하여**, 외부에서는 VPN 연결이 없으면 **SSH·관리 포트 접근 자체가 불가능한 구조**로 전환하고자 함
> 

## 1.1 WireGuard 선택 배경

1. BizKit은 **모바일 중심 웹앱으로,** 모바일 환경에서의 접근과 테스트가 잦음
WireGuard는 네트워크 변경 시에도 연결 복구가 빠르고, 세션 유지가 안정적이어서 모바일 환경에 적합
2. **현재 소규모 팀, 리소스 환경에서 운영 중이며,** WireGuard는 설정과 운영이 단순해 초기 구축 및 유지보수 부담이 작음
3. 또한, BizKit 은 강한 검열 회피, DPI 우회, TCP 443 위장과 같은 고급 기능이 **필수 요구사항이 아님**

> 따라서 OpenVPN의 높은 유연성보다는 **간결하고 빠른 WireGuard가 요구사항에 더 부합**
BizKit 서비스 특성과 현재 인프라 규모를 고려하여 **WireGuard**를 선택
> 

# 2. VPN 서버 구축

## **2.1 아키텍처 개요**

- VPN 서버는 **Public Subnet**에 위치
- 개발 환경(dev instance)은 **Private Subnet 또는 Public이더라도 VPN SG만 허용**
- 개발자는 WireGuard VPN을 통해서만 VPC 내부로 접근

## 2.2 VPN 전용 EC2

- Elastic IP 설정
- public subnet에 설정
- 라우터 역할을 위해, **Source / Destination Check: 비활성화**

### 2.2.1 SG 생성

Inbound

| **Type** | **Protocol** | **Port** | **Source** |
| --- | --- | --- | --- |
| WireGuard | UDP | 51820 | 0.0.0.0/0 |

outbound

| **Type** | **Destination** |
| --- | --- |
| All traffic | 0.0.0.0/0 |

### 2.2.2 WireGuard 설치

```yaml
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker

# IP forwarding 활성화
sudo sysctl -w net.ipv4.ip_forward=1
```

### 2.2.3 Docker-compose로 WireGuard 활성화

- compose 의 설정 파일을 통해 관리

```yaml
services:
  wireguard:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: wireguard
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Seoul

      - SERVERURL=54.116.28.173
      - SERVERPORT=51820

      - PEERS=6
      - PEERDNS=8.8.8.8

      - INTERNAL_SUBNET=

      - ALLOWEDIPS=
    volumes:
      - ./config:/config
      - /lib/modules:/lib/modules:ro
    ports:
      - "51820:51820/udp"
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    restart: unless-stopped
```

### 2.2.4 **Dev / Swagger / Metrics 서버 SG 설정**

- **Inbound 규칙**
    - SSH / HTTP / HTTPS / Metrics 포트에 대해 source: vpn-sg만 허용

# 3. VPN 운영 가이드

### **현재 인프라**

- dev 환경 일부는 아직 **Public Subnet**
- **외부 접근은 전부 차단하고,** 오직 **VPN을 통해서만 접근 가능**

### **적용 방식**

- 모든 dev 관련 SG에서 Source = vpn-sg 설정
- Public IP는 유지하되 **보안 그룹으로 접근 통제**

## 3.1 **개발자 VPN 사용 온보딩 가이드 제공**

**개발자 온보딩 절차**

1. VPN 관리자에게 peer 생성 요청
2. WireGuard 설정 파일(peerX.conf) 전달
3. 로컬에 WireGuard 설치
4. 설정 파일 Import
5. VPN 활성화 후 dev 접근 확인

**개발자 주의사항**

- VPN 연결 후에만 dev 서버 SSH, Swagger 접근, Metrics(Grafana/Prometheus) 확인 가능
