# IBM API Connect — webMethods API Gateway 배포 가이드

이 폴더에는 `api1` ~ `api5` 를 **IBM API Connect 12.1.1.5의 webMethods API Gateway**에 등록·배포하는 YAML 파일이 있습니다.

webMethods API Gateway용 API는 **IBM API Studio**에서 만들고 배포합니다. API 명세와 정책을 나누어 관리하므로 명세에 `x-ibm-configuration`이나 assembly를 넣지 않습니다.

## 파일 목록

API마다 파일이 세 개입니다.

| 파일 | 내용 |
|------|------|
| `apiN-webmethods.yaml` | OpenAPI 3.0 명세 |
| `apiN-webmethods-swagger2.0.yaml` | Swagger 2.0 명세 |
| `apiN-webmethods-project.yaml` | API Studio 자산 (API 정의, 정책 흐름, 정책). 기본으로 OpenAPI 3.0 명세를 참조 |

| API | 백엔드 | 포트 | 인증 | basePath |
|-----|--------|------|------|----------|
| api1 | Library Management API | 3000 | 없음 | `/library/v1` |
| api2 | Salary Management API  | 8001 | Keycloak OAuth2 | `/salary/v2` |
| api3 | Tours Management API   | 3002 | 없음 | `/tours/v1` |
| api4 | GraphQL Product API    | 4000 | 없음 | `/graphql/v1` |
| api5 | OData Product Catalog  | 3003 | 없음 | `/odata/v1` |

---

## 정책 흐름

`kind: StagedPolicySequence`가 단계별로 실행할 정책을 정합니다. 각 정책은 별도 YAML 문서이며 `$ref: namespace:name:version`으로 연결합니다.

```yaml
kind: StagedPolicySequence
spec:
  transport:
    - $ref: library:allow-https:1.0.0
  monitoring:
    - $ref: library:enforce-rate-limit:1.0.0
    - $ref: library:log-traffic:1.0.0
  routing:
    - $ref: library:set-gateway-header:1.0.0
    - $ref: library:invoke-backend:1.0.0
```

| 단계 | 정책 (`kind`) | DataPower 대응 정책 | 설명 |
|------|---------------|---------------------|------|
| 전송 (`transport`) | `URISchemes` | (게이트웨이 설정) | 허용할 프로토콜(HTTPS) 지정 |
| 보안 (`security`) | `IAM` | `x-ibm-oauth-provider`, `jwt-validate` | OAuth2/JWT/API Key 인증과 인가 |
| 모니터링 (`monitoring`) | `RateLimit` + `RateLimitDef` | Plan 한도, `ratelimit` | 분당/초당 호출 한도 |
| 모니터링 | `Log` | Activity Log | 요청/응답 로깅 |
| 모니터링 | `CacheServiceResult` | `invoke`의 `cache-response` | 응답 캐싱 |
| 모니터링 | `MonitorTraffic` | (없음) | 응답 시간, 오류 수 등을 감시해 알림 |
| 라우팅 (`routing`) | `Set` (Custom HTTP Header) | `set-variable` | 헤더 추가/수정 |
| 라우팅 | `SetAuthorization` | `set-variable` | 백엔드로 보낼 인증 정보 설정 |
| 라우팅 | `Invoke` (Straight Through) | `invoke` | 백엔드 서비스 호출 |
| 라우팅 | `Route` + `HTTPEndpoint` | `switch` | 조건/내용별 백엔드 분기 |
| 요청 처리 | `ValidateAPISpecification` | `validate` | 스키마 기반 요청 검증 |
| 요청 처리 | `TransformRequest` | `set-variable`, `map` | 요청 헤더/본문 변환 |
| 오류 처리 | `ErrorProcessing` | `catch` | 조건별 오류 응답 변환 |

> **직접 추가할 정책:** 요청 처리와 오류 처리 단계는 IBM 문서에 코드 예시가 없어 정책 흐름에 연결하지 않았습니다. 각 `project` 파일 끝에 "선택 정책"으로 넣어 두었으니, API Studio의 정책 흐름 편집 화면에서 해당 단계에 추가하세요.

---

## 등록 방법

### 1. API Studio로 가져오기
1. API Studio 홈의 **Quick start** → **Import** → **Project with existing files**를 선택합니다.
2. 사용할 API의 명세 파일과 `project` 파일을 함께 올립니다. 두 파일은 같은 폴더에 있어야 `$path: ./apiN-webmethods.yaml`이 연결됩니다.
3. api2는 webMethods API Gateway에 Keycloak을 인가 서버로 먼저 등록하고, 이름을 `IAM` 정책의 `providers`와 맞춥니다.
4. `CORS` 정책의 `originList`와 `Invoke` 정책의 `url`을 환경에 맞게 수정합니다.

### 2. 게시
- **Catalog에 게시:** 오른쪽 위 **Publish** → Catalog와 webMethods API Gateway 선택 → 게시
- **게이트웨이에 바로 배포:** 데스크톱 앱에서 **Deploy to webMethods gateway** 선택, 또는 CLI 사용

```bash
# 프로젝트 검사
apic lint <프로젝트> --localDir <폴더>

# webMethods API Gateway에 바로 배포
apic deploy <프로젝트> \
  --localDir <폴더> \
  --target "https://webmethods-gateway.example.com:5543" \
  --username <사용자> --password <비밀번호> \
  --overwrite
```

### 주의사항
- API Connect 시스템 하나에서 webMethods API Gateway는 카탈로그 하나에만 연결할 수 있습니다.
- API Manager에서 만든 글로벌 정책은 webMethods API Gateway에 게시할 수 없습니다. API Studio의 `GlobalPolicy`를 사용하세요.
- 12.1.1.5의 Porting Advisor는 webMethods API Gateway의 Product를 분석해 Nano Gateway로 옮길 수 있는지 알려 줍니다.

---

## DataPower와의 주요 차이점

| 항목 | DataPower | webMethods |
|------|-----------|-----------|
| 정책 위치 | 명세 안 `x-ibm-configuration.assembly` | 명세와 분리된 API Studio 자산 |
| 변수 참조 | `$(variable)` | `${variable}` (예: `${request.headers.name}`) |
| 백엔드 URL | `$(target-url)$(api.operation.path)` | `http://backend:port/${sys:resource_path}` |
| 스크립팅 | GatewayScript (`gatewayscript`) | 지원 없음 |
| Rate Limit | Plan에서 설정 | `RateLimitDef`의 `max`, `intervalLen`, `intervalUnit` |
| 인증 | security scheme + OAuth Provider | `IAM` 단일 정책 |
| 에러 처리 | `catch` 블록 | `ErrorProcessing` |
| 캐싱 | `invoke`의 `cache-response` | `CacheServiceResult` |
| 로깅 | Activity Log | `Log` 정책 |
