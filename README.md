# 강의 평가 시스템 API

Node.js / NestJS 기반의 강의 평가 서비스입니다.  
백엔드 API는 AWS EC2에서 PM2로 실행하며, MySQL 데이터베이스와 모니터링 서버를 별도 EC2로 분리하여 운영하는 구성을 기준으로 합니다.

> 이 README는 운영 환경의 실제 IP, DB 비밀번호, SSH 키 파일명 등 민감 정보를 포함하지 않습니다. 환경별 값은 반드시 `.env` 또는 Jenkins Credentials 등 별도 보안 수단으로 관리하세요.

## 프로젝트 개요

강의 평가 시스템은 회원 인증, 게시글/댓글, 사용자 정보 및 관리자 기능을 제공하는 웹 서비스입니다.

백엔드는 NestJS와 TypeORM을 기반으로 구성되어 있으며, MySQL을 데이터베이스로 사용합니다. 인증은 JWT Bearer Token 방식을 사용합니다.

### 주요 기능

- 회원가입 / 로그인
- JWT 기반 사용자 인증
- 사용자 프로필 조회 및 수정
- 게시글 CRUD
- 댓글 작성 및 삭제
- 관리자 권한 관리
- 관리자용 회원 / 게시글 관리
- 서버 및 DB 상태 확인 API

### 주요 기술 스택

| 구분 | 기술 |
| --- | --- |
| Runtime | Node.js 20+ |
| Backend | NestJS |
| ORM | TypeORM |
| Database | MySQL 8.0 |
| Authentication | JWT, Passport |
| Process Manager | PM2 |
| Monitoring | pm2-metrics, Prometheus, Grafana |
| Infrastructure | AWS EC2 |

---

## 아키텍처

운영 환경은 역할에 따라 EC2를 분리합니다.

```mermaid
flowchart LR
    Client[Client]

    subgraph APP[App Server EC2]
        API[NestJS API\nPM2]
        METRICS[pm2-metrics]
    end

    subgraph DB[DB Server EC2]
        MYSQL[(MySQL 8.0)]
    end

    subgraph MON[Monitoring Server EC2]
        PROM[Prometheus]
        GRAFANA[Grafana]
    end

    Client -->|HTTP / HTTPS| API
    API -->|MySQL :3306| MYSQL
    API --> METRICS
    PROM -->|scrape| METRICS
    GRAFANA -->|query| PROM
```

### 서버별 역할

| 서버 | 역할 | 주요 프로세스 |
| --- | --- | --- |
| App Server EC2 | API 실행 및 애플리케이션 메트릭 제공 | NestJS, PM2, pm2-metrics |
| DB Server EC2 | 서비스 데이터 저장 | MySQL |
| Monitoring Server EC2 | 메트릭 수집 및 시각화 | Prometheus, Grafana |

### 네트워크 구성 예시

민감한 주소는 README에 직접 작성하지 않고 아래와 같이 placeholder로 관리합니다.

| 연결 | 포트 | 허용 대상 |
| --- | ---: | --- |
| Client → App Server | `<APP_PORT>` 또는 80/443 | 서비스 정책에 따른 사용자 |
| App Server → DB Server | 3306 | App Server Security Group |
| Monitoring Server → App Server | `<PM2_METRICS_PORT>` | Monitoring Server Security Group |
| Admin → Grafana | 3000 또는 `<GRAFANA_PORT>` | 관리자 IP / 내부 네트워크 |
| Admin → Prometheus | 9090 또는 `<PROMETHEUS_PORT>` | 관리자 IP / 내부 네트워크 |

DB 서버의 3306 포트와 애플리케이션 메트릭 포트는 인터넷 전체에 공개하지 않는 것을 권장합니다.

---

## 프로젝트 구조

```text
study26/
├── backend/                 # NestJS API 서버
│   ├── src/
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── frontend/                # React 클라이언트
├── deploy/                  # 배포 관련 파일
│   ├── SFTP-DEPLOY.md
│   ├── nginx.conf.example
│   └── zip.mjs
├── package.json
└── README.md
```

본 README에서는 백엔드 API와 EC2 운영 환경을 중심으로 설명합니다.

---

## 환경 변수

`backend/.env.example`을 참고하여 운영 서버에 `.env` 파일을 생성합니다.

