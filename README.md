# AWS 웹 서비스 배포 미션

VPC 안의 EC2 서버에 Nginx를 설치하고, 인터넷에서 접속할 수 있게 만든 실습입니다.

## 1. 구성도

![아키텍처](docs/architecture.png)

웹 요청 순서: 사용자 → Internet Gateway → Route Table을 따라 Public Subnet → Security Group(80 허용) → EC2의 Nginx

## 2. 만든 자원

| 자원 | 값 |
|---|---|
| 리전 | 시드니 (ap-southeast-2) |
| VPC | mission-vpc, 10.0.0.0/16 |
| Public Subnet | 가용 영역 ap-southeast-2a (서버의 내부 IP 10.0.12.163) |
| Internet Gateway | mission-igw |
| Route Table | 0.0.0.0/0 → mission-igw |
| EC2 | mission-web, t3.micro, Amazon Linux 2023 |
| 웹 서버 | Nginx |

## 3. 외부 접속 확인

- 선택한 방식: **(B) GET /health**
- 접속 주소: `http://16.176.10.201/health`
- 결과: `HTTP/1.1 200 OK`, 응답 내용 `OK`
- 확인 날짜: 2026-12-25 13:36 (한국 시간)

![외부 접속 결과](docs/screenshots/health.png)

실습 후 서버를 삭제했으므로 지금은 접속되지 않습니다.

## 4. 서버 내부 확인

| 확인 | 명령 | 결과 |
|---|---|---|
| 인터넷으로 나가기 | `curl -I https://example.com` | `HTTP/2 200` |
| 웹 서버 응답 | `curl -I http://localhost` | `HTTP/1.1 200 OK` |
| 웹 서버 실행 상태 | `systemctl is-active nginx` | `active` |

![서버 내부 확인](docs/screenshots/server-check.png)

## 5. 보안 설정

### Security Group (인바운드)

| 포트 | 허용 대상 | 이유 |
|---|---|---|
| 80 (HTTP) | 0.0.0.0/0 | 누구나 웹에 접속해야 함 |
| 443 (HTTPS) | 0.0.0.0/0 | 보너스의 HTTPS 접속용 |
| 22 (SSH) | 내 IP/32 | 관리자인 나만 접속해야 함 |

모든 포트를 여는 규칙은 만들지 않았습니다.

### IAM

- 역할(Role): `mission-role` (비밀번호 없이 역할 전환으로 사용)
- 권한: [docs/iam-policy.json](docs/iam-policy.json)
- EC2, VPC, Security Group 작업만 허용했고 S3, RDS 권한과 AdministratorAccess는 없습니다.
- 생성·삭제는 시드니 리전에서만, 서버는 t2.micro와 t3.micro만 허용했습니다.

## 6. 문서

- [트러블슈팅 보고서](docs/troubleshooting.md)
- [리소스 정리 체크리스트](docs/cleanup-checklist.md)

## 7. 병목과 확장안

> 실제로 만들지는 않고, 사용자가 늘어날 때를 가정해 비교했습니다.

### 지금 구조에서 먼저 막힐 곳

- **서버가 1대뿐**: EC2나 Nginx가 멈추면 서비스 전체가 멈춘다.
- **서버가 작음**: 요청이 몰리면 t3.micro의 CPU나 메모리가 먼저 부족해질 수 있다.
- **가용 영역이 1개**: 그 영역에 장애가 나면 접속할 수 없다.

### 확장안 비교

| 방법 | 좋은 점 | 아쉬운 점 | 맞는 상황 |
|---|---|---|---|
| 현재: EC2 1대 | 가장 싸고 단순함 | 멈추면 전체 중단 | 실습, 적은 접속 |
| A: 더 큰 EC2 1대 | 구조를 거의 안 바꿈 | 여전히 1대라 멈추면 중단 | 성능만 조금 부족할 때 |
| B: EC2 2대만 사용 | 처리량이 늘어남 | 주소가 2개, 고장 난 서버를 자동으로 빼지 못함 | 임시 구성 |
| C: ALB + EC2 2대 | 요청을 나누고, 고장 난 서버를 자동으로 제외 | ALB와 서버 추가 비용, 설정 증가 | 멈추면 안 되는 실제 서비스 |

### 선택

지금은 실습용이라 **1대로 충분**하다. CPU 사용률이 계속 높거나 중단되면 안 되는 서비스가 되면 **C안**을 선택한다.

C안의 요청 흐름: 사용자 → Internet Gateway → ALB → EC2 2대 중 정상인 서버

C안으로 바꿀 때 필요한 것:

1. 다른 가용 영역에 Public Subnet을 1개 더 만들고, EC2를 영역마다 1대씩 둔다. ALB에는 서로 다른 가용 영역의 서브넷이 2개 이상 필요하다.
2. ALB가 `/health`를 확인해 200을 주는 서버에만 요청을 보낸다.
3. ALB는 80번을 모두에게 열고, EC2의 80번은 **ALB의 Security Group에서만** 받는다.

## 8. 보너스: Docker와 HTTPS

- 이미지: `caddy:2`
- 실행 방식: `docker run -d`로 백그라운드 실행, `--restart unless-stopped`로 서버가 재시작되면 자동 실행
- 포트 매핑: 서버 80 → 컨테이너 80, 서버 443 → 컨테이너 443
- 컨테이너 상태: `Up 41 seconds`
- 서버 안에서 `curl -i http://localhost`: `HTTP/1.1 200 OK`, `Server: Caddy`
- 외부에서 `http://16.176.10.201/health`: `OK`
- 도메인: `https://yhan1524.duckdns.org` (DuckDNS 무료 서브도메인)
- 인증서: Caddy가 자동으로 발급받아 적용
- HTTPS 접속 결과: `Hello from Docker`
- 보안 그룹: HTTPS 접속을 위해 443 포트를 0.0.0.0/0에 추가로 허용

![docker ps](docs/screenshots/docker-ps.png)
![외부 접속](docs/screenshots/docker-health.png)
![HTTPS 접속](docs/screenshots/https.png)
