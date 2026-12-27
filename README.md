# IBM API Connect — Sample APIs

다섯 개의 샘플 API를 제공합니다. 각 API는 IBM API Connect에 바로 등록할 수 있도록 설계되었습니다.

**기준 버전: IBM API Connect 12.1.1.5** (2026년 12월 17일 출시). 새 기능과 보안 수정은 [apic/README.md](apic/README.md#12115에서-달라진-점)에 정리했습니다.

---

## 구성

```
.
├── api1-library/      ← Node.js + Express    | 직관적인 도서관 관리 REST API
├── api2-salary/       ← Python + FastAPI     | Keycloak OAuth2/OIDC + RBAC 연봉 관리 REST API
├── api3-tours/        ← Node.js + Express    | 크루즈 여행사 관리 REST API
├── api4-graphql/      ← Node.js + Apollo v4  | 크루즈 여행사 GraphQL API
├── api5-odata/        ← Node.js + Express    | OData 4.0 제품 카탈로그 API
├── local-dev/         ← Docker Compose로 로컬 전체 환경 실행 (Keycloak 포함)
└── apic/              ← IBM API Connect 게이트웨이별 명세와 정책 YAML 파일
```

### 30초 로컬 시작

```bash
# API 1 — Library (포트 3000)
cd api1-library && npm install && npm start

# API 2 — Salary (포트 8001, Keycloak 필요)
cd local-dev && docker compose up --build
./init-keycloak.sh

# API 3 — Tours REST (포트 3002, 의존성 없음)
cd api3-tours && npm install && npm start

# API 4 — Tours GraphQL (포트 4000, 의존성 없음)
cd api4-graphql && npm install && npm start

# API 5 — OData Product Catalog (포트 3003, 의존성 없음)
cd api5-odata && npm install && npm start
```

→ Keycloak 포함 전체 환경: [local-dev/README.md](local-dev/README.md)

---

## API 1 — Library Management API

**목적:** 인증 없이 사용 가능한 직관적인 CRUD API 시연  
**기술 스택:** Node.js 18 + Express 4  
**포트:** `3000`

### 빠른 시작
```bash
cd api1-library
npm install
npm start
```

### 주요 엔드포인트
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /books` | 도서 목록 (필터/페이징) |
| `POST /books` | 도서 등록 |
| `PATCH /books/:id` | 재고 조정 등 부분 수정 |
| `DELETE /books/:id` | 도서 삭제 (대출 중이면 409 반환) |
| `POST /loans` | 대출 신청 |
| `PATCH /loans/:id/return` | 반납 처리 |

→ 자세한 내용: [api1-library/README.md](api1-library/README.md)

---

## API 2 — Salary Management API

**목적:** OAuth2 JWT + 역할 기반 권한 관리(RBAC) 시연
**기술 스택:** Python 3.11 + FastAPI + Keycloak JWKS(RS256)
**포트:** `8001`
**API 문서:** http://localhost:8001/docs (Swagger UI 자동 제공)

### 빠른 시작
```bash
cd api2-salary
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```

### 역할 권한 요약
```
employee  → 본인 연봉만 조회/수정 가능
manager   → 소속 팀 전체 연봉 조회/수정 가능
hr_system → 전체 조회/수정/삭제 가능 (퇴사 처리 등)
```

→ 자세한 내용: [api2-salary/README.md](api2-salary/README.md)

---

## API 3 — Tours Management API

**목적:** 크루즈 여행사 API — 상품/고객/예약 관리 CRUD 시연
**기술 스택:** Node.js 18 + Express 4 (in-memory, 의존성 없음)
**포트:** `3002`
**원본:** [nodetours](https://github.com/przemekulik/nodetours) 기반 (MongoDB/GraphQL 제거, REST 순수 재구성)

### 빠른 시작
```bash
cd api3-tours
npm install
npm start
```

### 주요 엔드포인트
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /cruises` | 크루즈 상품 목록 (필터: startDate, endDate, startPort, numDays) |
| `GET /cruises/:id` | 크루즈 단건 조회 |
| `GET /customers` | 고객 목록 |
| `POST /customers` | 고객 등록 (이메일 중복 → 409) |
| `PUT /customers/:id` | 고객 정보 수정 |
| `DELETE /customers/:id` | 고객 삭제 (예약 있으면 409) |
| `GET /bookings` | 예약 목록 (필터: cruiseID, customerID) |
| `POST /bookings` | 예약 생성 |
| `PUT /bookings/:id` | 예약 수정 |
| `DELETE /bookings/:id` | 예약 취소 |

→ 자세한 내용: [api3-tours/README.md](api3-tours/README.md)

---

## API 4 — Tours GraphQL API

**목적:** GraphQL의 핵심 기능 시연 (Query/Mutation/Type resolver/Custom Scalars)
**기술 스택:** Node.js 18 + Apollo Server v4 + Express 4 (in-memory, 의존성 없음)
**포트:** `4000`

### 빠른 시작
```bash
cd api4-graphql
npm install
npm start
# → http://localhost:4000/graphql (Apollo Sandbox 자동 실행)
```

### 주요 Operation
| Operation | 설명 |
|-----------|------|
| `query { cruises { ... } }` | 크루즈 목록 (필터/페이징) |
| `query { customer(emailAddress: ...) { bookings { cruise { ... } } } }` | 고객+예약+크루즈 한 번에 조회 |
| `mutation { createBooking(input: ...) { ... } }` | 예약 생성 (비즈니스 검증 포함) |
| `mutation { deleteCustomer(emailAddress: ...) { ... } }` | 고객 삭제 (활성 예약 있으면 거부) |

### GraphQL vs REST 핵심 차이
- **한 번의 요청으로 관계 데이터 모두 조회** — N+1 문제 없음
- **필요한 필드만 선택** — 과다/과소 fetch 방지
- **스키마가 곧 문서** — Apollo Sandbox에서 자동 탐색 가능

→ 자세한 내용: [api4-graphql/README.md](api4-graphql/README.md) · [스키마 레퍼런스](api4-graphql/SCHEMA.md)

---

## API 5 — OData 4.0 Product Catalog API

**목적:** OData 4.0 쿼리 옵션(`$filter`, `$select`, `$orderby`, `$expand` 등) 시연
**기술 스택:** Node.js 18 + Express 4 (in-memory, 의존성 없음)
**포트:** `3003`

> **IBM API Connect 등록 시 참고:** IBM API Connect 12.1.1.5 기준, DataPower API Gateway는 별도의 "OData API" 타입을 지원하지 않습니다.
> 이 API는 **REST API(OpenAPI 3.0)** 로 등록하며, OData 쿼리 파라미터(`$filter`, `$expand` 등)는 `invoke` 정책의 **Parameter control**을 통해 백엔드로 그대로 전달됩니다.

### 빠른 시작
```bash
cd api5-odata
npm install
npm start
# → http://localhost:3003 (OData 서비스 문서)
```

### 주요 엔드포인트
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /` | OData 서비스 문서 (엔티티 셋 목록) |
| `GET /$metadata` | CSDL XML 메타데이터 문서 |
| `GET /Products` | 제품 목록 (`$filter`, `$select`, `$orderby`, `$top`, `$skip`, `$count`, `$expand` 지원) |
| `GET /Products/{id}` | 제품 단건 조회 |
| `POST /Products` | 제품 생성 |
| `PATCH /Products/{id}` | 제품 부분 수정 |
| `DELETE /Products/{id}` | 제품 삭제 |
| `GET /Categories` | 카테고리 목록 (OData 쿼리 옵션 지원) |
| `GET /Categories/{id}/Products` | 카테고리별 제품 목록 (네비게이션 프로퍼티) |

### OData vs REST 핵심 차이
- **표준화된 쿼리 문법** — `$filter`, `$orderby`, `$select` 로 클라이언트가 직접 데이터 형태를 제어
- **`$expand` 로 관계 데이터 인라인** — 별도 요청 없이 연관 엔티티 포함
- **`/$metadata` 로 스키마 자동 노출** — CSDL XML 기반 자동 문서화

→ 자세한 내용: [api5-odata/README.md](api5-odata/README.md)

---

## IBM API Connect 등록, 구성 및 관리 가이드

이 저장소의 5개 샘플 API는 IBM API Connect(DataPower API Gateway, webMethods API Gateway, DataPower Nano Gateway)에 맞춤형으로 등록하고 관리할 수 있도록 사전 구성된 명세서와 정책 파일(`apic/` 폴더)을 제공합니다.

---

### 1. 게이트웨이 유형 및 프로토콜 지원 기준 (12.1.1.5)

* **DataPower API Gateway**: 엔터프라이즈 표준 게이트웨이. REST, GraphQL(전용 정책 및 SDL 지원), OData(REST 프록시), SOAP 지원. Keycloak/OAuth2 연동 지원.
* **webMethods API Gateway**: 하이브리드 통합 게이트웨이. REST, GraphQL(SDL 임포트), OData 4.0(EDMX 메타데이터 네이티브 지원).
* **DataPower Nano Gateway**: 클라우드 네이티브 초경량 게이트웨이. OpenAPI 3.0 REST 전용 (GraphQL 및 OData는 일반 REST 프록시로 중계). 12.1.1.5부터 vanity endpoint(사용자 지정 도메인) 지원.

webMethods API Gateway와 Nano Gateway용 API는 **IBM API Studio**에서 만들고 게시합니다. DataPower용 API도 API Studio에서 작업하는 것이 기본이며, 예전 Develop 화면은 기능 플래그를 켜야 나타납니다.

---

### 2. API 등록 방법

상세한 스크린샷 가이드 및 단계별 설명은 [apic/APIC_API_등록_배포_가이드.md](apic/APIC_API_등록_배포_가이드.md)를 참조하세요.

#### 방법 A: 정책까지 포함된 YAML로 등록 (권장)
게이트웨이별 정책이 포함된 사전 구성 YAML을 불러와 등록합니다.

| Gateway 유형 | 추천 소스 경로 (`apic/`) | 특징 |
|-------------|-------------------------|------|
| **DataPower API Gateway** | `apic/datapower/api{1~3}-datapower-oas3.0.yaml`, `api{4~5}-datapower.yaml` | 명세 안에 assembly 포함. `target-url` 속성, 헤더 주입, GraphQL 쿼리 깊이 검증 |
| **webMethods API Gateway** | `apic/webmethods/api{1~5}-webmethods.yaml` + `api{1~5}-webmethods-project.yaml` | 명세와 정책 분리. `StagedPolicySequence`, `IAM`, `RateLimit`, `Log` |
| **Nano Gateway** | `apic/nano/api{1~5}-nano.yaml` + `api{1~5}-nano-project.yaml` | 명세와 정책 분리. `FreeFlowPolicySequence`, `LuaScript`, `EnforceCircuitBreaker`, JSONata URL |

* **GUI(API Studio) 등록:**
  * DataPower: **Quick start** → **Import** → **Import API**에서 YAML 파일 업로드
  * webMethods / Nano: **Quick start** → **Import** → **Project with existing files**에서 명세 파일과 `*-project.yaml` 파일을 함께 업로드
* **CLI(`apic`) 등록 및 게시 (DataPower):**
  ```bash
  # 1. 관리 서버 로그인 (사설 CA를 쓰는 서버라면 --certificate-authority ca.crt 추가)
  apic login --server <mgmt-server-url> --username <user> --password <pwd> --realm provider/default-idp-2

  # 2. API 초안(Draft) 생성
  apic draft-apis:create apic/datapower/api1-datapower-oas3.0.yaml --server <mgmt-server-url> --org <my-org>

  # 3. API를 담은 Product 파일 생성
  apic create:product --title "Library Product" --apis apic/datapower/api1-datapower-oas3.0.yaml --filename library-product.yaml

  # 4. 카탈로그에 게시(Publish)
  apic products:publish library-product.yaml --server <mgmt-server-url> --org <my-org> --catalog sandbox
  ```

#### 방법 B: 원본 OpenAPI / GraphQL 명세서로 직접 등록
각 API 디렉토리의 표준 명세서 파일로부터 생성합니다.

* **API 1 (Library):** `api1-library/openapi.yaml` (OpenAPI 3.0 REST)
* **API 2 (Salary):** `api2-salary/openapi.yaml` (OpenAPI 3.0 REST + OAuth2 SecurityScheme)
* **API 3 (Tours):** `api3-tours/openapi.yaml` (OpenAPI 3.0 REST)
* **API 4 (GraphQL):** `api4-graphql/src/schema/schema.graphql` (GraphQL SDL 직접 임포트)
* **API 5 (OData):** `api5-odata/openapi.yaml` (REST 프록시로 등록) 또는 `GET http://<backend>:3003/$metadata` (webMethods OData 임포트)

---

### 3. API 정책 구성 및 보안 설정

1. **DataPower Assembly 정책 구성:**
   * **호출 한도**: Plan에 설정하면 자동 적용 (추가 한도가 필요할 때만 `ratelimit` 정책 사용)
   * **`set-variable`**: 백엔드 전달 전 헤더 주입(`X-API-Gateway` 등)
   * **`invoke`**: 백엔드 서비스 호출 (`target-url` 변수 연동)
   * *(OData 5번 API 필수)*: `invoke` 정책의 **Parameter control**을 빈 blocklist로 설정하여 `$filter`, `$select`, `$expand` 등 시스템 쿼리가 손실되지 않도록 유지 (기본값인 빈 allowlist는 쿼리 파라미터를 모두 제거)

2. **webMethods / Nano 정책 구성:** `*-project.yaml`의 정책 흐름(`StagedPolicySequence` / `FreeFlowPolicySequence`)에서 설정. 정책 대응표는 [apic/README.md](apic/README.md) 참조

3. **인증 및 인가 (Keycloak 연동 - API 2 Salary):**
   * Keycloak을 Third-Party OAuth Provider 또는 OIDC 레지스트리로 연동 (`apic/keycloak/` 참조)
   * DataPower: security scheme의 `x-ibm-oauth-provider` 또는 `jwt-validate` 정책으로 토큰을 검증하고, GatewayScript(`keycloak-rbac-policy.yaml`)로 역할(`employee`, `manager`, `hr_system`) 검증
   * webMethods: `IAM` 정책 / Nano: `ExtractIdentity` → `Authenticate` → `Authorize` 정책으로 토큰 검증

---

### 4. 카탈로그 환경 변수 관리 (Catalog Properties)

개발(Dev), 스테이징(Staging), 운영(Prod) 환경별 백엔드 URL 분리는 **Catalog settings > Properties**를 통해 코드 수정 없이 제어합니다. (DataPower용 API 기준. webMethods와 Nano는 `Invoke` 정책의 `url`을 수정합니다.)

| Property 이름 | 설명 | 개발(Dev) 예시 | 운영(Prod) 예시 |
|---------------|------|---------------|----------------|
| `target-url` (Library) | API 1 백엔드 주소 | `http://library-api:3000` | `https://library.corp.com` |
| `target-url` (Salary) | API 2 백엔드 주소 | `http://salary-api:8001` | `https://salary.corp.com` |
| `keycloak-issuer` | Keycloak Issuer URL | `http://keycloak:8080/realms/corp` | `https://sso.corp.com/realms/corp` |
| `target-url` (Tours) | API 3 백엔드 주소 | `http://tours-api:3002` | `https://tours.corp.com` |
| `target-url` (GraphQL) | API 4 백엔드 주소 | `http://graphql-api:4000` | `https://graphql.corp.com` |
| `target-url` (OData) | API 5 백엔드 주소 | `http://odata-api:3003` | `https://odata.corp.com` |

---

### 5. 제품(Product) 구성 및 라이프사이클 관리

* **Product 패키징**: 하나 이상의 API(예: Tours REST + GraphQL, Library 등)를 묶어 **Plan**(요금제/호출 한도)을 정의
* **라이프사이클 관리**:
  * `Draft` → `Staged` (카탈로그 준비) → `Published` (개발자 포털 노출 및 서비스 개시)
  * `Deprecated` (신규 구독 차단) → `Retired` (서비스 종료)
* **Developer Portal 연동**: 개발자 포털을 통해 외부 개발자/사내 팀에 API 문서 자동 노출, Client ID 발급 및 구독 셀프서비스 제공 (12.1의 새 Developer Portal과 기존 CMS Portal 중 선택)

→ 게이트웨이별 상세 비교 및 YAML 샘플: [apic/README.md](apic/README.md)
→ Keycloak 상세 연동 구성: [apic/keycloak/README.md](apic/keycloak/README.md)

---

## 요구 사항

| API | 런타임 | 최소 버전 |
|-----|--------|---------|
| API 1 | Node.js | 18+ |
| API 2 | Python | 3.11+ |
| API 3 | Node.js | 18+ |
| API 4 | Node.js | 18+ |
| API 5 | Node.js | 18+ |

---

## 배포 가이드

이 프로젝트는 세 가지 IBM API Connect 구성 환경을 모두 지원합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│  시나리오 A — IBM API Connect on OpenShift (OCP)                │
│                                                                  │
│   OCP Cluster                                                    │
│   ┌──────────────┐    Route(HTTPS)    ┌──────────────────────┐  │
│   │  APIC        │ ◄────────────────► │  sample-apis NS      │  │
│   │  (OCP 설치)  │                    │  ┌────────────────┐   │  │
│   └──────────────┘                    │  │ library-api Pod│   │  │
│                                       │  │ salary-api Pod │   │  │
│                                       │  └────────────────┘   │  │
│                                       └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  시나리오 B — 표준 Kubernetes 클러스터 (EKS/GKE/AKS/온프레미스) │
│                                                                  │
│   K8s Cluster                                                    │
│   ┌──────────────┐  Ingress(HTTPS)  ┌──────────────────────┐    │
│   │  APIC        │ ◄──────────────► │  sample-apis NS      │    │
│   │  (K8s 설치)  │                  │  ┌────────────────┐   │    │
│   └──────────────┘                  │  │ library-api Pod│   │    │
│                                     │  │ salary-api Pod │   │    │
│                                     │  └────────────────┘   │    │
│                                     └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  시나리오 C — IBM API Connect OVA + 별도 Linux VM               │
│                                                                  │
│   VM-1: APIC OVA          VM-2: API Server (Linux)              │
│   ┌──────────────┐         ┌──────────────────────────┐         │
│   │  IBM API     │  HTTP   │  library-api  (port 3000)│         │
│   │  Connect OVA │ ◄──────►│  salary-api   (port 8000)│         │
│   └──────────────┘         │  (systemd 서비스로 운영) │         │
│                             └──────────────────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

---

### 시나리오 A — OpenShift 배포

#### 전체 파일 구조

```
api1-library/
├── Dockerfile
├── openshift/
│   ├── imagestream.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── route.yaml
...

api2-salary/
├── Dockerfile
├── openshift/
│   ├── imagestream-and-configmap.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── route.yaml
...
```

#### 순서대로 배포하기

```bash
# 1. 네임스페이스 생성
oc new-project sample-apis

# 2. API 2 Keycloak ConfigMap 적용 (URL/Realm 먼저 수정)
oc apply -f api2-salary/openshift/imagestream-and-configmap.yaml -n sample-apis

# 3. 이미지 빌드 (OpenShift 내부 빌드 사용 시)
oc new-build --name=library-api --binary --strategy=docker -n sample-apis
oc start-build library-api --from-dir=./api1-library --follow -n sample-apis

oc new-build --name=salary-api --binary --strategy=docker -n sample-apis
oc start-build salary-api --from-dir=./api2-salary --follow -n sample-apis

# 4. API 1 매니페스트 적용
oc apply -f api1-library/openshift/ -n sample-apis

# 5. API 2 매니페스트 적용
oc apply -f api2-salary/openshift/ -n sample-apis

# 6. Route 확인
oc get routes -n sample-apis
```

#### Route URL 수정 필요 항목

배포 전 아래 파일의 `host:` 값을 실제 클러스터 도메인으로 변경하세요.

| 파일 | 기본값 | 변경 예시 |
|------|--------|---------|
| `api1-library/openshift/route.yaml` | `library-api.apps.your-cluster.example.com` | `library-api.apps.ocp.corp.com` |
| `api2-salary/openshift/route.yaml` | `salary-api.apps.your-cluster.example.com` | `salary-api.apps.ocp.corp.com` |

또는 `host:` 항목을 삭제하면 OpenShift가 자동으로 도메인을 할당합니다.

#### OpenShift 컨테이너 보안 고려 사항

모든 Deployment는 다음 보안 정책을 준수합니다:
- `runAsNonRoot: true` — root 로 실행 금지
- `allowPrivilegeEscalation: false` — 권한 상승 금지
- `capabilities.drop: [ALL]` — 모든 Linux 캐퍼빌리티 제거
- `seccompProfile: RuntimeDefault` — 기본 syscall 필터 적용

---

### 시나리오 B — Kubernetes 배포

#### OpenShift vs Kubernetes 핵심 차이

| 항목 | OpenShift | Kubernetes |
|------|-----------|-----------|
| 외부 노출 | `Route` (자동 TLS) | `Ingress` (Controller 필요) |
| 이미지 관리 | `ImageStream` | 레지스트리 직접 참조 |
| 이미지 빌드 | `oc new-build` | 로컬/CI 빌드 후 push |
| 네임스페이스 | `oc new-project` | `kubectl create namespace` |
| 보안 정책 | SCC | PodSecurityAdmission |

#### 전체 파일 구조

```
api1-library/
├── Dockerfile
├── kubernetes/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
...

api2-salary/
├── Dockerfile
├── kubernetes/
│   ├── namespace.yaml
│   ├── configmap.yaml        ← Keycloak 설정
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
...
```

#### 순서대로 배포하기

```bash
# 1. 네임스페이스 생성
kubectl apply -f api1-library/kubernetes/namespace.yaml

# 2. API 2 Keycloak ConfigMap 적용 (URL/Realm 먼저 수정)
# vi api2-salary/kubernetes/configmap.yaml  ← keycloak-url 등 수정
kubectl apply -f api2-salary/kubernetes/configmap.yaml -n sample-apis

# 3. 이미지 빌드 & Push
docker build -t your-registry.example.com/sample-apis/library-api:latest ./api1-library
docker push your-registry.example.com/sample-apis/library-api:latest

docker build -t your-registry.example.com/sample-apis/salary-api:latest ./api2-salary
docker push your-registry.example.com/sample-apis/salary-api:latest

# 4. deployment.yaml의 image: 경로를 위에서 push한 이미지로 수정 후 적용
kubectl apply -f api1-library/kubernetes/ -n sample-apis
kubectl apply -f api2-salary/kubernetes/ -n sample-apis

# 5. Ingress 확인 (ADDRESS 할당 대기)
kubectl get ingress -n sample-apis
```

#### Ingress host 수정 필요 항목

| 파일 | 기본값 | 변경 예시 |
|------|--------|---------|
| `api1-library/kubernetes/ingress.yaml` | `library-api.your-cluster.example.com` | `library-api.k8s.corp.com` |
| `api2-salary/kubernetes/ingress.yaml` | `salary-api.your-cluster.example.com` | `salary-api.k8s.corp.com` |

---

### 시나리오 C — Linux VM 배포

#### 전체 파일 구조

```
api1-library/
├── deploy/vm/
│   ├── install.sh            ← 자동 설치 스크립트
│   ├── library-api.service   ← systemd 유닛 파일
│   └── library-api.env       ← 환경변수 템플릿
...

api2-salary/
├── deploy/vm/
│   ├── install.sh            ← 자동 설치 스크립트
│   ├── salary-api.service    ← systemd 유닛 파일
│   └── salary-api.env        ← 환경변수 템플릿 (KEYCLOAK_URL 포함)
...
```

#### VM 사양 권장

| 항목 | 권장 사양 |
|------|---------|
| OS | RHEL 8/9, Rocky Linux 8/9, Ubuntu 22.04 LTS |
| CPU | 2 vCPU 이상 |
| Memory | 2 GB 이상 |
| Disk | 20 GB 이상 |
| 네트워크 | IBM API Connect VM과 동일 네트워크 세그먼트 또는 라우팅 가능 |

#### 설치 순서

```bash
# ── VM에 소스 전송 ────────────────────────────────────────────────
scp -r ./api1-library user@<VM_IP>:/tmp/
scp -r ./api2-salary  user@<VM_IP>:/tmp/
ssh user@<VM_IP>

# ── API 2: Keycloak 주소 먼저 설정 ─────────────────────────────────
vi /tmp/api2-salary/deploy/vm/salary-api.env
# KEYCLOAK_URL, KEYCLOAK_REALM, KEYCLOAK_AUDIENCE 값을 환경에 맞게 수정

# ── API 1 설치 ────────────────────────────────────────────────────
cd /tmp/api1-library
chmod +x deploy/vm/install.sh
sudo ./deploy/vm/install.sh

# ── API 2 설치 ────────────────────────────────────────────────────
cd /tmp/api2-salary
chmod +x deploy/vm/install.sh
sudo ./deploy/vm/install.sh

# ── API 3 설치 ────────────────────────────────────────────────────
cd /tmp/api3-tours
chmod +x deploy/vm/install.sh
sudo ./deploy/vm/install.sh

# ── 설치 후 확인 ──────────────────────────────────────────────────
curl http://localhost:3000/health   # API 1
curl http://localhost:8000/health   # API 2 (systemd 서비스는 8000 포트 사용)
curl http://localhost:3002/health   # API 3
```

#### 방화벽 설정 (세 API 포트 모두)

```bash
# RHEL/Rocky (firewalld)
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --permanent --add-port=8000/tcp
sudo firewall-cmd --permanent --add-port=3002/tcp
sudo firewall-cmd --reload

# Ubuntu (ufw)
sudo ufw allow 3000/tcp
sudo ufw allow 8000/tcp
sudo ufw allow 3002/tcp
```

#### IBM API Connect (OVA) 에서 Backend URL 설정

| API | Backend URL |
|-----|-------------|
| Library API | `http://<VM_IP>:3000` |
| Salary API | `http://<VM_IP>:8000` |
| Salary API (Keycloak Issuer) | Keycloak URL 별도 설정 필요 |
| Tours API | `http://<VM_IP>:3002` |

> API Connect OVA VM과 API 서버 VM이 서로 통신할 수 있는지 반드시 확인하세요.  
> `curl http://<VM_IP>:3000/health` 를 APIC VM에서 직접 실행해 연결을 검증하세요.

---

## 프로젝트 전체 파일 구조

```
.
├── README.md
├── .spectral.yaml                      ← Spectral OpenAPI Lint 룰셋
│
├── api1-library/                       ← Node.js Library API
│   ├── Dockerfile / .dockerignore
│   ├── package.json
│   ├── openapi.yaml                    ← OpenAPI 3.0 명세서 (Spectral ✓)
│   ├── EXAMPLES.md
│   ├── src/
│   ├── openshift/                      ← OCP 배포 매니페스트
│   ├── kubernetes/                     ← K8s 배포 매니페스트
│   └── deploy/vm/                      ← Linux VM 배포 파일
│
├── api2-salary/                        ← Python Salary API (Keycloak OIDC)
│   ├── Dockerfile / .dockerignore
│   ├── requirements.txt
│   ├── openapi.yaml                    ← OpenAPI 3.0 명세서 (Spectral ✓)
│   ├── EXAMPLES.md
│   ├── app/
│   │   ├── main.py
│   │   ├── auth/security.py            ← Keycloak JWKS 검증
│   │   ├── data/store.py
│   │   └── routers/                    ← auth, salaries, obo
│   ├── tests/                          ← pytest 66 passed
│   ├── openshift/                      ← OCP 배포 매니페스트
│   ├── kubernetes/                     ← K8s 배포 매니페스트
│   └── deploy/vm/                      ← Linux VM 배포 파일
│
├── api3-tours/                         ← Node.js Tours API (in-memory, 의존성 없음)
│   ├── Dockerfile / .dockerignore
│   ├── package.json
│   ├── openapi.yaml                    ← OpenAPI 3.0 명세서 (Spectral ✓)
│   ├── EXAMPLES.md
│   ├── src/
│   │   ├── index.js                    ← Express 서버 (PORT=3002)
│   │   ├── data/store.js               ← in-memory (cruises/customers/bookings)
│   │   └── routes/                     ← cruises, customers, bookings
│   ├── openshift/                      ← OCP 배포 매니페스트
│   ├── kubernetes/                     ← K8s 배포 매니페스트
│   └── deploy/vm/                      ← Linux VM 배포 파일
│
├── api5-odata/                         ← Node.js OData 4.0 API (in-memory, 의존성 없음)
│   ├── Dockerfile / .dockerignore
│   ├── package.json
│   ├── openapi.yaml                    ← OpenAPI 3.0 명세서
│   ├── EXAMPLES.md
│   ├── src/
│   │   ├── index.js                    ← Express 서버 (PORT=3003)
│   │   ├── data/store.js               ← in-memory (products/categories)
│   │   └── routes/                     ← products, categories, metadata
│   ├── openshift/                      ← OCP 배포 매니페스트
│   ├── kubernetes/                     ← K8s 배포 매니페스트
│   └── deploy/vm/                      ← Linux VM 배포 파일
│
├── local-dev/                          ← 로컬 개발 환경 (Docker Compose)
│   ├── docker-compose.yml              ← Keycloak + Salary API + Library API
│   ├── init-keycloak.sh                ← Realm 초기화 + UUID 자동 패치
│   ├── README.md
│   └── keycloak/realm-export/
│       └── corp-realm.json             ← Realm 자동 import
│
├── postman/                            ← Postman Collection
│   └── IBM-API-Connect-SampleAPIs.postman_collection.json
│
├── apic/                               ← IBM API Connect 게이트웨이별 명세와 정책 (12.1.1.5)
│   ├── README.md                       ← 게이트웨이 비교와 배포 방법
│   ├── APIC_API_등록_배포_가이드.md    ← GUI / CLI 단계별 가이드
│   ├── datapower/                      ← DataPower API Gateway (명세 + assembly)
│   ├── webmethods/                     ← webMethods API Gateway (명세 + API Studio 자산)
│   ├── nano/                           ← DataPower Nano Gateway (명세 + API Studio 자산)
│   ├── keycloak/                       ← Keycloak 연동 정책과 설정 가이드
│   ├── api1-library-apic.yaml          ← (레거시) Library API 정책
│   └── api2-salary-apic.yaml           ← (레거시) Salary API 정책
│
└── .github/workflows/                  ← GitHub Actions CI/CD
    ├── ci-library-api.yml              ← ESLint + Docker Build + Push
    ├── ci-salary-api.yml               ← Ruff + pytest + Docker Build + Push
    ├── ci-tours-api.yml                ← ESLint + Docker Build + Push
    └── openapi-lint.yml                ← Spectral lint 통합 검사
```