```env
# Server
HOST=0.0.0.0
PORT=<APP_PORT>
CORS_ORIGINS=<ALLOWED_ORIGIN>

# Database
DB_HOST=<DB_SERVER_PRIVATE_IP>
DB_PORT=3306
DB_USERNAME=<DB_USERNAME>
DB_PASSWORD=<DB_PASSWORD>
DB_DATABASE=<DB_NAME>

# JWT
JWT_SECRET=<JWT_SECRET>
JWT_EXPIRES_IN=1d

# Initial Admin
ADMIN_EMAIL=<ADMIN_EMAIL>
ADMIN_PASSWORD=<ADMIN_PASSWORD>
ADMIN_NAME=<ADMIN_NAME>
```

### 주의

다음 값은 Git 저장소나 README에 직접 작성하지 않습니다.

- 실제 App / DB / Monitoring Server IP
- DB 비밀번호
- JWT Secret
- 관리자 비밀번호
- SSH Private Key 또는 키 파일명
- 기타 운영 환경 Credential

---

## 로컬 실행 방법

### 1. 의존성 설치

```bash
cd backend
npm install
```

### 2. 환경 변수 설정

```bash
cp .env.example .env
```

`.env`에서 로컬 개발 환경에 맞는 DB 및 JWT 설정을 입력합니다.

### 3. 개발 서버 실행

```bash
npm run start:dev
```

또는 프로젝트 루트에서 다음 명령을 사용할 수 있습니다.

```bash
npm install
npm run dev:backend
```

기본 API 포트는 환경 변수 `PORT` 값을 사용합니다.

---

## 운영 빌드 및 실행

### 1. 백엔드 빌드

```bash
cd backend
npm ci
npm run build
```

빌드 결과는 `backend/dist/`에 생성됩니다.

### 2. PM2 실행

```bash
pm2 start dist/main.js --name lecture-api
```

현재 프로세스 확인:

```bash
pm2 status
```

로그 확인:

```bash
pm2 logs lecture-api
```

재시작:

```bash
pm2 restart lecture-api
```

애플리케이션 변경사항을 반영할 때는 환경에 따라 `restart` 또는 `reload`를 사용합니다.

```bash
pm2 reload lecture-api
```

서버 재부팅 이후에도 PM2 프로세스를 복구하려면 운영 환경에 맞게 Startup Script를 등록한 뒤 현재 프로세스 목록을 저장합니다.

```bash
pm2 startup
pm2 save
```

> `pm2 startup` 실행 후 출력되는 명령은 서버 환경에 따라 다르므로 출력 결과를 확인하여 적용하세요.

---

## 배포 ZIP 생성

현재 프로젝트는 루트 스크립트를 이용해 배포용 ZIP을 생성할 수 있습니다.

```bash
npm install
npm run build:zip
```

생성되는 주요 파일:

```text
deploy/
├── backend-deploy.zip
└── frontend-deploy.zip
```

백엔드만 생성하려면 다음 명령을 사용합니다.

```bash
npm run build:zip:backend
```

백엔드 ZIP에는 빌드 결과와 실행에 필요한 패키지 정보가 포함되며, 실제 `.env`는 포함하지 않습니다.

---

## DB Server 설정

DB Server EC2에는 MySQL 8.0을 구성합니다.

예시 데이터베이스 생성:

```sql
CREATE DATABASE <DB_NAME>
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

애플리케이션 전용 DB 계정을 사용하는 것을 권장합니다.

```sql
CREATE USER '<DB_USERNAME>'@'<APP_SERVER_PRIVATE_IP>'
IDENTIFIED BY '<DB_PASSWORD>';

GRANT ALL PRIVILEGES ON <DB_NAME>.*
TO '<DB_USERNAME>'@'<APP_SERVER_PRIVATE_IP>';

FLUSH PRIVILEGES;
```

App Server의 `.env`에서는 `DB_HOST`에 DB Server의 Private IP 또는 내부 DNS 주소를 설정합니다.

```env
DB_HOST=<DB_SERVER_PRIVATE_IP>
DB_PORT=3306
DB_USERNAME=<DB_USERNAME>
DB_PASSWORD=<DB_PASSWORD>
DB_DATABASE=<DB_NAME>
```

운영 환경에서는 DB Server의 3306 인바운드를 App Server에서만 접근할 수 있도록 제한합니다.

---

## 모니터링

모니터링 데이터 흐름은 다음과 같습니다.

```text
NestJS API
   ↓
PM2
   ↓
