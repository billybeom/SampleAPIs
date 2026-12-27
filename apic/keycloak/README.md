# Keycloak IdP 연동 구성

IBM API Connect 12.1.1.5 + Keycloak 21.x 연동을 위한 YAML 정책 파일 모음입니다.

---

## 파일 목록

| 파일 | 목적 |
|------|------|
| [`keycloak-idp-dev.yaml`](keycloak-idp-dev.yaml) | 개발 환경 — OIDC User Registry + Third-Party OAuth Provider |
| [`keycloak-idp-staging.yaml`](keycloak-idp-staging.yaml) | 스테이징 환경 — OIDC User Registry + Third-Party OAuth Provider |
| [`keycloak-idp-prod.yaml`](keycloak-idp-prod.yaml) | 운영 환경 — OIDC User Registry + Third-Party OAuth Provider |
| [`keycloak-oauth-policy.yaml`](keycloak-oauth-policy.yaml) | DataPower Assembly 정책 패턴 (JWT 검증, OAuth2 인트로스펙션) |
| [`keycloak-rbac-policy.yaml`](keycloak-rbac-policy.yaml) | DataPower RBAC 역할 검증 GatewayScript 정책 |
| [`keycloak-setup-guide.md`](keycloak-setup-guide.md) | Keycloak Admin Console 단계별 설정 가이드 |

---

## 구성 요소 개요

```
IBM API Connect 12.1.1.5
│
├── API Manager (OIDC User Registry)
│     └── Keycloak OIDC → 관리자/개발자 포털 로그인
│
└── DataPower API Gateway
      ├── Third-Party OAuth Provider → Keycloak 인트로스펙션
      └── Assembly 정책
            ├── invoke        → JWKS 조회 (캐시)
            ├── jwt-validate  → RS256 서명 검증
            ├── gatewayscript → RBAC 역할 검사
            └── set-variable  → 클레임 → 백엔드 헤더 매핑
```

---

## 환경별 설정 비교

| 항목 | 개발 (dev) | 스테이징 (staging) | 운영 (prod) |
|------|-----------|-------------------|-------------|
| Keycloak Realm | `dev-corp` | `staging-corp` | `corp` |
| APIC Client ID | `apic-dev` | `apic-staging` | `apic-prod` |
| Introspect 캐시 | no-cache | TTL 60초 | TTL 300초 |
| PKCE 강제 | ❌ | ✅ | ✅ |
| Password Grant | ✅ (테스트용) | ✅ (부하 테스트용) | ❌ |
| Implicit Grant | ✅ (레거시) | ❌ | ❌ |
| TLS 검증 | 완화 | ✅ | ✅ (공인 CA) |
| Access Token TTL | 30분 | 10분 | 5분 |

---

## Assembly 정책 패턴

[`keycloak-oauth-policy.yaml`](keycloak-oauth-policy.yaml)에 4가지 패턴이 정의되어 있습니다:

### Pattern A — JWT 로컬 검증 (고성능)
- `invoke`로 Keycloak JWKS(공개키)를 가져와 캐시하고, `jwt-validate`가 그 키로 서명을 직접 검증
- 요청마다 Keycloak을 호출하지 않으므로 지연이 가장 짧음
- 토큰 폐기 즉시 반영 불가 (TTL 내 유효)
- **적합**: 공개 API, 읽기 전용, 성능 우선

```
invoke (JWKS 조회) → jwt-validate → set-variable (헤더 매핑) → invoke
```

### Pattern B — OAuth2 인트로스펙션 (실시간)
- API의 security scheme에 `x-ibm-oauth-provider`를 지정하면 DataPower가 assembly 실행 전에 Keycloak 인트로스펙션 엔드포인트를 호출
- 결과는 `oauth.third_party.response.*` 변수에 저장
- 토큰 폐기 즉각 반영
- **적합**: 금융/개인정보 API, 쓰기 권한 API (api2-salary)

```
[security scheme: 인트로스펙션] → parse → set-variable → invoke
```

### Pattern C — GatewayScript RBAC 검증
- Pattern A 또는 B 이후 역할 검사 추가
- Keycloak `realm_access.roles` + `resource_access.<client>.roles` 병합
- **적합**: api2-salary (employee/manager/hr_system), api1-library, api3-tours

