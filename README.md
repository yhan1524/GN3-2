# AWS 웹 서비스 배포 미션

VPC 안의 EC2 서버에 Nginx를 설치하고, 인터넷에서 접속할 수 있게 만든 실습입니다.

## 1. 구성도

![아키텍처](docs/architecture.png)

웹 요청 순서: 사용자 → Internet Gateway → Route Table을 따라 Public Subnet → Security Group(80 허용) → EC2의 Nginx

| 구간 | 역할 |
|---|---|
| Internet Gateway | VPC와 인터넷을 잇는 출입문 |
| Route Table | `0.0.0.0/0 → mission-igw` 경로로 서브넷을 인터넷과 연결 |
| Public Subnet | 서버를 두는 구역. 위 Route Table이 연결되어 있어서 "퍼블릭"이 됨 |
| Security Group | EC2 바로 앞에서 허용한 포트만 통과시킴 |
| EC2의 Nginx | 요청을 받아 응답 |

**기본 경로가 필요한 이유:** `0.0.0.0/0`은 "VPC 밖의 모든 주소"라는 뜻이다. 이 경로가 없으면 퍼블릭 IP가 있어도 응답이 인터넷으로 나갈 길이 없어 접속되지 않는다.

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

### 이름 규칙과 태그

실습 자원을 쉽게 찾고 빠짐없이 지우기 위해 이름을 모두 `mission-`으로 시작하게 했다.

| 적용 대상 | 태그 키 | 태그 값 |
|---|---|---|
| EC2 | `Name` | `mission-web` |
| VPC | `Name` | `mission-vpc` |
| Internet Gateway | `Name` | `mission-igw` |
| Public Subnet, Route Table | `Name` | `mission-`으로 시작하는 이름 |

- VPC, 서브넷, 라우팅 테이블, 인터넷 게이트웨이의 태그는 VPC 생성 화면의 **이름 태그 자동 생성**에 `mission`을 넣어 붙였다.
- EC2의 `Name` 태그는 [인스턴스 목록 캡처](docs/screenshots/cleanup-ec2.png)의 Name 칸에서 볼 수 있다.
- Security Group(`mission-sg`), 키 페어(`mission-key`), IAM(`mission-role`, `mission-policy`)은 태그 대신 자원 이름에 같은 규칙을 썼다.
- 정리할 때는 `mission-`으로 시작하는 자원만 골라 지웠다. → [정리 체크리스트](docs/cleanup-checklist.md)

## 3. 외부 접속 확인

- 선택한 방식: **(B) GET /health**
- 접속 주소: `http://16.176.10.201/health`
- 결과: `HTTP/1.1 200 OK`, 응답 내용 `OK`
- 확인 날짜: 2026-12-25 13:36 (한국 시간)
- 원본 캡처: [docs/screenshots/health.png](docs/screenshots/health.png)

![외부 접속 결과](docs/screenshots/health.png)

실습 후 서버를 삭제했으므로 지금은 접속되지 않습니다.

## 4. SSH 접속과 서버 내부 확인

### SSH 접속

| 항목 | 값 |
|---|---|
| 접속 대상 | `16.176.10.201` (EC2 `mission-web`, 내부 IP `10.0.12.163`) |
| 사용자 / 포트 | `ec2-user` / 22 |
| 인증 방법 | 키 페어 `mission-key` (비밀번호 사용 안 함) |
| 접속 명령 | `ssh -i .\mission-key.pem ec2-user@16.176.10.201` |
| 접속 결과 | 프롬프트가 `[ec2-user@ip-10-0-12-163 ~]$`로 바뀜 |

아래는 SSH로 접속한 서버 안에서 명령을 실행한 화면이다. 프롬프트의 `ec2-user`와 `ip-10-0-12-163`으로 EC2 안에서 실행했음을 알 수 있다.

![SSH로 접속한 서버 화면](docs/screenshots/trouble-server.png)

### 서버 내부 확인

| 확인 | 명령 | 결과 |
|---|---|---|
| 인터넷으로 나가기 | `curl -I https://example.com` | `HTTP/2 200` |
| 웹 서버 응답 | `curl -I http://localhost` | `HTTP/1.1 200 OK` |
| 웹 서버 실행 상태 | `systemctl is-active nginx` | `active` |

![서버 내부 확인](docs/screenshots/server-check.png)

## 5. 보안 설정

### Security Group (인바운드)

필수 과제에는 아래 2개만 필요하다.

| 포트 | 허용 대상 | 이유 |
|---|---|---|
| 80 (HTTP) | 0.0.0.0/0 | 누구나 볼 수 있는 웹 페이지라서 모두에게 열어야 함 |
| 22 (SSH) | 내 IP/32 | 서버를 조작하는 통로라서 관리자인 나만 접속해야 함 |

