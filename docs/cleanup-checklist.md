# 리소스 정리 체크리스트

- 정리한 날짜: 【YYYY-MM-DD】
- 리전: 서울 (ap-northeast-2)

위에서부터 순서대로 지웁니다. 다른 자원이 쓰고 있는 것은 먼저 지울 수 없기 때문입니다.
직접 확인한 뒤에만 `[ ]`를 `[x]`로 바꿉니다.

- [ ] **EC2**: mission-web을 종료(삭제)했고 상태가 "종료됨"이다.
- [ ] **EBS 볼륨**: 볼륨 목록에 mission-web의 디스크가 없다.
- [ ] **Elastic IP**: 탄력적 IP 목록이 비어 있다. (이번 실습에서는 만들지 않음)
- [ ] **Security Group**: mission-sg를 삭제했다.
- [ ] **VPC**: mission-vpc를 삭제했다. (서브넷, 라우팅 테이블도 함께 삭제)
- [ ] **Internet Gateway**: 목록에 mission-igw가 없다.
- [ ] **NAT Gateway**: 목록이 비어 있다. (만들지 않음, 비싸므로 한 번 더 확인)
- [ ] **키 페어**: mission-key를 삭제했고, 내 PC의 mission-key.pem도 지웠다.
- [ ] **IAM**: mission-user와 mission-policy를 삭제했다. (루트 계정으로, 맨 마지막에)
- [ ] **청구 화면**: 다음 날 Billing에서 예상 밖의 비용이 없는지 확인했다.

## 증빙

| 화면 | 파일 |
|---|---|
| EC2 종료됨 | ![EC2](screenshots/cleanup-ec2.png) |
| VPC 목록 | ![VPC](screenshots/cleanup-vpc.png) |
