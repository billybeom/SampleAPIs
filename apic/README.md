# IBM API Connect — Gateway 배포 가이드

이 폴더는 `api1` ~ `api5` 5개 샘플 API를 **IBM API Connect**의 각 Gateway 유형에 등록·배포하는 YAML 파일 모음입니다.  
각 Gateway의 정책 설정 방식과 Swagger 2.0 / OpenAPI 3.0 명세 방식을 비교하는 것이 주요 목적입니다.

**기준 버전: IBM API Connect 12.1.1.5** (2026년 12월 17일 출시)

---

## 12.1.1.5에서 달라진 점

| 구분 | 내용 | 이 레파지토리에 미치는 영향 |
|------|------|-----------------------------|
| 새 기능 | DataPower Nano Gateway에서 vanity endpoint(사용자 지정 도메인) 지원 | `nano/` 명세의 `servers` 주소를 카탈로그의 사용자 지정 도메인으로 바꿀 수 있음 |
| 새 기능 | Porting Advisor가 webMethods API Gateway의 Product도 분석 | `webmethods/` API를 Nano로 옮길 때 호환 여부를 먼저 확인 가능 |
| 보안 수정 | CVE-2026-17127(SSRF, CVSS 8.5), CVE-2026-17224(SSRF), CVE-2026-150022(CMS Portal HTML 삽입), CVE-2026-17364(CSRF) | 12.1.0.0 ~ 12.1.1.4를 쓰고 있다면 12.1.1.5로 업그레이드 권장 |

12.1.x에서 함께 알아둘 변경 사항은 다음과 같습니다.

- **IBM API Studio가 기본 개발 도구입니다(12.1.0.0부터).** API Designer는 지원 종료 예정이고, API Manager의 기존 Develop 화면은 12.1.1.3부터 기능 플래그를 켜야만 나타납니다(기본값 꺼짐, DataPower 전용).
- **webMethods와 Nano용 API는 명세와 정책을 나누어 관리합니다.** 그래서 두 폴더에는 명세 파일과 API Studio 자산 파일(`*-project.yaml`)이 따로 있습니다.
- **Toolkit(`apic` CLI) 12는 서버의 TLS 인증서를 검증합니다.** 사설 CA를 쓰는 서버라면 `--certificate-authority`로 CA 인증서를 지정해야 합니다.
- **DataPower Gateway(v5 호환)와 AI Gateway는 지원 종료 예정입니다.** AI Gateway의 후속 제품은 IBM DataPower Interact Gateway입니다.