### Pattern D — 전체 통합 흐름
- Pattern A + Pattern C 조합
- api2-salary 수준의 완전한 Keycloak 연동 흐름
- assembly 섹션에 그대로 복사 적용 가능

> 네 패턴 모두 호출 한도 정책을 넣지 않습니다. API를 담은 Plan의 한도가 자동으로 적용됩니다.

---

## RBAC 역할 정책

[`keycloak-rbac-policy.yaml`](keycloak-rbac-policy.yaml)에 API별 RBAC 정책이 정의되어 있습니다:

### api2-salary 권한 매트릭스

| 엔드포인트 | employee | manager | hr_system |
|-----------|----------|---------|-----------|
| GET /salaries/me | ✅ | ✅ | ✅ |
| GET /salaries | ❌ | ✅ | ✅ |
| GET /salaries/{id} | ❌ | ✅ | ✅ |
| POST /salaries | ❌ | ❌ | ✅ |
| PUT /salaries/{id} | ❌ | ✅ | ✅ |
| DELETE /salaries/{id} | ❌ | ❌ | ✅ |

### Keycloak 역할 구조
```
hr_system (최고 권한)
  └── manager (중간 권한)
        └── employee (기본 권한)
```

역할 우선순위: `hr_system > manager > employee`

---

## 빠른 시작

### 1. Keycloak 설정

[`keycloak-setup-guide.md`](keycloak-setup-guide.md) 참조:
1. Realm 생성 (`dev-corp` / `staging-corp` / `corp`)
2. Client `apic-{env}` 생성 (Confidential, Service Accounts 활성화)
3. 역할 생성 및 사용자 할당
4. Client Secret 복사 → Kubernetes Secret 저장

### 2. API Manager 등록

```bash
# 환경별 로그인
apic login \
  --server mgmt.prod.example.com \
  --username admin \
  --password "${ADMIN_PASSWORD}" \
  --realm admin/default-idp-1

# 시크릿 변수를 치환하고(envsubst, gettext 패키지) User Registry와 OAuth Provider 문서를 나눔
envsubst < apic/keycloak/keycloak-idp-prod.yaml \
  | awk '/^---$/{n++; next} n==1{print > "user-registry.yaml"} n==2{print > "oauth-provider.yaml"}'

# OIDC User Registry 등록
apic user-registries:create \
  --server mgmt.prod.example.com \
  --org admin \
  user-registry.yaml

# Third-party OAuth Provider 등록
apic oauth-providers:create \
  --server mgmt.prod.example.com \
  --org admin \
  oauth-provider.yaml

# 치환한 파일에는 시크릿이 들어 있으므로 삭제
rm user-registry.yaml oauth-provider.yaml
```

> **참고:** 매니페스트의 필드 이름은 API Connect 버전에 따라 다를 수 있습니다. 적용하기 전에 UI에서 Provider를 하나 등록하고 `apic oauth-providers:get` 출력과 비교하세요. UI 경로는 **API Manager > Resources > OAuth Providers > Add > Third party OAuth provider**입니다. 백엔드에 토큰을 그대로 전달하려면 **Authorization header pass through**를 켜야 합니다.
>
> Toolkit 12는 서버 인증서를 검증합니다. 사설 CA를 쓰는 서버라면 `apic login`에 `--certificate-authority ca.crt`를 추가하세요.

### 3. DataPower Assembly에 정책 적용

API YAML (`apic/datapower/api2-datapower-oas3.0.yaml` 등)의 `x-ibm-configuration.assembly.execute`에
[`keycloak-oauth-policy.yaml`](keycloak-oauth-policy.yaml)의 **Pattern D** 블록을 복사합니다.

---

## 관련 파일

- [`../datapower/`](../datapower/) — DataPower 배포 YAML (api1~api5, Swagger 2.0 + OAS 3.0)
- [`../webmethods/`](../webmethods/) — webMethods 배포 YAML
- [`../nano/`](../nano/) — Nano Gateway 배포 YAML (OAS 3.0 전용). Nano는 이 폴더의 assembly 정책 대신 JWT Provider와 `ExtractIdentity` → `Authenticate` → `Authorize` 정책을 사용
- [`../../api2-salary/`](../../api2-salary/) — Keycloak JWKS 검증 FastAPI 백엔드 소스
