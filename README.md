# AWS 웹 서비스 배포 미션

VPC 안의 EC2 서버에 Nginx를 설치하고, 인터넷에서 접속할 수 있게 만든 실습입니다.

> `【 】`로 표시된 곳은 내 실제 값으로 바꿉니다.

## 1. 구성도

![아키텍처](docs/architecture.png)

웹 요청 순서: 사용자 → Internet Gateway → Route Table을 따라 Public Subnet → Security Group(80 허용) → EC2의 Nginx

## 2. 만든 자원

| 자원 | 값 |
|---|---|
| 리전 | 서울 (ap-northeast-2) |
| VPC | mission-vpc, 10.0.0.0/16 |
| Public Subnet | 【서브넷 이름, CIDR】 |
| Internet Gateway | mission-igw |
| Route Table | 0.0.0.0/0 → mission-igw |
| EC2 | mission-web, 【t3.micro】, Amazon Linux 2023 |
| 웹 서버 | Nginx |

## 3. 외부 접속 확인

- 선택한 방식: **(B) GET /health**
- 접속 주소: `http://【퍼블릭IP】/health`
- 결과: 【상태 코드와 응답 내용】
- 확인 날짜: 【YYYY-MM-DD】

![외부 접속 결과](docs/screenshots/health.png)

실습 후 서버를 삭제했으므로 지금은 접속되지 않습니다.

## 4. 서버 내부 확인

| 확인 | 명령 | 결과 |
|---|---|---|
| 인터넷으로 나가기 | `curl -I https://example.com` | 【결과】 |
| 웹 서버 응답 | `curl -I http://localhost` | 【결과】 |
| 웹 서버 실행 상태 | `systemctl is-active nginx` | 【결과】 |

![서버 내부 확인](docs/screenshots/server-check.png)

## 5. 보안 설정

### Security Group (인바운드)

| 포트 | 허용 대상 | 이유 |
|---|---|---|
| 80 (HTTP) | 0.0.0.0/0 | 누구나 웹에 접속해야 함 |
| 22 (SSH) | 내 IP/32 | 관리자인 나만 접속해야 함 |

모든 포트를 여는 규칙은 만들지 않았습니다.

### IAM

- 사용자: `mission-user`
- 권한: [docs/iam-policy.json](docs/iam-policy.json)
- EC2, VPC, Security Group 작업만 허용했고 S3, RDS 권한과 AdministratorAccess는 없습니다.
- 생성·삭제는 서울 리전에서만, 서버는 t2.micro와 t3.micro만 허용했습니다.

## 6. 문서

- [트러블슈팅 보고서](docs/troubleshooting.md)
- [리소스 정리 체크리스트](docs/cleanup-checklist.md)
