# 13-4 · Docker & CI/CD

> **go 정리본** · 원문: `frontend-dev-notes/docs/curriculum/week-13-infra-deploy/13-4-docker-cicd.md` · active: [`active_fe.md`](../../log/_common/sessions/active_fe.md)

## 학습 할 일

- [x] 이미지·컨테이너·환경 드리프트 제거
- [x] Dockerfile·레이어 캐시
- [x] 멀티 스테이지 빌드·경량 final image
- [x] CI/CD lint→test→build→deploy
- [x] dev/staging/prod·시크릿 주입
- [x] 실패 시 롤백·이전 artifact
- [x] FE: build args·env at build time 함정
- [x] **통과선** — Docker·multi-stage·pipeline 30초

## 정리

### 한 줄

**Docker**로 실행 환경을 똑같이 맞추고, **CI/CD**로 검사와 배포를 자동화한다.

### 핵심

- **이미지**: 실행에 필요한 것을 담은 틀. **컨테이너**: 그 틀을 실행한 것.
- **환경 드리프트**: PC와 서버의 환경이 달라지는 문제.
- **레이어 캐시**: 안 바뀐 단계는 재사용한다.
- **멀티 스테이지**: 빌드용과 실행용을 나눠, 최종 이미지에는 결과물만 담는다.
- **CI**: 코드를 자동으로 검사·테스트·빌드한다.
- **CD**: 통과한 결과물을 배포한다.
- **롤백**: 문제가 생기면 이전 버전으로 되돌린다.

### Dockerfile 예시 (Vite)

```dockerfile
# 1단계: 빌드
FROM node:24-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

# 2단계: 실행
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

※ SPA 새로고침을 지원하려면 Nginx `try_files` 설정을 추가해야 한다.

### 흐름

```
코드 push → 검사·테스트 → 이미지 빌드 → 저장소에 업로드 → 배포 → 상태 확인
```

### 자주 생기는 문제

- **내 PC는 되는데 배포 실패**: Node 버전 확인.
- **환경변수가 안 바뀜**: `VITE_*`는 빌드할 때 결정되므로 다시 빌드.
- **비밀값 노출**: `VITE_*`는 브라우저에서 보이므로 비밀값을 넣지 않는다.
- **빌드가 느림**: `package*.json` 복사와 설치를 소스 복사보다 먼저.
- **불필요한 파일 포함**: `.dockerignore`에 `node_modules`, `.env*` 등을 추가.

### 면접 한 방

- **Q:** Docker와 멀티 스테이지를 왜 쓰나요?
- **답:** Docker는 실행 환경 차이를 줄입니다. 멀티 스테이지는 빌드 도구를 빼서 최종 이미지를 가볍고 안전하게 만듭니다.