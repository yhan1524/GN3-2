# 리소스 정리 체크리스트

- 정리한 날짜: 2026-12-25
- 리전: 시드니 (ap-southeast-2)

위에서부터 순서대로 지웁니다. 다른 자원이 쓰고 있는 것은 먼저 지울 수 없기 때문입니다.
직접 확인한 뒤에만 `[ ]`를 `[x]`로 바꿉니다.

- [x] **EC2**: mission-web을 종료(삭제)했고 상태가 "종료됨"이다.
- [x] **EBS 볼륨**: 볼륨 목록에 mission-web의 디스크가 없다.
- [x] **Elastic IP**: 탄력적 IP 목록이 비어 있다. (이번 실습에서는 만들지 않음)
- [x] **Security Group**: mission-sg가 삭제됐다. (속해 있던 mission-vpc가 삭제되어 남을 수 없음)
- [x] **VPC**: mission-vpc를 삭제했다. (서브넷, 라우팅 테이블도 함께 삭제. 목록에 남은 이름 없는 VPC는 AWS 기본 VPC)
- [x] **Internet Gateway**: 목록에 mission-igw가 없다.
- [x] **NAT Gateway**: 목록이 비어 있다. (만들지 않음, 비싸므로 한 번 더 확인)
- [x] **키 페어**: mission-key를 삭제했고, 내 PC의 mission-key.pem도 지웠다.
- [x] **IAM**: mission-role과 mission-policy를 삭제했다. (원래 로그인 계정으로 돌아와서, 맨 마지막에)
- [x] **DuckDNS**: 보너스에서 만든 yhan1524 주소를 삭제했다.
- [ ] **청구 화면**: 다음 날 Billing에서 예상 밖의 비용이 없는지 확인했다. (볼 권한이 없으면 계정 담당자에게 확인)

## 이 순서로 지운 이유

| 순서 | 자원 | 이유 |
|---|---|---|
| 1 | EC2 | 요금이 나오고, 디스크와 Security Group, 서브넷을 쓰고 있어서 가장 먼저 삭제 |
| 2 | EBS, Elastic IP | EC2가 없어져도 남으면 요금이 나올 수 있어 바로 확인 |
| 3 | Security Group | EC2가 쓰는 동안에는 지울 수 없음 |
| 4 | VPC, Internet Gateway | 안에 있는 자원이 없어야 지울 수 있음 |
| 5 | IAM | 먼저 지우면 다른 자원을 지울 권한이 없어지므로 마지막 |

## 요금이 의심될 때 확인 순서

요금이 크거나 놓치기 쉬운 것부터 본다. 리전을 바꿔 가며 확인한다.

1. **NAT Gateway**: 켜 두기만 해도 시간마다 요금이 나온다.
2. **EC2**: 실행 중인 서버가 있는지 본다.
3. **Elastic IP와 퍼블릭 IP**: 사용하지 않아도 요금이 나올 수 있다.
4. **EBS 볼륨과 스냅샷**: 서버를 지운 뒤에도 남을 수 있다.
5. **Billing**: 서비스별 금액을 보고 위 자원과 맞춰 본다.

## 증빙

| 화면 | 파일 |
|---|---|
| EC2 종료됨 | ![EC2](screenshots/cleanup-ec2.png) |
| VPC 목록 | ![VPC](screenshots/cleanup-vpc.png) |
