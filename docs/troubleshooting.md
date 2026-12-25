# 트러블슈팅 보고서: 외부에서 웹 페이지가 열리지 않음

> 원인 추적을 연습하려고 Security Group의 80번 규칙을 **일부러 지워서** 오류를 재현했습니다.

- 날짜: 2026-12-25
- 대상: `http://16.176.10.201/health`

## 재현 조건

1. 처음 상태: Nginx 실행 중, 80번 허용, 외부 접속 200
2. 바꾼 것: `mission-sg` 인바운드에서 HTTP 80 규칙 **하나만** 삭제
3. 확인 명령: 내 PC에서 `curl.exe -i --max-time 10 http://16.176.10.201/health`

## 1. 증상

내 PC에서 접속했더니 응답이 오지 않았다.

```
> curl.exe -i --max-time 10 http://16.176.10.201/health
curl: (28) Connection timed out after 10006 milliseconds
```

## 2. 가설

| 번호 | 의심한 원인 | 확인 방법 |
|---|---|---|
| 1 | Nginx가 꺼져 있다 | 서버에서 `systemctl is-active nginx` |
| 2 | 인터넷으로 가는 길이 없다 | Route Table에 0.0.0.0/0 → igw가 있는지 확인 |
| 3 | Security Group이 80번을 막는다 | 인바운드 규칙 확인 |

## 3. 검증

| 번호 | 실제로 본 결과 | 판단 |
|---|---|---|
| 1 | 오류를 내기 전(13:35) `active`, 오류 중(13:40) 서버 안에서 `/health` 200 응답 | 정상 |
| 2 | 오류를 내기 전(13:35) 서버에서 `https://example.com` 200 응답 | 정상 |
| 3 | 인바운드에 HTTP 80 규칙이 없음 | **원인** |

서버 안에서 `curl -i http://localhost/health`를 실행한 결과(13:40): `HTTP/1.1 200 OK`

![서버 안에서는 정상 응답](screenshots/trouble-server.png)

→ 결론: Security Group에 80번 허용 규칙이 없어 외부 요청이 Nginx까지 가지 못했다. 거절(connection refused)이 아니라 시간 초과가 난 것도 중간에서 막혔을 때의 증상과 맞는다.

## 4. 조치

`mission-sg` 인바운드에 HTTP / 80 / 0.0.0.0/0 규칙을 다시 추가했다.

## 5. 결과

```
> curl.exe -i --max-time 10 http://16.176.10.201/health
HTTP/1.1 200 OK
Server: nginx/1.30.8
Date: Fri, 25 Dec 2026 04:45:16 GMT
Content-Type: text/plain
Content-Length: 3
Connection: keep-alive

OK
```

![복구 결과](screenshots/trouble-after.png)

## 6. 재발 방지

- 규칙을 바꾼 뒤에는 바로 외부에서 `/health`를 확인한다.
- 접속이 안 되면 아래 점검 순서대로 확인한다.
- 규칙을 지우기 전에 어떤 서비스가 그 포트를 쓰는지 확인한다.

### 외부 접속 점검 순서

| 순서 | 점검 항목 | 확인 방법 | 정상 기준 |
|---|---|---|---|
| 1 | 프로세스 | 서버에서 `systemctl is-active nginx` | `active` |
| 2 | 웹 응답 | 서버에서 `curl -i http://localhost/health` | `200 OK` |
| 3 | 웹 서버 로그 | 서버에서 `sudo tail /var/log/nginx/error.log` | 새 오류 없음 |
| 4 | Security Group | 콘솔에서 인바운드 규칙 확인 | 80번이 0.0.0.0/0에 허용됨 |
| 5 | 라우팅 | 콘솔에서 Route Table 확인 | `0.0.0.0/0 → igw`가 있음 |
| 6 | 퍼블릭 IP | 콘솔에서 EC2 세부 정보 확인 | 접속한 주소와 같음 |
