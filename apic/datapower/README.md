# IBM API Connect — DataPower API Gateway 배포 가이드

이 폴더에는 `api1` ~ `api5` 를 **IBM API Connect 12.1.1.5의 DataPower API Gateway**에 등록·배포하는 YAML 파일이 있습니다.

## 파일 목록

| 파일 (Swagger 2.0) | 파일 (OpenAPI 3.0) | 백엔드 | 포트 | 인증 | basePath |
|-------------------|-------------------|--------|------|------|----------|
| `api1-datapower-swagger2.0.yaml` | `api1-datapower-oas3.0.yaml` | Library Management API | 3000 | 없음 | `/library/v1` |
| `api2-datapower-swagger2.0.yaml` | `api2-datapower-oas3.0.yaml` | Salary Management API  | 8001 | Keycloak OAuth2 | `/salary/v2` |
| `api3-datapower-swagger2.0.yaml` | `api3-datapower-oas3.0.yaml` | Tours Management API   | 3002 | 없음 | `/tours/v1` |
| `api4-datapower.yaml` | (동일 파일 내 수록) | GraphQL Product API    | 4000 | 없음 | `/graphql/v1` |
| `api5-datapower.yaml` | (동일 파일 내 수록) | OData Product Catalog  | 3003 | 없음 | `/odata/v1` |

api1, api2, api3는 Swagger 2.0 파일과 OpenAPI 3.0 파일이 따로 있습니다. api4, api5는 한 파일에 두 명세가 `---`로 나뉘어 있으므로, 가져오기 전에 필요한 쪽만 별도 파일로 저장하세요.

---

## DataPower API Gateway 핵심 Assembly 정책

| 정책 | 키워드 | 역할 |
|------|--------|------|
| `parse` | `apic-default-parsesettings` | 페이로드 파싱 + 위협 탐지 |
| `set-variable` | `message.headers.*` | 헤더/변수 주입 |
| `gatewayscript` | `context.get()`, `context.set()`, `context.reject()` | JavaScript 커스텀 로직 |
| `invoke` | `target-url: $(target-url)$(api.operation.path)` | 백엔드 서비스 호출 |
| `jwt-validate` | `jws-jwk`, `iss-claim`, `aud-claim` | JWT 서명과 클레임 검증 |
| `ratelimit` | `source: plan-named` 등 | Plan 한도 외에 추가로 거는 호출 한도 |
| `graphql-cost-analysis` | GraphQL 스키마 | GraphQL 쿼리 비용 계산 |

### 작성할 때 알아둘 점

- **호출 한도:** Plan의 한도는 assembly를 실행하기 전에 자동으로 적용됩니다. `ratelimit` 정책에 `source: plan-default`를 넣으면 같은 호출이 두 번 집계될 수 있어 이 샘플에는 넣지 않았습니다.
- **백엔드 URL:** `$(request.path)`에는 `/library/v1` 같은 basePath가 포함됩니다. 샘플 백엔드는 루트(`/books`)에서 응답하므로 `$(api.operation.path)`를 사용합니다.
- **쿼리 파라미터:** `invoke`의 `parameter-control` 기본값은 빈 allowlist이므로 파라미터가 하나도 전달되지 않습니다. 샘플은 빈 blocklist로 바꿔 모두 전달합니다. `$(request.search)`는 URL에 붙이지 않습니다.
- **header-control:** `values`는 정규식입니다. 헤더 하나만 지정하려면 `^X-Client-Secret$`처럼 씁니다.
- **CORS:** `cors`는 규칙 배열입니다. `originList`의 `https://app.example.com`을 실제 웹 앱 주소로 바꾸세요. `*`는 게시할 때 경고나 오류가 날 수 있습니다.
- **Third-party OAuth:** assembly에 `oauth` 정책을 넣지 않습니다. security scheme에 `x-ibm-oauth-provider: <Provider 이름>`을 지정하면 게이트웨이가 토큰을 검증하고 결과를 `oauth.third_party.response.*`에 저장합니다. `oauth` 정책은 API Connect가 직접 토큰을 발급하는 네이티브 OAuth Provider에서만 사용합니다.
- **GatewayScript:** DataPower API Gateway에서는 `require('apim')` 대신 `context` 객체를 사용합니다.

---

## 등록 방법

### 방법 1 — IBM API Studio (UI)
1. API Manager에서 **API Studio**를 엽니다.
2. 홈의 **Quick start** → **Import** → **Import API**를 선택하고 YAML 파일을 올립니다.
3. Product와 Plan을 만들고 API를 추가합니다. 호출 한도는 Plan에 설정합니다.
4. **Publish**를 눌러 Catalog와 DataPower API Gateway를 선택하고 게시합니다.

> 이전 버전의 **Develop** 화면은 12.1.1.3부터 기능 플래그 뒤로 옮겨졌고 기본값은 꺼짐입니다. 지원 종료 예정(deprecated)이므로 새 작업은 API Studio에서 하세요.

### 방법 2 — apic CLI
```bash
# 1. API 초안 등록
apic draft-apis:create api1-datapower-oas3.0.yaml \
  --server management.example.com \
  --org my-org

# 2. API를 담은 Product 파일 생성 (Plan 한도는 생성된 파일에서 수정)
apic create:product --title "Library Product" \
  --apis api1-datapower-oas3.0.yaml \
  --filename library-product.yaml

# 3. Product 게시
apic products:publish library-product.yaml \
  --server management.example.com \
  --org my-org \
  --catalog sandbox
```

---

## Catalog Properties 설정

| API | Property | 기본값 |
|-----|----------|--------|
| api1 | `target-url` | `http://library-api:3000` |
| api2 | `target-url` | `http://salary-api:8001` |
| api2 | `keycloak-introspect-url` | `http://keycloak:8080/realms/corp/...` |
| api3 | `target-url` | `http://tours-api:3002` |
| api4 | `target-url` | `http://graphql-api:4000` |
| api5 | `target-url` | `http://odata-api:3003` |

> API Manager → **Manage** → 카탈로그 → **Catalog settings** → **Properties** 에서 환경별로 재정의하세요.
