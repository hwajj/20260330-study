# 13-2 · Nginx 리버스 프록시 · 서브도메인

> **go 정리본** · 원문: `frontend-dev-notes/docs/curriculum/week-13-infra-deploy/13-2-nginx-reverse-proxy-subdomain.md` · active: [`active_fe.md`](../../log/_common/sessions/active_fe.md)

## 학습 할 일

- [x] 리버스 프록시·proxy_pass·업스트림
- [x] server_name 서브도메인 가상 호스트
- [x] location `/api` vs `/` 분기
- [x] SPA try_files fallback·새로고침 404
- [x] same-origin으로 CORS 완화
- [x] 502·ECONNREFUSED = upstream 미기동
- [x] **실무:** 로컬 proxy vs 배포 Nginx
- [x] **통과선** — proxy·SPA fallback·502 30초

## 정리

### 한 줄

**Nginx**는 앞에서 요청을 받아, 도메인과 경로를 보고 **화면 파일을 주거나 백엔드로 넘기는** 서버다.

### 핵심

- **리버스 프록시**: 브라우저 대신 뒤의 서버에 요청을 전달한다.
- **upstream**: Nginx 뒤에서 실제로 일하는 서버.
- **server_name**: 어떤 도메인의 요청인지 구분한다.
- **location**: 어떤 경로인지 구분한다.
- **proxy_pass**: 요청을 넘길 백엔드 주소.
- **try_files**: 파일이 없으면 `index.html`을 준다.

### 흐름

```nginx
# HTTPS 인증서 설정은 생략
server {
    server_name app.example.com;
    root /var/www/dist;

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### 자주 생기는 문제

- **새로고침 404**: `try_files` 확인.
- **502**: 백엔드가 켜져 있는지, 주소·포트가 맞는지, 로그 확인.
- **엉뚱한 사이트가 뜸**: `server_name` 확인.
- **API 경로가 이상함**: `proxy_pass` 끝의 `/` 확인. 있고 없고에 따라 전달 경로가 달라질 수 있다.
- **CORS**: 화면과 API를 같은 출처(`/api/`)로 호출하면 CORS가 적용되지 않는다.
- **WebSocket 연결 실패**: `Upgrade`, `Connection` 헤더와 HTTP/1.1 프록시 설정 확인.

### 실무

로컬에서는 Vite proxy, 배포에서는 Nginx가 비슷한 전달 역할을 한다. 로컬에서 되던 API가 배포 후 안 되면 두 설정의 경로를 비교한다.

### 역사

Nginx는 2004년에 공개됐고, **많은 동시 접속을 적은 자원으로 처리**하려는 목적에서 만들어졌다.

### 면접 한 방

- **Q:** SPA에서 새로고침하면 왜 404가 나나요?
- **답:** 서버가 해당 경로의 파일을 찾기 때문입니다. `try_files`로 `index.html`을 주면 프론트 라우터가 화면을 처리합니다.