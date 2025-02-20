Docker는 개발 환경을 설정하고 배포를 간소화하는 데 유용한 도구입니다. 하지만 Docker 이미지가 비대해지고 빌드 시간이 길어질 경우, 비용과 성능 측면에서 문제가 발생할 수 있습니다. 특히, 저희 팀 프로젝트에서는 `Node.js` 기반의 서버 이미지를 생성하면서 다음과 같은 문제를 직면했습니다:

- **이미지 크기:** 초기 Docker 이미지 크기가 1.468GB로 너무 컸습니다.
- **빌드 시간:** 평균 빌드 및 실행 시간이 2분 24초로, 서버 성능이 낮을 경우 빌드 과정에서 서버가 터지는 상황도 발생했습니다.

Docker 이미지 크기와 빌드 시간을 최적화하여 비용과 성능을 개선하고자 경량화 작업을 진행했습니다. 이 글에서는 최적화 과정과 그 결과를 공유합니다.

<details>
<summary>원래 파일 및 크기</summary>

```js
# dockerfile.nginx
FROM node:18 AS build
WORKDIR /app

COPY ./client/package*.json ./

RUN npm ci

COPY ./client ./

RUN npm run build



FROM nginx

WORKDIR /

RUN rm /etc/nginx/conf.d/default.conf

COPY ./nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist ./var/www/html

EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
```
```js
# dockerfile.server
FROM node:18

RUN npm install -g pm2 typescript

WORKDIR /app
RUN mkdir ./server
RUN mkdir ./feed-crawler

COPY ./ecosystem.config.js ./
COPY ./server/package*.json ./server

WORKDIR /app/server
RUN npm install

WORKDIR /app
COPY ./feed-crawler/package*.json ./feed-crawler
WORKDIR /app/feed-crawler
RUN npm install

WORKDIR /app
COPY ./server ./server
COPY ./feed-crawler ./feed-crawler

WORKDIR /app/server
RUN npm run build

WORKDIR /app/feed-crawler
RUN tsc

EXPOSE 8080

WORKDIR /app

CMD ["pm2-runtime", "start", "ecosystem.config.js"]
```
![image](https://github.com/user-attachments/assets/b5e6ce4e-b5c8-4a91-a3f0-f1f2145bdc0b)
![image](https://github.com/user-attachments/assets/1a6e0c29-2d7d-46c3-b124-0aadfd9f0db5)
![image](https://github.com/user-attachments/assets/09f4c64c-3757-4cb8-8061-9eac08632e59)
![image](https://github.com/user-attachments/assets/9b14e91f-e607-45a9-8960-1cda028d10ec)
</details>

## 작은 베이스 이미지 선택

Docker 이미지는 베이스 이미지의 선택에 따라 크기와 성능이 크게 달라질 수 있습니다. Node.js의 경우 다음과 같은 베이스 이미지를 사용할 수 있습니다:

1. **`node:<version>`**
    - Debian 기반의 기본 이미지로, 다양한 패키지와 툴을 포함해 사용이 편리하지만 크기가 큽니다.
2. **`node:<version>-slim`**
    - Debian 기반 이미지를 경량화한 버전으로, Node.js 실행에 필요한 최소 패키지만 포함합니다.
3. **`node:<version>-alpine`**
    - Alpine Linux를 기반으로 한 초경량 이미지로, `musl libc`를 사용해 이미지 크기를 최소화합니다. 다만, 일부 패키지(예: `bcrypt`)는 추가 설정이 필요해 빌드 시간이 늘어날 수 있습니다.

### 베이스 이미지 크기 비교
![image](https://github.com/user-attachments/assets/90b27cf9-744c-4acc-b4f0-986664cade9a)

<details>
<summary>FROM node:18-slim</summary>

![image](https://github.com/user-attachments/assets/d49413f3-1e28-4b60-a9ba-1051e12d3dba)
![image](https://github.com/user-attachments/assets/0abfd3f1-6098-4576-83d6-b7ea34649797)
![image](https://github.com/user-attachments/assets/078855ac-565e-44ae-ab3a-7c326bb5c015)
![image](https://github.com/user-attachments/assets/9acdf5be-f073-4442-a023-00ebd7ebf7ed)
</details>

<details>
<summary>FROM node:18-alpine</summary>

![image](https://github.com/user-attachments/assets/6f1d4af7-f77a-49b6-9e85-6f037e00dfde)
![image](https://github.com/user-attachments/assets/bb125605-f45b-4141-abb9-e74999874491)
![image](https://github.com/user-attachments/assets/58d09a74-db2d-400e-b748-8e340f9f977d)
![image](https://github.com/user-attachments/assets/2ed44f72-ae1d-46f0-8cd8-ea46dd152650)
</details>

베이스 이미지 | 크기 | 예상 최적화 결과
-- | -- | --
node:18 | 1.09GB | -
node:18-slim | 192MB | 약 898MB 감소
node:18-alpine | 127MB | 약 963MB 감소

### 결과: Slim 이미지 선택

프로젝트에서 `bcrypt` 라이브러리를 사용하고 있어, `musl` 관련 추가 설정이 필요한 `alpine` 이미지는 빌드 시간이 더 길었습니다. 따라서 안정성과 빌드 시간을 고려해 `node:18-slim`을 최종적으로 선택했습니다. 결과는 다음과 같습니다:

- **Slim 이미지:**
    - 최종 크기: 570.8MB (약 897.2MB 감소)
    - 평균 빌드 시간: 2분 20초
- **Alpine 이미지:**
    - 최종 크기: 505.7MB (약 962.3MB 감소)
    - 평균 빌드 시간: 2분 43초

---

## 멀티 스테이지 빌드

멀티 스테이지 빌드는 Dockerfile에서 여러 개의 `FROM` 명령을 사용해, 빌드 과정에서 불필요한 파일과 의존성을 최종 이미지에 포함하지 않는 방식입니다. 빌드 환경과 실행 환경을 분리하여 최종 이미지를 경량화할 수 있습니다.

### 적용 방법

1. **빌드 스테이지:**
    - 의존성 설치 및 소스 코드 빌드 진행
    - 불필요한 캐시 데이터 제거 (`npm cache clean --force`)
2. **최종 스테이지:**
    - 빌드된 결과물(`dist`, `node_modules`, `env` 파일 등)만 복사하여 최종 이미지 생성

### 최적화 결과

- 멀티 스테이지 빌드 적용 후, 최종 이미지는 **483.7MB**로 줄어들어 약 **87.1MB 감소**를 달성했습니다.
- 하지만 빌드 시간이 평균 **3분**으로 늘어나는 문제가 있었습니다.
<details>
<summary>멀티 스테이지 사용 결과</summary>

```
FROM node:18-slim AS base

WORKDIR /app
COPY ./server/package*.json ./server/
COPY ./feed-crawler/package*.json ./feed-crawler/

RUN cd ./server && npm ci && npm cache clean --force && cd .. && \
    cd ./feed-crawler && npm ci && npm cache clean --force && cd ..

FROM base AS build

COPY ./server ./server
COPY ./feed-crawler ./feed-crawler

RUN cd ./server && npm run build && cd .. && \
    cd ./feed-crawler && npm install -g typescript && tsc

FROM base AS runner

COPY ./ecosystem.config.js ./
COPY --from=build /app/server/configs ./server/configs
COPY --from=build /app/feed-crawler/.env ./feed-crawler/
COPY --from=build /app/server/dist ./server/dist
COPY --from=build /app/feed-crawler/dist ./feed-crawler/dist

RUN npm install -g pm2

EXPOSE 8080

CMD ["pm2-runtime", "start", "ecosystem.config.js"]
```
![image](https://github.com/user-attachments/assets/d1fe65b0-4986-411e-956c-f9d6bf3046d2)
![image](https://github.com/user-attachments/assets/30c337fe-25ca-48d2-9b9e-ef3b811d36d0)
![image](https://github.com/user-attachments/assets/b4642cda-ba58-4725-bca7-d9077476284a)
![image](https://github.com/user-attachments/assets/f311e6dc-a728-4c29-973b-67391b4b68b8)
</details>

<details>
<summary>멀티 스테이지 + cache clean 결과</summary>

```
# dockerfile.server
FROM node:18-slim as build

RUN npm install -g typescript

WORKDIR /app/feed-crawler
COPY ./feed-crawler/package*.json ./
RUN npm ci

WORKDIR /app/server
COPY ./server/package*.json ./
RUN npm ci

WORKDIR /app
COPY ./server ./server
COPY ./feed-crawler ./feed-crawler

WORKDIR /app/feed-crawler
RUN tsc

WORKDIR /app/server
RUN npm run build

FROM node:18-slim

WORKDIR /app

RUN npm install -g pm2

COPY ./ecosystem.config.js ./

COPY --from=build /app/server/dist ./server/dist
COPY --from=build /app/server/node_modules ./server/node_modules
COPY --from=build /app/server/configs ./server/configs

COPY --from=build /app/feed-crawler/dist ./feed-crawler/dist
COPY --from=build /app/feed-crawler/node_modules ./feed-crawler/node_modules
COPY --from=build /app/feed-crawler/.env ./feed-crawler

EXPOSE 8080

WORKDIR /app

CMD ["pm2-runtime", "start", "ecosystem.config.js"]
```

![image](https://github.com/user-attachments/assets/5f5b79ca-9a61-4861-bd3b-a2cd5e383459)
![image](https://github.com/user-attachments/assets/e06f20ff-6f10-4d87-b1c4-7b85807d2726)
![image](https://github.com/user-attachments/assets/53706ce3-bd66-44e4-a259-d668206c84ce)
![image](https://github.com/user-attachments/assets/ef34e0ec-8705-42ab-9c70-b3ce6c1a013d)

</details>

## Docker Cache

멀티 스테이지로 사이즈를 줄인 경우 캐싱을 사용해도 빌드 시간이 꽤 오래 걸렸습니다. Docker는 레이어 캐싱을 통해 빌드 시간을 단축할 수 있습니다. 각 레이어에서 변경 사항이 없다면 기존 캐시를 재사용하지만, 한 레이어라도 변경되면 이후 모든 레이어가 다시 빌드됩니다. 이를 활용하기 위해 다음 전략을 적용했습니다:

1. **변경이 잦은 레이어를 뒤로 배치**
    - `feed-crawler` 관련 파일은 변경이 거의 없으므로 Dockerfile 상단에 배치
    - `server` 관련 파일은 변경이 잦으므로 하단에 배치
2. **불필요한 캐시 제거**
    - `npm cache clean --force` 명령어로 설치 후 불필요한 캐시 제거

### 캐시 활용 빌드 시간 비교
이미지 타입 | 캐싱 사용 빌드 시간
-- | -- 
Slim 이미지 (변경 없음) | 28초
멀티 스테이지 + Cache Clean | 1분 11초
멀티 스테이지 (변경 없음) | 1분 57초

<details>
<summary>slim 28초</summary>

![image](https://github.com/user-attachments/assets/3b57fac0-e105-41fb-928f-638fe4348a56)

</details>

<details>
<summary>멀티 스테이지 + cache clean 1분 11초</summary>

![image](https://github.com/user-attachments/assets/414864c7-c2f6-4cde-b6e2-f48cdbca8804)
</details>

<details>
<summary>멀티 스테이지 1분 57초</summary>

![image](https://github.com/user-attachments/assets/54cc8d0e-4aba-4240-82c9-2eebe9d46179)

</details>

<details>
<summary>docker cache 크기 및 실행 시간 26초</summary>

```
FROM node:18-slim

EXPOSE 8080

WORKDIR /app
COPY ./ecosystem.config.js ./

WORKDIR /app/feed-crawler
COPY ./feed-crawler/package*.json ./
RUN npm ci && npm cache clean --force && npm install -g pm2 typescript

WORKDIR /app/server
COPY ./server/package*.json ./
RUN npm ci && npm cache clean --force

WORKDIR /app/feed-crawler
COPY ./feed-crawler ./
RUN tsc

WORKDIR /app/server
COPY ./server ./
RUN npm run build

WORKDIR /app

CMD ["pm2-runtime", "start", "ecosystem.config.js"]
```
![image](https://github.com/user-attachments/assets/5b711ec5-7b37-4352-ad95-6638af104886)
![image](https://github.com/user-attachments/assets/e7435811-ac20-456b-9bf5-4d88dc925f55)

#### 캐싱 이용
![image](https://github.com/user-attachments/assets/5d02da7a-a1bb-44a5-8d20-960d06d04743)

</details>

---
### 최적화 결과

최적화를 통해 이미지 크기를 대폭 줄이고, 캐시를 활용해 빌드 시간을 개선할 수 있었습니다.

### 최종 결과 요약

1. **이미지 크기:**
    - 기존: 1.468GB
    - 최적화: 483.7MB
    - 최종 결정: 527.1MB
    - 약 **64% 감소**
2. **빌드 시간:**
    - 기존 평균: 2분 24초
    - 최적화 후: 28초 (Slim 이미지 + 캐시 활용)
3. **비용 절감:**
    - 이미지 크기 감소로 네트워크 전송 비용 절약
    - 빌드 시간 단축으로 서버 리소스 소비 감소

---

### 결론

1. **Slim 이미지 채택:** 안정성과 빌드 시간을 고려해 `node:18-slim`을 선택
2. **멀티 스테이지 빌드:** 실행에 불필요한 파일 제거로 이미지 크기 감소
3. **Docker Cache:** 레이어 재사용으로 빌드 시간 단축

## 출처

https://github.com/docker-library/docs/tree/master/node

https://thearchivelog.dev/article/optimize-docker-image/

https://velog.io/@rookieand/%EB%82%B4%EA%B2%90-%EB%84%88%EB%AC%B4%EB%82%98-%EC%BB%B8%EB%8D%98-NestJS-Docker-Image-%EC%9D%B4%EC%A0%A0-%EC%A2%80-%EC%A4%84%EC%97%AC%EB%B3%B4%EC%9E%90

https://medium.com/@hee98.09.14/docker-layer%EC%99%80-cache-574c12a1e9f7