모든 포트를 여는 규칙은 만들지 않았습니다. 443번은 보너스에서만 추가로 열었고, 이유는 [8번](#8-보너스-docker와-https)에 따로 적었습니다.

### 0.0.0.0/0이 위험한 이유와 대안

`0.0.0.0/0`은 **전 세계 누구나**라는 뜻이다. 자동으로 열린 포트를 찾아다니는 프로그램도 접속을 시도할 수 있다.

| 대상 | 0.0.0.0/0으로 열면 | 더 안전한 방법 |
|---|---|---|
| 웹 (80, 443) | 공개 서비스라 필요함 | 필요한 포트만 열고 웹 서버를 최신으로 유지 |
| SSH (22) | 누구나 로그인 시도 가능, 키가 유출되면 서버를 빼앗김 | 내 IP/32만 허용, 또는 포트를 열지 않는 SSM Session Manager 사용 |
| DB (3306, 5432 등) | 데이터 유출, 삭제, 비밀번호 대입 공격 위험 | Private Subnet에 두고, **웹 서버의 Security Group에서 오는 요청만** 허용 |

DB를 추가한다면: 사용자 → 웹 서버(Public Subnet) → DB(Private Subnet). 인터넷에서 DB로 바로 가는 길은 만들지 않는다. 이번 실습에는 DB가 없다.

### Security Group과 IAM의 차이

| 구분 | Security Group | IAM |
|---|---|---|
| 막는 것 | **네트워크 통신** | **AWS 작업 권한** |
| 질문 | 어디에서 몇 번 포트로 들어올 수 있나? | 누가 AWS에서 무엇을 할 수 있나? |
| 적용 대상 | EC2 같은 서버 | 사용자, 역할 |
| 이번 실습 | 80은 모두, 22는 내 IP만 | EC2와 네트워크 작업만, 시드니에서만 |
| 막혔을 때 | 접속 시간 초과 | `AccessDenied`, `not authorized` 오류 |

둘은 서로를 대신하지 못한다. IAM 권한이 있어도 Security Group이 22번을 막으면 SSH로 접속할 수 없고, 웹에 접속할 수 있어도 IAM 권한이 없으면 EC2를 삭제할 수 없다.

### IAM

- 역할(Role): `mission-role` (비밀번호 없이 역할 전환으로 사용)
- 권한: [docs/iam-policy.json](docs/iam-policy.json)
- EC2, VPC, Security Group 작업만 허용했고 S3, RDS 권한과 AdministratorAccess는 없습니다.
- 생성·삭제는 시드니 리전에서만, 서버는 t2.micro와 t3.micro만 허용했습니다.

| 권한 | 결정 | 이유 |
|---|---|---|
| AdministratorAccess | 제외 | 실습에 필요 없는 모든 서비스까지 허용됨 |
| AmazonEC2FullAccess | 제외 | 로드 밸런서 등 쓰지 않는 기능까지 허용됨 |
| S3, RDS | 제외 | 실습에서 쓰지 않음 |
| EC2, VPC, Security Group의 생성·조회·태그·연결·삭제 | **허용** | 만들고 확인하고 정리하는 데 필요함 |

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

### 기준별 비교

중요하게 본 순서: **1. 가용성 → 2. 확장성 → 3. 비용** (실제 서비스 기준)

| 방법 | 가용성 | 확장성 | 비용 |
|---|---|---|---|
| 현재 | 낮음 | 낮음 | 가장 낮음 |
| A | 낮음 | 보통 (서버 크기까지만) | 보통 |
| B | 보통 | 보통 | 보통 |
| C | **높음** | **높음** | 높음 |

### 선택

지금은 실습용이라 비용을 가장 먼저 보고 **1대로 충분**하다고 판단했다. CPU 사용률이 계속 높거나 중단되면 안 되는 서비스가 되면 **C안**을 선택한다.

C안의 요청 흐름: 사용자 → Internet Gateway → ALB → EC2 2대 중 정상인 서버

C안으로 바꿀 때 필요한 것:

1. 다른 가용 영역에 Public Subnet을 1개 더 만들고, EC2를 영역마다 1대씩 둔다. ALB에는 서로 다른 가용 영역의 서브넷이 2개 이상 필요하다.
2. ALB의 헬스체크 경로를 `/health`, 정상 기준을 상태 코드 200으로 정한다. 기준을 계속 통과하지 못한 서버에는 요청을 보내지 않는다.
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

### 443 포트를 추가로 연 이유

| 포트 | 허용 대상 | 필요한 이유 |
|---|---|---|
| 443 (HTTPS) | 0.0.0.0/0 | HTTPS는 443번을 쓰므로, 열지 않으면 보너스 과제를 할 수 없음 |

필수 과제에는 필요 없는 포트라서 기본 규칙(80, 22)과 구분했다. 보너스를 하지 않으면 열지 않는 것이 최소 허용 원칙에 맞다. 실습 후 Security Group을 삭제해 이 규칙도 함께 없앴다.

![docker ps](docs/screenshots/docker-ps.png)
![외부 접속](docs/screenshots/docker-health.png)
![HTTPS 접속](docs/screenshots/https.png)