출처: [12.1.1.5 출시 공지](https://www.ibm.com/support/pages/node/7301478), [12.1.1.5 보안 공지](https://www.ibm.com/support/pages/node/7302243)

---

## 폴더 구조

```
apic/
├── README.md                     ← 이 파일 (전체 가이드 및 비교 자료)
│
├── datapower/                    ← DataPower API Gateway 배포 파일
│   ├── README.md
│   ├── api1-datapower-swagger2.0.yaml ← Library API (Swagger 2.0)
│   ├── api1-datapower-oas3.0.yaml     ← Library API (OpenAPI 3.0)
│   ├── api2-datapower-swagger2.0.yaml ← Salary API (Swagger 2.0)
│   ├── api2-datapower-oas3.0.yaml     ← Salary API (OpenAPI 3.0)
│   ├── api3-datapower-swagger2.0.yaml ← Tours API (Swagger 2.0)
│   ├── api3-datapower-oas3.0.yaml     ← Tours API (OpenAPI 3.0)
│   ├── api4-datapower.yaml       ← GraphQL API    (Swagger 2.0 + OAS 3.0)
│   └── api5-datapower.yaml       ← OData API      (Swagger 2.0 + OAS 3.0)
│
├── webmethods/                   ← webMethods API Gateway 배포 파일
│   ├── README.md
│   ├── api{1~5}-webmethods.yaml             ← OpenAPI 3.0 명세
│   ├── api{1~5}-webmethods-swagger2.0.yaml  ← Swagger 2.0 명세
│   └── api{1~5}-webmethods-project.yaml     ← API Studio 자산 (API 정의 + 정책 흐름 + 정책)
│
├── nano/                         ← DataPower Nano Gateway 배포 파일
│   ├── README.md
│   ├── api{1~5}-nano.yaml            ← OpenAPI 3.0 명세
│   └── api{1~5}-nano-project.yaml    ← API Studio 자산 (API 정의 + 정책 흐름 + 정책)
│
├── keycloak/                     ← Keycloak 3rd Party IdP 연동 구성
│   ├── README.md
│   ├── keycloak-idp-dev.yaml     ← OIDC User Registry + Third-Party OAuth Provider (개발)
│   ├── keycloak-idp-staging.yaml ← OIDC User Registry + Third-Party OAuth Provider (스테이징)
│   ├── keycloak-idp-prod.yaml    ← OIDC User Registry + Third-Party OAuth Provider (운영)
│   ├── keycloak-oauth-policy.yaml← DataPower Assembly JWT/OAuth 검증 정책 패턴
│   ├── keycloak-rbac-policy.yaml ← RBAC 역할별 접근 제어 GatewayScript 정책
│   └── keycloak-setup-guide.md  ← Keycloak Admin Console 단계별 설정 가이드
│
├── api1-library-apic.yaml        ← (레거시) 초기 DataPower 배포 파일
└── api2-salary-apic.yaml         ← (레거시) 초기 DataPower 배포 파일
```

---

## API 목록

| ID | 폴더 | 이름 | 포트 | 인증 | 특이사항 |
|----|------|------|------|------|----------|
| api1 | `api1-library/` | Library Management API | 3000 | 없음 | 도서/대출 CRUD, 페이징/필터 |
| api2 | `api2-salary/` | Salary Management API | 8001 | Keycloak OAuth2 | RBAC (employee/manager/hr_system) |
| api3 | `api3-tours/` | Tours Management API | 3002 | 없음 | 크루즈/고객/예약, id=emailAddress |
| api4 | `api4-graphql/` | GraphQL Product API | 4000 | 없음 | Apollo Server v4, 단일 엔드포인트 |
| api5 | `api5-odata/` | OData Product Catalog | 3003 | 없음 | OData 4.0, $filter/$expand/$count |

---

## Gateway 유형 비교

| 기능 | DataPower API GW | webMethods API GW | Nano Gateway |
|------|-----------------|-------------------|--------------|
| **OAS 버전** | Swagger 2.0 + OAS 3.0 | Swagger 2.0 + OAS 3.0 | **OAS 3.0 전용** |
| **정책을 두는 곳** | 명세의 `x-ibm-configuration.assembly` | API Studio 자산 | API Studio 자산 |
| **게이트웨이 지정** | `gateway: datapower-api-gateway` | `gatewayTypes: [webMethods]` | `gatewayTypes: [nano]` |
| **정책 흐름** | `assembly.execute` | `StagedPolicySequence` (단계별) | `FreeFlowPolicySequence` (순서대로) |
| **Rate Limit** | Plan 한도 (추가 한도는 `ratelimit`) | `RateLimit` + `RateLimitDef` | `RateLimit` + `RateLimitDef` |
| **헤더 주입** | `set-variable` | `Set` (Custom HTTP Header) | `Set` |
| **백엔드 호출** | `invoke` | `Invoke` | `Invoke` |
| **스크립팅** | `gatewayscript` (JS) | 미지원 | `LuaScript` (Lua) |
| **인증** | security scheme + OAuth Provider, `jwt-validate` | `IAM` | `ExtractIdentity` → `Authenticate` → `Authorize` |
| **네이티브 OAuth Provider** | ✅ 지원 (`oauth` 정책) | (게이트웨이의 인가 서버 사용) | ❌ 미지원 (외부 OAuth만) |
| **Outbound 인증** | `set-variable` | `SetAuthorization` | `Set`, `SetAuthorization` |
| **CORS** | `cors` 규칙 배열 (설정 섹션) | `CORS` (API 정의의 `spec.cors`) | `cors` (API 정의의 `spec.cors`) |
| **에러 처리** | `catch` 블록 | `ErrorProcessing` | `try` / `Throw` |
| **조건 분기** | `switch` / `if` | `Route` | `if` / `switch` (JSONata) |
| **Circuit Breaker** | 미지원 | 미지원 | `EnforceCircuitBreaker` (Nano 전용) |
| **캐싱** | `invoke`의 `cache-response` | `CacheServiceResult` | `Invoke`의 `cache` |
| **로깅** | Activity Log | `Log` 정책 | OpenTelemetry |
| **변수 참조 문법** | `$(variable)` | `${variable}` | JSONata: `$variable('name')` |
| **GraphQL SDL 직접 등록** | ✅ **완전 지원** (`graphql-execute`, `graphql-introspect` 등) | ✅ **지원** (v16.2 스펙, Query/Mutation 지원) | ❌ **미지원** (OpenAPI REST Pass-through만 가능) |
| **OData 4.0 등록 방식** | ✅ **지원** (OpenAPI 3.0 REST Proxy로 등록) | ✅ **네이티브 지원** (EDMX `$metadata` 직접 임포트) | ✅ **지원** (OpenAPI 3.0 경량 REST Proxy로 등록) |

---

## Gateway별 프로토콜 지원 현황 (GraphQL & OData)

### 1. GraphQL API 지원 현황
- **IBM DataPower API Gateway (적극 권장)**:
  - GraphQL SDL을 직접 임포트하여 프록시 생성 가능.
  - 전용 정책 제공: `graphql-execute`(서브쿼리 분할 실행), `graphql-introspect`(로컬 인트로스펙션), `graphql-cost-analysis`(쿼리 비용 분석), `validate`(SDL 기반 페이로드 검증).
  - 필드/타입 비용 기반의 정밀한 Rate Limiting 및 엔터프라이즈 보안 지원.
- **webMethods API Gateway**:
  - GraphQL SDL 파일 또는 URL 직접 임포트 지원 (GraphQL v16.2 준수).
  - Query, Mutation 오퍼레이션 및 스키마 검증 지원 (Subscription 미지원).
- **DataPower Nano Gateway**:
  - GraphQL SDL 직접 임포트 및 전용 정책 미지원 (OpenAPI 3.0 REST 전용).
  - `/graphql` 엔드포인트를 일반 REST POST/GET Pass-through로 구성하여 백엔드로 단순 중계 가능.

### 2. OData 4.0 API 지원 현황
- **webMethods API Gateway (네이티브 권장)**:
  - OData V2 및 V4 1급(First-class) 지원.
  - `GET /$metadata` 또는 EDMX XML을 직접 임포트하여 EntitySet, Singleton, Navigation Property 구조를 자동으로 시각화 및 정책 매핑.
- **IBM DataPower API Gateway**:
  - OData 엔드포인트를 기술한 `openapi.yaml`을 통해 REST API 프록시로 등록 및 관리.
  - OData 시스템 쿼리 파라미터(`$filter`, `$select` 등)를 완벽하게 유효성 검증 및 GatewayScript/XSLT로 제어 가능.
- **DataPower Nano Gateway**:
  - `openapi.yaml` (OpenAPI 3.0) 기반의 초경량 REST 프록시로 등록하여 고성능 저지연 라우팅 제공.

---

## Gateway별 Assembly 정책 비교 — 상세

아래는 핵심만 추린 예시입니다. 전체 내용은 각 폴더의 파일을 참고하세요.

### 인증 없는 API (api1, api3, api5) — 기본 프록시 패턴

```yaml
# ── DataPower API Gateway ── 호출 한도는 Plan에서 자동 적용 ──────────
assembly:
  execute:
    - set-variable:         # 헤더 주입
        version: 2.0.0
        actions:
          - set: message.headers.X-API-Gateway
            value: IBM-DataPower-API-Gateway
            type: string
    - invoke:               # target-url 변수 참조
        version: 2.2.0
        target-url: $(target-url)$(api.operation.path)
        verb: keep
        parameter-control:  # 쿼리 파라미터를 모두 전달
          type: blocklist
          values: []
```

```yaml
# ── webMethods API Gateway ── 단계별 정책 흐름 ──────────────────────
kind: StagedPolicySequence
spec:
  transport:  [{$ref: library:allow-https:1.0.0}]
  monitoring: [{$ref: library:enforce-rate-limit:1.0.0}, {$ref: library:log-traffic:1.0.0}]
  routing:    [{$ref: library:set-gateway-header:1.0.0}, {$ref: library:invoke-backend:1.0.0}]
---
kind: Invoke
spec:
  endpoint:
    http:
      target:
        url: http://library-api:3000/${sys:resource_path}
        urlType: plain
```

```yaml
# ── Nano Gateway ── 순서대로 실행하는 정책 흐름 ─────────────────────
kind: FreeFlowPolicySequence
spec:
  main:
    - $ref: library:enforce-rate-limit:1.0.0
    - $ref: library:call-backend:1.0.0        # try: 헤더 추가 → 백엔드 호출
---
kind: Invoke
spec:
  endpoint:
    http:
      target:
        url: "'http://library-api:3000' & $relativeUrl('request')"
        urlType: jsonata
```

### Keycloak 연동 구성 (`keycloak/` 폴더)

`keycloak/` 폴더는 DataPower API Gateway에서 Keycloak을 3rd Party IdP로 사용할 때
필요한 모든 YAML 정책 파일과 설정 가이드를 포함합니다.

| 파일 | 내용 |
|------|------|
| `keycloak-idp-{env}.yaml` | OIDC User Registry + Third-Party OAuth Provider (환경별) |
| `keycloak-oauth-policy.yaml` | JWT 로컬 검증(JWKS), OAuth2 인트로스펙션, 전체 통합 패턴 |
| `keycloak-rbac-policy.yaml` | api2-salary, api1-library, api3-tours RBAC GatewayScript |
| `keycloak-setup-guide.md` | Realm/Client/역할/토큰 TTL 등 단계별 설정 가이드 |

자세한 내용은 [`keycloak/README.md`](keycloak/README.md)를 참조하세요.

---

### OAuth2 인증 API (api2) — Keycloak 연동 패턴

```yaml
# ── DataPower API Gateway ── security scheme에서 OAuth Provider 지정 ──
securityDefinitions:
  keycloak-oauth2:
    type: oauth2
    x-ibm-oauth-provider: keycloak-corp        # API Manager에 등록한 Provider 이름
x-ibm-configuration:
  assembly:
    execute:
      - set-variable:
          actions:
            - set: message.headers.Authorization    # Outbound Token 전달
              value: $(request.headers.authorization)
              type: string
```

```yaml
# ── webMethods API Gateway ── 단일 정책으로 인증 + 인가 ───────────────
kind: IAM
spec:
  accessControl:
    - - oauth:
          applicationSecurity: {mode: authorize}
          providers: [keycloak-corp]
          requiredScopes: [{provider: keycloak-corp, scopes: [openid, profile]}]
---
kind: SetAuthorization          # 클라이언트 토큰을 백엔드로 전달
spec:
  oAuth2: {useIncoming: {}}
  message: request
```

```yaml
# ── Nano Gateway ── 세 단계로 나눈 인증 ──────────────────────────────
kind: ExtractIdentity           # 1단계: 토큰 추출
spec:
  namespace: user
  credentialType: {jwt: {httpHeader: {name: Authorization}}}
---
kind: Authenticate              # 2단계: 서명 검증 (JWT Provider의 JWK set 사용)
spec:
  namespace: user
  operation: {jwt: {providers: [keycloak-corp], audClaim: [salary-api]}}
---
kind: Authorize                 # 3단계: 발급자 확인
spec:
  namespace: user
  operation: {jwt: {issClaim: http://keycloak:8080/realms/corp}}
```

---

## Swagger 2.0 vs OpenAPI 3.0 명세 비교

| 항목 | Swagger 2.0 | OpenAPI 3.0 |
|------|-------------|-------------|
| **버전 선언** | `swagger: "2.0"` | `openapi: "3.0.3"` |
| **서버 정의** | `host` + `basePath` + `schemes` | `servers: [{url: ...}]` |
| **요청 본문** | `parameters: [{in: body, schema: {...}}]` | `requestBody: {content: {...}}` |
| **컨텐츠 타입** | `consumes` / `produces` (전역) | `content` (각 operation/response 내) |
| **스키마 정의** | `definitions:` | `components/schemas:` |
| **인증 정의** | `securityDefinitions:` | `components/securitySchemes:` |
| **Nullable 필드** | `x-nullable: true` 또는 별도 처리 | `nullable: true` |
| **링크 참조** | `$ref: "#/definitions/Model"` | `$ref: "#/components/schemas/Model"` |
| **OAuth2 flows** | `flow: application` | `flows: {clientCredentials: {...}}` |
| **Nano 지원** | ❌ **미지원** | ✅ 지원 |
| **DataPower 지원** | ✅ 지원 | ✅ 지원 |
| **webMethods 지원** | ✅ 지원 | ✅ 지원 |

### 주요 변경 예시

```yaml
# ── Swagger 2.0 (요청 본문) ─────────────────────────────────────
parameters:
  - in: body
    name: body
    schema:
      $ref: "#/definitions/BookInput"
responses:
  "201":
    description: 등록된 도서

# ── OpenAPI 3.0 (요청 본문) ─────────────────────────────────────
requestBody:
  required: true
  content:
    application/json:
      schema:
        $ref: "#/components/schemas/BookInput"
responses:
  "201":
    description: 등록된 도서
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/Book"
```

```yaml
# ── Swagger 2.0 (서버 정의) ─────────────────────────────────────
host: gateway.example.com
basePath: /library/v1
schemes:
  - https

# ── OpenAPI 3.0 (서버 정의) ─────────────────────────────────────
servers:
  - url: https://gateway.example.com/library/v1
    description: DataPower API Gateway (운영)
  - url: https://gateway-dev.example.com/library/v1
    description: DataPower API Gateway (개발)
```

```yaml
# ── Swagger 2.0 (스키마 정의 위치) ──────────────────────────────
definitions:
  Book:
    type: object

# ── OpenAPI 3.0 (스키마 정의 위치) ──────────────────────────────
components:
  schemas:
    Book:
      type: object
```

---

## 배포 방법

세 Gateway 모두 **IBM API Studio**에서 가져와 게시합니다. API Studio는 API Manager에서 열거나 데스크톱 앱으로 설치해 사용합니다.

### DataPower — API Studio

1. API Studio 홈 → **Quick start** → **Import** → **Import API**
2. YAML 파일 업로드  
   - api4, api5는 한 파일에 두 명세가 있으므로 `---` 앞(Swagger 2.0) 또는 뒤(OAS 3.0)만 별도 파일로 저장해 사용
3. Product와 Plan을 만들고 API 추가 (호출 한도는 Plan에 설정)
4. **Publish** → Catalog와 게이트웨이 선택

### webMethods / Nano — API Studio

1. API Studio 홈 → **Quick start** → **Import** → **Project with existing files**
2. 명세 파일과 `*-project.yaml` 파일을 함께 업로드
3. 백엔드 URL, CORS 주소, 인증 Provider 이름을 환경에 맞게 수정
4. **Publish** → Catalog와 게이트웨이 선택

webMethods API Gateway는 API Manager를 거치지 않고 바로 배포할 수도 있습니다. 방법은 [`webmethods/README.md`](webmethods/README.md)를 참고하세요.

### DataPower — apic CLI

```bash
# 최초 1회: 라이선스 동의
apic --accept-license

# CLI 로그인 (사설 CA를 쓰는 서버라면 --certificate-authority 필요)
apic login \
  --server management.example.com \
  --username admin \
  --password <password> \
  --realm provider/default-idp-2 \
  --certificate-authority ca.crt

# API 초안 등록
apic draft-apis:create datapower/api1-datapower-oas3.0.yaml \
  --server management.example.com \
  --org my-org

# Product 파일을 만들어 Catalog에 게시
apic create:product --title "Library Product" \
  --apis datapower/api1-datapower-oas3.0.yaml \
  --filename library-product.yaml
apic products:publish library-product.yaml \
  --server management.example.com \
  --org my-org \
  --catalog sandbox
```

사설 CA 인증서는 관리 서버의 `ingress-ca` 시크릿에서 꺼냅니다.

```bash
kubectl get secret ingress-ca -n <네임스페이스> \
  -o jsonpath='{.data.tls\.crt}' | base64 --decode > ca.crt
```

> `--insecure-skip-tls-verify`를 쓰면 인증서 검증을 건너뛰지만 권장하지 않습니다.

---

## Catalog Properties 환경별 설정

API Manager → **Manage** → 카탈로그 → **Catalog settings** → **Properties** (DataPower 전용. webMethods와 Nano는 `Invoke` 정책의 `url`을 수정)

| API | Property | Dev | Staging | Prod |
|-----|----------|-----|---------|------|
| api1 | `target-url` | `http://library-api:3000` | `http://library-api.staging:3000` | `https://library-api.corp.com` |
| api2 | `target-url` | `http://salary-api:8001` | `http://salary-api.staging:8001` | `https://salary-api.corp.com` |
| api2 | `keycloak-introspect-url` | `http://keycloak:8080/...` | `http://keycloak.staging:8080/...` | `https://keycloak.corp.com/...` |
| api3 | `target-url` | `http://tours-api:3002` | `http://tours-api.staging:3002` | `https://tours-api.corp.com` |
| api4 | `target-url` | `http://graphql-api:4000` | `http://graphql-api.staging:4000` | `https://graphql-api.corp.com` |
| api5 | `target-url` | `http://odata-api:3003` | `http://odata-api.staging:3003` | `https://odata-api.corp.com` |

> api2의 `8001`은 로컬 Docker Compose 기준입니다. 이 저장소의 Kubernetes, OpenShift, VM 배포 파일은 `8000` 포트를 사용하므로 그 환경에서는 `target-url`의 포트를 `8000`으로 바꾸세요.

---

## 빠른 테스트

```bash
# api1 — 도서 목록 조회
curl https://gateway.example.com/my-org/sandbox/library/v1/books

# api2 — Keycloak 토큰 발급 후 연봉 조회
TOKEN=$(curl -sf \
  -X POST http://keycloak:8080/realms/corp/protocol/openid-connect/token \
  -d "grant_type=password&client_id=postman-client&username=alice&password=alice1234" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

curl -H "Authorization: Bearer $TOKEN" \
  https://gateway.example.com/my-org/sandbox/salary/v2/salaries/me

# api3 — 크루즈 목록 조회
curl https://gateway.example.com/my-org/sandbox/tours/v1/cruises

# api4 — GraphQL 쿼리
curl -X POST https://gateway.example.com/my-org/sandbox/graphql/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ products { items { productID title } } }"}'

# api5 — OData 제품 목록 (필터 + 정렬)
curl "https://gateway.example.com/my-org/sandbox/odata/v1/Products?\$filter=categoryId%20eq%201&\$orderby=price%20asc"
```

---

## 참고 문서

| 문서 | URL |
|------|-----|
| IBM API Connect 12.1.1 공식 문서 | https://www.ibm.com/docs/en/api-connect/software/12.1.1 |
| 12.1.1.5 출시 공지 | https://www.ibm.com/support/pages/node/7301478 |
| 12.1.1.5 보안 공지 | https://www.ibm.com/support/pages/node/7302243 |
| DataPower API Gateway 정책 | https://www.ibm.com/docs/en/api-connect/software/12.1.1?topic=cli-datapower-api-policies-logic-constructs |
| webMethods API Gateway 정책 | https://www.ibm.com/docs/en/api-connect/software/12.1.1?topic=policies-webmethods-api-gateway |
| Nano Gateway 정책 | https://www.ibm.com/docs/en/api-connect/software/12.1.1?topic=gateway-datapower-nano-api-assembly-policies |
| Keycloak OIDC 공식 문서 | https://www.keycloak.org/docs/latest/server_admin/#sso-protocols |
| Keycloak Token Introspection | https://www.keycloak.org/docs/latest/authorization_services/#_token_introspection_endpoint |
| IBM APIC Third-Party OAuth Provider | https://www.ibm.com/docs/en/api-connect/software/12.1.1?topic=overview-configuring-third-party-oauth-provider |
| Swagger 2.0 스펙 | https://swagger.io/specification/v2/ |
| OpenAPI 3.0 스펙 | https://spec.openapis.org/oas/v3.0.3 |
