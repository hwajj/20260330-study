# 13-1 · 네트워크 심화

> **go 정리본** · 원문: `frontend-dev-notes/docs/curriculum/week-13-infra-deploy/13-1-network-deep.md` · active: [`active_fe.md`](../../log/_common/sessions/active_fe.md)

## 학습 할 일

- [x] TCP 3-way handshake·UDP trade-off
- [x] TLS·HTTPS·핸드셰이크 비용
- [x] HTTP/1.1 HOL vs HTTP/2 multiplex·HPACK
- [x] HTTP/3 QUIC·UDP 기반
- [x] DNS A/CNAME·캐시·첫 로드 지연
- [x] dns-prefetch·preconnect
- [x] L4/L7 로드밸런싱 감각
- [x] **통과선** — TCP/TLS/HTTP2·DNS 30초

## 정리

### 한 줄

처음 접속할 때는 **주소 찾기(DNS) → 연결(TCP) → 보안(TLS) → 요청(HTTP)** 순서로 진행되며, 이 대기 시간을 줄이는 것이 핵심이다.

### 핵심

- **TCP**: 빠진 데이터를 다시 보내고 순서를 맞춘다. 웹, API에 사용.
- **UDP**: 보장 없이 바로 보낸다. 화상통화, 게임, HTTP/3의 바탕.
- **TLS**: 진짜 서버인지 확인하고 내용을 암호화한다. 연결 시간이 추가된다.
- **HTTP/1.1**: 한 연결에서 응답을 차례대로 받는다.
- **HTTP/2**: 한 연결에서 여러 파일을 동시에 받고, 헤더를 압축한다.
- **HTTP/3**: UDP 기반 QUIC 사용. 데이터가 유실돼도 해당 요청 흐름만 기다린다.
- **DNS**: 도메인을 IP로 바꾼다. A는 IP를, CNAME은 다른 도메인을 가리킨다.
- **로드밸런서**: 요청을 여러 서버에 나눈다. L4는 IP·포트, L7은 URL·헤더까지 본다.

### 흐름

```
DNS(주소 찾기) → TCP(연결) → TLS(보안) → HTTP(요청·응답)
※ HTTP/3는 TCP + TLS 대신 QUIC(TLS 1.3 포함)
```

### 헷갈리는 것

- **HOL**: 맨 앞이 막혀 뒤까지 기다리는 현상. HTTP/2에도 TCP 수준의 HOL은 남는다.
- **dns-prefetch**: 주소만 미리 찾는다.
- **preconnect**: 연결과 보안 준비까지 미리 한다.
- **keep-alive**: 연결 재사용. **multiplex**: 한 연결에서 동시 처리.
- **WebSocket**: 연결을 유지하며 양쪽에서 데이터를 보낸다.

### 실무

- 첫 로드가 느리면: Network → Timing에서 어느 단계가 긴지 확인.
- 곧 호출할 외부 서버: `preconnect`를 한두 곳에만 사용.
- API 출처가 다르면: CORS preflight(`OPTIONS`) 왕복이 생길 수 있다.
- HTTP/2에서: 도메인 쪼개기나 무조건 파일 합치기는 피한다.
- WebSocket이 자주 끊기면: 로드밸런서의 timeout 확인.

### 흐름으로 보는 역사

HTTP/1.1(순서대로) → HTTP/2(동시에) → HTTP/3(유실 영향 줄이기)

### 면접 한 방

- **Q:** HTTP/2가 1.1보다 나은 이유와 HTTPS의 부담은?
- **답:** HTTP/2는 한 연결에서 여러 요청을 동시에 처리하고 헤더를 압축합니다. HTTPS는 처음 연결할 때 시간이 더 들지만 TLS 1.3, 세션 재사용, CDN으로 줄일 수 있습니다.