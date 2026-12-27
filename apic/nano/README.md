# IBM API Connect — DataPower Nano Gateway 배포 가이드

이 폴더에는 `api1` ~ `api5` 를 **IBM API Connect 12.1.1.5의 DataPower Nano Gateway**에 등록·배포하는 YAML 파일이 있습니다.

## ⚠️ 중요: Nano Gateway는 OpenAPI 3.0 REST API만 지원

Nano Gateway는 Swagger 2.0(OpenAPI 2.0), SOAP, GraphQL SDL을 지원하지 않습니다.  
이 폴더의 명세 파일은 모두 **OpenAPI 3.0**입니다.  
Swagger 2.0 명세가 필요하다면 `../datapower/` 또는 `../webmethods/` 폴더를 참조하세요.

Nano Gateway용 API는 **IBM API Studio**에서만 만들고 게시할 수 있습니다. 명세에 `x-ibm-configuration`이나 assembly를 넣지 않고, 정책을 별도 자산으로 관리합니다.

---

## 파일 목록

API마다 파일이 두 개입니다.

| 파일 | 내용 |
|------|------|
| `apiN-nano.yaml` | OpenAPI 3.0 명세 |
| `apiN-nano-project.yaml` | API Studio 자산 (API 정의, 정책 흐름, 정책) |

| API | 백엔드 | 포트 | 인증 | basePath |
|-----|--------|------|------|----------|
| api1 | Library Management API | 3000 | 없음 | `/library/v1` |
| api2 | Salary Management API  | 8001 | Keycloak JWT (JWKS) | `/salary/v2` |
| api3 | Tours Management API   | 3002 | 없음 | `/tours/v1` |
| api4 | GraphQL Product API    | 4000 | 없음 | `/graphql/v1` |
| api5 | OData Product Catalog  | 3003 | 없음 | `/odata/v1` |

---

## 정책 흐름

`kind: FreeFlowPolicySequence`의 `spec.main`에 적은 순서대로 정책을 실행합니다. 정책은 `$ref: namespace:name:version`으로 연결합니다.

```yaml
kind: FreeFlowPolicySequence
spec:
  main:
    - $ref: library:enforce-rate-limit:1.0.0
    - $ref: library:call-backend:1.0.0      # try: 헤더 추가 → 백엔드 호출 → 실패하면 503
```

| 정책 (`kind`) | DataPower 대응 | webMethods 대응 | 설명 |
|---------------|----------------|-----------------|------|
| `RateLimit` + `RateLimitDef` | Plan 한도, `ratelimit` | `RateLimit` + `RateLimitDef` | 호출 한도 (`max`, `intervalLen`, `intervalUnit`) |
| `cors` | `cors` 설정 | `CORS` | API 정의의 `spec.cors`에서 참조 |
| `Set` | `set-variable` | `Set`, `TransformRequest` | 헤더/본문/변수 설정 |
| `Invoke` | `invoke` | `Invoke` | 백엔드 호출 |
| `parse` | `parse` | (없음) | 페이로드 파싱 |
| `ExtractIdentity` | (OAuth Provider에 포함) | (`IAM`에 포함) | 토큰 추출 |
| `Authenticate` | `jwt-validate`, OAuth Provider | `IAM` | 인증 |
| `Authorize` | (OAuth Provider에 포함) | `IAM` | 인가 |
| `LuaScript` | `gatewayscript` | 미지원 | 커스텀 스크립팅 |
| `if`, `switch` | `if`, `switch` | `Route` | 조건 분기 (JSONata) |
| `try`, `Throw` | `catch`, `throw` | `ErrorProcessing` | 오류 처리와 오류 응답 |
| `EnforceCircuitBreaker` | 미지원 | 미지원 | 장애 격리 **(Nano 전용)** |

---

## Nano Gateway 주요 특징

1. **명세와 정책 분리**: 명세는 순수한 OpenAPI 3.0이고, 정책은 `kind`로 구분하는 별도 자산입니다.
2. **JSONata 표현식**: `$header('request', 'X-Request-ID')`, `$relativeUrl('request')`, `$variable('queryDepth')` 같은 함수를 씁니다 (`$(variable)` 아님).
3. **CORS는 API 정의에서 참조**: 프로토콜을 포함한 주소(`https://app.example.com`)를 `originList`에 적습니다.
4. **인증 3단계 분리**: `ExtractIdentity` → `Authenticate` → `Authorize`. 세 정책의 `spec.namespace`가 같아야 합니다. 명세의 security scheme은 인증에 쓰지 않습니다.
5. **EnforceCircuitBreaker 내장**: 백엔드 실패 횟수를 세어 회로를 열고 대체 응답을 반환합니다.
6. **LuaScript**: GatewayScript(DataPower) 대신 Lua를 씁니다. 본문을 읽으려면 앞에 `parse`가 있어야 합니다.
7. **외부 OAuth/JWT만 사용**: 네이티브 OAuth Provider는 지원하지 않습니다.

---

## 등록 방법

### 1. 준비 (api2만 해당)
API Manager의 **Resources > JWT providers**에서 Keycloak용 Provider를 등록합니다.

| 항목 | 값 |
|------|----|
| Name | `keycloak-corp` (`Authenticate` 정책의 `providers`와 같아야 함) |
| JWK set | `http://keycloak:8080/realms/corp/protocol/openid-connect/certs`의 응답 |
| Issuer | `http://keycloak:8080/realms/corp` |
| Audience | `salary-api` |

### 2. API Studio로 가져와 게시하기
1. API Studio 홈의 **Quick start** → **Import** → **Project with existing files**를 선택합니다.
2. 사용할 API의 명세 파일과 `project` 파일을 함께 올립니다. 두 파일은 같은 폴더에 있어야 `$path: ./apiN-nano.yaml`이 연결됩니다.
3. `cors` 정책의 `originList`와 `Invoke` 정책의 `url`을 환경에 맞게 수정합니다.
4. Product와 Plan을 만들고 API를 추가합니다.
5. **Publish** → Catalog와 Nano Gateway를 선택하고 게시합니다.

CLI로 게시하려면 프로젝트를 빌드한 뒤 업로드합니다.

```bash
apic lint <프로젝트> --localDir <폴더>
apic build <프로젝트> -l <폴더> -o library.zip
apic projects:publish -s management.example.com -o my-org -c sandbox library.zip
```

### 주의사항
- Nano Gateway와 DataPower API Gateway는 API를 서로 공유할 수 없습니다.
- 기존 API를 Nano로 옮길 때는 **Porting Advisor**로 호환 여부를 먼저 확인합니다. DataPower API Gateway에 더해 12.1.1.5부터 webMethods API Gateway의 Product도 분석합니다. WSDL, XSLT, XML↔JSON 변환, `graphql-introspect`, `graphql-cost-analysis`, `jwt-generate`, `validate-usernametoken`, `ratelimit-info`는 자동으로 옮길 수 없습니다.
- 다시 게시하면 게이트웨이 Pod가 교체되는 동안 503이 잠깐 발생할 수 있습니다.
- JSON 이외의 요청/응답 본문은 명세에 `type: string, format: binary`로 적어야 합니다. api5의 `$metadata`(XML)와 `$count`(텍스트)가 여기에 해당합니다.
- 12.1.1.5부터 Nano Gateway에도 카탈로그의 vanity endpoint(사용자 지정 도메인)를 쓸 수 있습니다. 호스트 이름은 63자 이하여야 합니다.
