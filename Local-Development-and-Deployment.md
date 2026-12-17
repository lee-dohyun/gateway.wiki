# 로컬 개발 · 배포 가이드

## 1. 기술 스택 및 요구사항

- **Java**: 21 (Temurin)
- **Framework**: Spring Boot `4.0.8` / Spring Cloud `2025.1.3` (`spring-cloud-starter-gateway-server-webflux`)
- **Build**: Gradle Wrapper (`./gradlew`)
- **의존성 참고**: `build.gradle` 에 취약점 패치 목적의 `jackson-bom.version`(`3.1.7`), `jackson-2-bom.version`(`2.21.7`) 오버라이드가 포함되어 있습니다. Boot 업그레이드 시 관리 버전이 이를 넘어서면 해당 속성을 제거해야 합니다.

---

## 2. 로컬 실행 및 테스트

### 로컬 프로필 실행
`src/main/resources/application-local.yml` 은 `*.localhost` 호스트 기반 로컬 라우팅과 보안 설정을 제공합니다.

```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```

### 테스트 실행
`LoginRateLimitRedisTest` 등 Redis 연동을 검증하는 테스트는 **Testcontainers** 를 사용합니다. 이 서버 환경에서는 rootless Podman 소켓을 지정해야 통합 테스트가 정상 실행됩니다.

```bash
# 전체 테스트
DOCKER_HOST="unix:///run/user/1000/podman/podman.sock" TESTCONTAINERS_RYUK_DISABLED=true ./gradlew test

# 단일 테스트 클래스
./gradlew test --tests "com.dh.gateway.KeycloakPublicPathRouteTest"
```

주요 회귀 방지 테스트:
- `KeycloakPublicPathRouteTest`: Keycloak 내부 경로 차단 라우트 순서 고정
- `LoginRateLimitRouteTest` / `LoginRateLimitRedisTest`: admin/partner 로그인 레이트리밋 순서·Redis 동작 고정
- `WordpressSecurityRouteTest`: 블로그 정보 유출 차단 및 로그인 레이트리밋 순서 고정
- `HomeWishlistRouteTest` / `HomeCanonicalRedirectRouteTest`: `home` -> `www` 301 및 `/api/wishlists/**` 라우트 우선순위 고정
- `TrustedProxiesPropertyTest`: `trusted-proxies` 설정 회귀 방지

### 푸시 전 검증 (`scripts/verify.sh`)
로컬 `.githooks/pre-push` 및 Claude 훅이 공통으로 `scripts/verify.sh` 를 호출해 컴파일·테스트를 수행합니다(문서·설정만 변경 시 자동 생략).

---

## 3. 환경변수 (`SHOP_*`)

`application.yml` 의 기본값은 클러스터 내부 주소를 가리키며 아래 환경변수로 오버라이드할 수 있습니다.

| 변수 | 기본값 | 설명 |
|---|---|---|
| `SHOP_KEYCLOAK_ISSUER` | `https://keycloak.posselect.com/realms/customer` | JWT `iss` 검증 기대값 |
| `SHOP_KEYCLOAK_REALM_URL` | `http://keycloak-service.keycloak.svc.cluster.local/realms/customer` | JWKS 조회용 내부 URL |
| `SHOP_PROTECTED_HOSTS` | `customer.posselect.com` | 로그인 필수 호스트 목록 |
| `SHOP_OPTIONAL_AUTH_HOSTS` | `product.posselect.com` | 선택 인증 호스트 목록 |
| `SHOP_HOME_HOSTS` | `home.posselect.com,www.posselect.com` | 공개 랜딩 호스트 목록 |
| `SHOP_NOINDEX_HOSTS` | `customer,partner,admin,monitoring,keycloak,minio.*` | `X-Robots-Tag: noindex, nofollow` 호스트 |
| `SHOP_LOGIN_URL` | `https://customer.posselect.com/login` | 미인증 리다이렉트 목적지 |

---

## 4. CI/CD 및 운영 배포 주의사항

- **PR 검증 (`.github/workflows/pr-check.yml`)**: `pull_request` 시 Gradle 테스트를 실행합니다.
- **배포 파이프라인 (`.github/workflows/docker-image.yml`)**:
  1. `main` push 시 `ubuntu-latest` (JDK 21 고정)에서 `./gradlew build` 수행
  2. Docker Hub에 `:latest` 및 `:<github.sha>` 이미지 푸시
  3. **Trivy 이미지 스캔 게이트**: 수정본이 존재하는 CRITICAL 취약점(`ignore-unfixed`) 발견 시 배포 단계 중단
  4. self-hosted runner(`k3s-home`)가 `kubectl set image` + `rollout status` 로 프로덕션 즉시 반영
- **포트 격리 변경 시**: `management.server.port` (`8081`)를 바꾸면 `~/msa/spring-cloud-gateway/gateway-deployment.yaml` 의 probe 포트와 `~/msa/monitoring/app-servicemonitors.yaml` 도 함께 수정해야 합니다.
- **메이저/의존성 업그레이드**: 배포 전 `~/msa/scripts/compare-images.sh` 로 운영 이미지와 전달 헤더·라우팅 동작을 비교 검증합니다.
- **문서 전용 커밋**: 커밋 메시지 제목·본문에 `[skip ci]` 를 넣으면 빌드를 건너뜁니다(단, 다른 커밋 인용 시 의도치 않게 `[skip ci]` 가 본문에 들어가지 않도록 주의).
