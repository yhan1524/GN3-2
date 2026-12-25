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

## 증빙

| 화면 | 파일 |
|---|---|
| EC2 종료됨 | ![EC2](screenshots/cleanup-ec2.png) |
| VPC 목록 | ![VPC](screenshots/cleanup-vpc.png) |