pm2-metrics
   ↓  Prometheus scrape
Prometheus
   ↓
Grafana
```

### 1. PM2 상태 확인

App Server에서 먼저 애플리케이션이 PM2로 정상 실행 중인지 확인합니다.

```bash
pm2 status
pm2 describe lecture-api
```

필요한 경우 실시간 로그를 확인합니다.

```bash
pm2 logs lecture-api
```

### 2. pm2-metrics 확인

App Server에서 현재 환경에 설정된 metrics endpoint가 응답하는지 확인합니다.

```bash
curl http://localhost:<PM2_METRICS_PORT>/metrics
```

Prometheus 형식의 메트릭이 출력되는지 확인합니다.

> `<PM2_METRICS_PORT>`는 실제 pm2-metrics 설정값으로 교체합니다. 운영 IP와 포트 값은 저장소에 직접 기록하지 않는 것을 권장합니다.

### 3. Prometheus scrape 설정

Monitoring Server의 Prometheus 설정 예시입니다.

```yaml
scrape_configs:
  - job_name: "lecture-api-pm2"
    static_configs:
      - targets:
          - "<APP_SERVER_PRIVATE_IP>:<PM2_METRICS_PORT>"
```

설정 변경 후 Prometheus를 재시작하거나 reload합니다.

Prometheus UI에서 다음을 확인합니다.

```text
Status → Targets
```

`lecture-api-pm2` Target의 상태가 `UP`이면 App Server의 메트릭을 정상적으로 수집하고 있는 상태입니다.

### 4. Grafana 확인

Grafana에서 Prometheus를 Data Source로 연결합니다.

```text
Prometheus URL: <PROMETHEUS_URL>
```

Prometheus가 Grafana와 같은 Monitoring Server에 있는 경우 내부 주소를 사용할 수 있습니다.

Grafana Dashboard에서 PM2 / Node.js 관련 메트릭이 정상적으로 조회되는지 확인합니다.

확인할 수 있는 대표 항목은 다음과 같습니다.

- CPU 사용량
- Memory 사용량
- PM2 Process 상태
- 프로세스 재시작 횟수
- Node.js Process 관련 메트릭

실제 사용 가능한 metric 이름은 설치한 `pm2-metrics` 구성과 exporter가 제공하는 항목을 기준으로 확인합니다.

---

## 상태 확인

애플리케이션 실행 후 API 상태를 확인합니다.

```bash
curl http://localhost:<APP_PORT>/health
```

DB 연결 확인 API가 활성화되어 있다면 다음과 같이 확인할 수 있습니다.

```bash
curl http://localhost:<APP_PORT>/db-check
```

운영 서버 정보 확인:

```bash
curl http://localhost:<APP_PORT>/server-info
```

외부에 노출할 필요가 없는 진단 API는 운영 환경에서 접근 제어를 적용하는 것을 권장합니다.

---

## 트러블슈팅

### PM2 프로세스가 `errored` 상태인 경우

```bash
pm2 status
pm2 logs lecture-api --lines 100
```

주요 확인 항목:

- `.env` 파일 존재 여부
- DB 접속 정보
- Node.js 버전
- `dist/main.js` 빌드 결과 존재 여부
- production dependency 설치 여부

필요하면 다음 순서로 다시 빌드합니다.

```bash
npm ci
npm run build
pm2 restart lecture-api
```

### DB 연결이 실패하는 경우

다음 항목을 순서대로 확인합니다.

1. DB Server의 MySQL 프로세스가 실행 중인지 확인
2. `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_DATABASE` 확인
3. App Server에서 DB Server의 3306 포트에 접근 가능한지 확인
4. DB Server Security Group에서 App Server의 접근이 허용되어 있는지 확인
5. MySQL 계정의 접속 Host와 권한 확인

App Server에서 네트워크 연결만 확인하려면 다음과 같이 테스트할 수 있습니다.

```bash
nc -zv <DB_SERVER_PRIVATE_IP> 3306
```

### Prometheus Target이 `DOWN`인 경우

Monitoring Server에서 다음을 확인합니다.

```bash
curl http://<APP_SERVER_PRIVATE_IP>:<PM2_METRICS_PORT>/metrics
```

응답이 없다면 다음 항목을 점검합니다.

- App Server의 pm2-metrics 프로세스 상태
- metrics endpoint의 실제 포트
- App Server Security Group
- Monitoring Server에서 App Server로의 네트워크 연결
- Prometheus `scrape_configs`의 target 주소

설정 변경 후 Prometheus 설정 오류 여부도 확인합니다.

```bash
promtool check config <PROMETHEUS_CONFIG_PATH>
```

### Grafana에서 데이터가 보이지 않는 경우

다음 순서로 확인합니다.

1. Prometheus의 Target 상태가 `UP`인지 확인
2. Prometheus UI에서 해당 metric을 직접 조회
3. Grafana Prometheus Data Source의 연결 상태 확인
4. Grafana Dashboard Query에 존재하지 않는 metric 이름을 사용하고 있지 않은지 확인
5. Dashboard 시간 범위가 적절한지 확인

### 배포 후 이전 코드가 실행되는 경우

```bash
pm2 describe lecture-api
```

PM2가 실제로 실행 중인 Script Path를 확인합니다.

필요한 경우 현재 프로세스를 제거한 뒤 정확한 경로에서 다시 등록합니다.

```bash
pm2 delete lecture-api
cd <BACKEND_DEPLOY_PATH>
pm2 start dist/main.js --name lecture-api
pm2 save
```

### 환경 변수를 변경했지만 적용되지 않는 경우

PM2로 실행한 프로세스는 환경 변수 변경 후 재시작이 필요할 수 있습니다.

```bash
pm2 restart lecture-api --update-env
```

---

## 보안 체크리스트

- `.env` 파일을 Git에 커밋하지 않습니다.
- DB Password와 JWT Secret을 README에 기록하지 않습니다.
- SSH Private Key와 실제 키 파일명을 저장소에 기록하지 않습니다.
- DB Server는 Private Network를 통해 App Server에서만 접근하도록 제한합니다.
- Monitoring metrics port는 Monitoring Server에서만 접근하도록 제한합니다.
- Prometheus / Grafana 관리 화면은 필요한 관리자만 접근할 수 있도록 제한합니다.
- 운영 환경에서는 TypeORM `synchronize` 대신 migration 사용을 권장합니다.

---

## API 요약

현재 프로젝트에서 제공하는 주요 API는 다음과 같습니다.

| Method | Path | 설명 | 인증 |
| --- | --- | --- | --- |
| POST | `/auth/register` | 회원가입 | X |
| POST | `/auth/login` | 로그인 | X |
| GET | `/users/me` | 내 정보 조회 | O |
| PATCH | `/users/me` | 프로필 수정 | O |
| GET | `/posts` | 게시글 목록 조회 | X |
| GET | `/posts/:id` | 게시글 상세 조회 | X |
| POST | `/posts` | 게시글 작성 | O |
| PATCH | `/posts/:id` | 게시글 수정 | O |
| DELETE | `/posts/:id` | 게시글 삭제 | O |
| POST | `/posts/:postId/comments` | 댓글 작성 | O |
| DELETE | `/comments/:id` | 댓글 삭제 | O |
| GET | `/admin/dashboard` | 관리자 대시보드 | Admin |
| GET | `/health` | API 상태 확인 | X |
| GET | `/db-check` | DB 연결 확인 | X |
| GET | `/server-info` | 서버 정보 확인 | X |

---

## 참고

- 운영 환경의 실제 IP / Credential은 저장소에서 관리하지 않습니다.
- 서버별 세부 설치 절차와 CI/CD 구성은 실제 운영 환경에 맞추어 별도 문서로 분리할 수 있습니다.
- 모니터링 관련 포트와 metric 이름은 실제 `pm2-metrics`, Prometheus 설정을 기준으로 최종 확정해야 합니다.


## Architecture

<mxfile host="app.diagrams.net" modified="2026-08-22T08:10:00.000Z" agent="ChatGPT" version="24.7.17" type="device">
  <diagram id="aws-ops-architecture" name="AWS 운영 구조도">
    <mxGraphModel dx="1600" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1600" pageHeight="900" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- Title -->
        <mxCell id="title" value="AWS 기반 서비스 운영 구조" style="text;html=1;align=center;verticalAlign=middle;fontSize=24;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="500" y="20" width="600" height="40" as="geometry"/>
        </mxCell>

        <!-- User / Operator -->
        <mxCell id="user" value="사용자" style="ellipse;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=16;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="60" y="120" width="120" height="60" as="geometry"/>
        </mxCell>

        <mxCell id="operator" value="개발자 / 운영자" style="ellipse;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;fontSize=16;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="60" y="650" width="150" height="70" as="geometry"/>
        </mxCell>

        <!-- AWS Cloud boundary -->
        <mxCell id="aws" value="AWS Cloud / VPC" style="swimlane;html=1;startSize=32;rounded=1;horizontal=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=16;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="240" y="80" width="1300" height="740" as="geometry"/>
        </mxCell>

        <!-- ALB -->
        <mxCell id="alb" value="Application Load Balancer
&lt;ALB_DNS_NAME&gt;" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;fontSize=15;fontStyle=1;" vertex="1" parent="aws">
          <mxGeometry x="70" y="55" width="220" height="80" as="geometry"/>
        </mxCell>

        <!-- Backend Group -->
        <mxCell id="backendGroup" value="Backend Tier" style="swimlane;html=1;startSize=28;rounded=1;fillColor=#e1d5e7;strokeColor=#9673a6;fontSize=15;fontStyle=1;" vertex="1" parent="aws">
          <mxGeometry x="360" y="45" width="480" height="470" as="geometry"/>
        </mxCell>

        <!-- Backend EC2 A -->
        <mxCell id="beA" value="Backend Server EC2 A
&lt;BACKEND_A_PRIVATE_IP&gt;" style="swimlane;html=1;startSize=44;rounded=1;fillColor=#f5f5f5;strokeColor=#666666;fontSize=14;fontStyle=1;" vertex="1" parent="backendGroup">
          <mxGeometry x="25" y="45" width="205" height="390" as="geometry"/>
        </mxCell>
        <mxCell id="beA_nginx" value="Nginx" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="beA">
          <mxGeometry x="20" y="60" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beA_front" value="Frontend 정적 파일" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="beA">
          <mxGeometry x="20" y="115" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beA_api" value="NestJS Backend API" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;" vertex="1" parent="beA">
          <mxGeometry x="20" y="170" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beA_pm2" value="PM2" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="beA">
          <mxGeometry x="20" y="225" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beA_metrics" value="PM2 Metrics Exporter
/metrics : &lt;METRICS_PORT&gt;" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;" vertex="1" parent="beA">
          <mxGeometry x="20" y="280" width="165" height="60" as="geometry"/>
        </mxCell>

        <!-- Backend EC2 B -->
        <mxCell id="beB" value="Backend Server EC2 B
&lt;BACKEND_B_PRIVATE_IP&gt;" style="swimlane;html=1;startSize=44;rounded=1;fillColor=#f5f5f5;strokeColor=#666666;fontSize=14;fontStyle=1;" vertex="1" parent="backendGroup">
          <mxGeometry x="250" y="45" width="205" height="390" as="geometry"/>
        </mxCell>
        <mxCell id="beB_nginx" value="Nginx" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="beB">
          <mxGeometry x="20" y="60" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beB_front" value="Frontend 정적 파일" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="beB">
          <mxGeometry x="20" y="115" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beB_api" value="NestJS Backend API" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;" vertex="1" parent="beB">
          <mxGeometry x="20" y="170" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beB_pm2" value="PM2" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="beB">
          <mxGeometry x="20" y="225" width="165" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="beB_metrics" value="PM2 Metrics Exporter
/metrics : &lt;METRICS_PORT&gt;" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;" vertex="1" parent="beB">
          <mxGeometry x="20" y="280" width="165" height="60" as="geometry"/>
        </mxCell>

        <!-- DB server -->
        <mxCell id="db" value="DB Server EC2
&lt;DB_PRIVATE_IP&gt;" style="swimlane;html=1;startSize=44;rounded=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=14;fontStyle=1;" vertex="1" parent="aws">
          <mxGeometry x="905" y="75" width="260" height="180" as="geometry"/>
        </mxCell>
        <mxCell id="mysql" value="MySQL
:3306
&lt;DB_NAME&gt;" style="shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;backgroundOutline=1;size=15;fillColor=#fff2cc;strokeColor=#d6b656;fontStyle=1;" vertex="1" parent="db">
          <mxGeometry x="45" y="65" width="170" height="80" as="geometry"/>
        </mxCell>

        <!-- Monitoring server -->
        <mxCell id="mon" value="Monitoring Server EC2
&lt;MONITORING_PRIVATE_IP&gt;" style="swimlane;html=1;startSize=44;rounded=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=14;fontStyle=1;" vertex="1" parent="aws">
          <mxGeometry x="885" y="330" width="310" height="330" as="geometry"/>
        </mxCell>
        <mxCell id="mon_nginx" value="Nginx" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="mon">
          <mxGeometry x="35" y="65" width="240" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="prom" value="Prometheus
Scrape &amp; Query" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;fontStyle=1;" vertex="1" parent="mon">
          <mxGeometry x="35" y="125" width="240" height="55" as="geometry"/>
        </mxCell>
        <mxCell id="tsdb" value="Prometheus TSDB
Internal Storage" style="shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;backgroundOutline=1;size=15;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="mon">
          <mxGeometry x="55" y="195" width="200" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="grafana" value="Grafana Dashboard" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;fontStyle=1;" vertex="1" parent="mon">
          <mxGeometry x="35" y="270" width="240" height="45" as="geometry"/>
        </mxCell>

        <!-- Legend / Ops notes -->
        <mxCell id="opsnote" value="운영 작업
• Grafana 대시보드 상태 확인
• SSH → Backend EC2
• PM2 로그 / 애플리케이션 로그 확인
• 재시작 또는 배포 수행

SSH Key: &lt;SSH_KEY_PLACEHOLDER&gt;" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;fontSize=13;align=left;spacingLeft=10;" vertex="1" parent="aws">
          <mxGeometry x="70" y="570" width="640" height="125" as="geometry"/>
        </mxCell>

        <!-- Edges -->
        <mxCell id="e_user_alb" value="HTTP/HTTPS" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeWidth=2;" edge="1" parent="1" source="user" target="alb">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e_alb_a" value="트래픽 분산" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeWidth=2;" edge="1" parent="aws" source="alb" target="beA_nginx">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_alb_b" value="트래픽 분산" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeWidth=2;" edge="1" parent="aws" source="alb" target="beB_nginx">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e_a_api_db" value="MySQL :3306" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#82b366;strokeWidth=2;" edge="1" parent="aws" source="beA_api" target="mysql">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_b_api_db" value="MySQL :3306" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#82b366;strokeWidth=2;" edge="1" parent="aws" source="beB_api" target="mysql">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e_prom_a" value="scrape /metrics" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;dashed=1;strokeColor=#d79b00;strokeWidth=2;" edge="1" parent="aws" source="prom" target="beA_metrics">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_prom_b" value="scrape /metrics" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;dashed=1;strokeColor=#d79b00;strokeWidth=2;" edge="1" parent="aws" source="prom" target="beB_metrics">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_prom_tsdb" value="store" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#d79b00;" edge="1" parent="mon" source="prom" target="tsdb">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_graf_prom" value="query" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#9673a6;strokeWidth=2;" edge="1" parent="mon" source="grafana" target="prom">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e_op_graf" value="Dashboard 확인" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#b85450;strokeWidth=2;" edge="1" parent="1" source="operator" target="grafana">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_op_a" value="SSH / 로그 확인 / 재시작 / 배포" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#b85450;strokeWidth=2;" edge="1" parent="1" source="operator" target="beA">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_op_b" value="SSH / 로그 확인 / 재시작 / 배포" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;endArrow=block;endFill=1;strokeColor=#b85450;strokeWidth=2;" edge="1" parent="1" source="operator" target="beB">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- Internal component relationships -->
        <mxCell id="e_a_ng_front" value="serve static" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#6c8ebf;" edge="1" parent="beA" source="beA_nginx" target="beA_front">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_a_ng_api" value="/api proxy" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#b85450;" edge="1" parent="beA" source="beA_nginx" target="beA_api">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_a_pm_api" value="manage" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#d6b656;" edge="1" parent="beA" source="beA_pm2" target="beA_api">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_a_pm_metric" value="process metrics" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#9673a6;" edge="1" parent="beA" source="beA_pm2" target="beA_metrics">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e_b_ng_front" value="serve static" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#6c8ebf;" edge="1" parent="beB" source="beB_nginx" target="beB_front">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_b_ng_api" value="/api proxy" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#b85450;" edge="1" parent="beB" source="beB_nginx" target="beB_api">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_b_pm_api" value="manage" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#d6b656;" edge="1" parent="beB" source="beB_pm2" target="beB_api">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="e_b_pm_metric" value="process metrics" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=block;endFill=1;strokeColor=#9673a6;" edge="1" parent="beB" source="beB_pm2" target="beB_metrics">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
