# 라우팅 · 인증 아키텍처

`gateway`는 `leedohyun.com`과 `posselect.com`의 모든 외부 HTTP 요청이 거치는 단일 진입점입니다(Spring Boot `4.0.8` / Spring Cloud `2025.1.3` / WebFlux Netty).

## 1. 전체 요청 처리 흐름

```mermaid
flowchart TD
    Client["브라우저 / API 클라이언트"] --> Traefik["Traefik Ingress (TLS 종료, 80->443 리다이렉트)"]
    Traefik -->|"trusted-proxies: 10.42.x.x"| GW["Spring Cloud Gateway (:8080)"]
    GW --> Robots["PrivateHostRobotsFilter (Order +5)<br/>noindex 호스트 X-Robots-Tag / robots.txt"]
    Robots --> Auth["JwtAuthenticationFilter (Order +10)<br/>X-User-* 제거 -> 호스트/경로별 JWT 검증 및 헤더 주입"]
    Auth --> ErrPage["GatewayErrorPageFilter (Order +20)<br/>HTML 요청에 한해 4xx/5xx 브랜드 에러 페이지 렌더링"]
    ErrPage --> Handler{"RequestMapping vs RoutePredicate"}
    Handler -->|"/api/csp-report, /fallback"| Ctrl["게이트웨이 자체 컨트롤러"]
    Handler -->|"Host + Path 매칭"| Route["프록시 라우트 (RateLimiter / CircuitBreaker) -> 백엔드 SVC"]
```

- **Actuator 포트 분리**: `management.server.port: 8081` 로 격리되어 있어 외부 `8080` 트래픽에서 `/actuator/**` 가 노출되지 않습니다. kubelet probe와 Prometheus 스크레이프만 `8081` 포트로 접근합니다.
- **X-Forwarded 헤더**: `server.forward-headers-strategy`를 끄고 `spring.cloud.gateway.server.webflux.trusted-proxies: '10\.42\.\d+\.\d+'` 및 `x-forwarded.proto-enabled: false`, `port-enabled: false`, `host-append: false` 로 Traefik 원문 전달 헤더를 보존합니다.

---

## 2. 호스트별 라우팅 요약 (`application.yml` 기준)

### 리다이렉트 · 공용 인프라 호스트
| 호스트 | 라우트 ID | 대상 / 동작 | 비고 |
|---|---|---|---|
| `leedohyun.com`, `www.leedohyun.com` | `root-redirect` | `302 -> https://architecture.leedohyun.com` | 루트 리다이렉트 |
| `posselect.com` | `shop-root-redirect` | `CanonicalHostRedirect=301, www.posselect.com` | 경로·쿼리 유지 301 |
| `*.leedohyun.com` (customer/home/product/admin/keycloak/monitoring) | `shop-*-redirect`, `monitoring-redirect` | `302 -> https://*.posselect.com` (`home`은 `www`) | 구 도메인 전환 |
| `blog.leedohyun.com`, `wordpress.leedohyun.com` | `wordpress-block-info-leak`, `wordpress-block-rest-route-users`, `wordpress-login-ratelimit`, `wordpress` | `wordpress-service:80` | `/wp-json/wp/v2/users`, `/readme.html` 404 차단 및 로그인 POST 레이트리밋 |
| `tool.leedohyun.com` | `tool` | `tool-service.tool.svc.cluster.local:80` | 구 개인 유틸리티 |
| `tool.posselect.com` | `posselect-tool` | `posselect-tool-service.tool.svc.cluster.local:80` | `tool.front` (공개) |
| `architecture.leedohyun.com`, `architecture.posselect.com` | `architecture` | `architecture-web-service.default.svc.cluster.local:80` | `architecture` 웹앱 |
| `static.leedohyun.com`, `static.posselect.com` | `minio-api`, `shop-static-assets` | `minio.minio.svc.cluster.local:9000` | `GET,HEAD`만 허용, 쓰기 메서드 `405` 차단 |
| `minio.leedohyun.com`, `minio.posselect.com` | `minio-console` | `minio-console.minio.svc.cluster.local:9001` | Host 고정 및 `Origin` 제거 |
| `image.posselect.com` | `cdn-alias`, `shop-image-proxy` | `/cdn/** -> cdn-alias-service:80`, 그 외 `imgproxy-service:8080` | CDN/이미지 프록시 |
| `keycloak.posselect.com` | `keycloak-internal-only-block`, `keycloak` | `keycloak-service.keycloak.svc.cluster.local:80` | `/admin/**`, `/realms/{master,staff,partner}/**`, 토큰·동적등록 경로 `404` 차단 |
| `monitoring.posselect.com` | `monitoring` | `monitoring-grafana.monitoring.svc.cluster.local:80` | `PreserveHostHeader` |
| `storybook.posselect.com`, `ui.posselect.com` | `posselect-shell-storybook-ref`, `posselect-ui` | `/shell/** -> posselect-shell-service:80 (/storybook/**)`, 그 외 `posselect-ui-service:80` | Storybook Composition 동일 출처 병합 |
| `shell.posselect.com` | `posselect-shell` | `posselect-shell-service.default.svc.cluster.local:80` | 공통 Header/Footer 정적 셸 |

### 쇼핑몰 서비스 호스트 (`*.posselect.com`)
| 호스트 | 경로 | 대상 서비스 | 필터 / 특이사항 |
|---|---|---|---|
| `customer.posselect.com` | `/api/auth/**` | `auth-api.customer:8080` | IP 레이트리밋(10/s, burst 20) + `authCircuitBreaker` |
| `customer.posselect.com` | `/api/orders/**` | `order-api.customer:8080` | `X-Channel: 1`, 사용자 레이트리밋(20/s, burst 50) + `orderCircuitBreaker` |
| `customer.posselect.com` | `/api/wishlists/**`, `/api/reviews/**` | `product-api.customer:8080` | `X-Channel: 1`, 사용자 레이트리밋(20/s, burst 50) + `productCircuitBreaker` |
| `customer.posselect.com` | `/api/inquiries/**` | `auth-api.customer:8080` | 사용자 레이트리밋(10/s, burst 20) + `authCircuitBreaker` |
| `customer.posselect.com` | 그 외 (`POST/PUT/PATCH/DELETE` 차단) | `customer-front.customer:3000` | `PreserveHostHeader` (SSR self-fetch용) |
| `home.posselect.com`, `www.posselect.com` | `/api/auth/**`, `/api/wishlists/**` | `auth-api` / `product-api` | `home`은 API 제외 GET/HEAD만 `www`로 301, 비-API 쓰기 `403` 차단 |
| `home.posselect.com`, `www.posselect.com` | 그 외 | `store-front.customer:3000` | 메인 랜딩 |
| `product.posselect.com` | `/api/products/**`, `/api/categories/**`, `/api/cart/**`, `/api/wishlists/**`, `/api/reviews/**` | `product-api.customer:8080` | `X-Channel: 1`, 사용자 레이트리밋(50/s, burst 100) + `productCircuitBreaker` |
| `product.posselect.com` | `/api/orders/**` | `order-api.customer:8080` | `X-Channel: 1`, 사용자 레이트리밋(20/s, burst 50) + `orderCircuitBreaker` |
| `product.posselect.com` | `/api/auth/addresses/**`, `/api/auth/me/grade` | `auth-api.customer:8080` | IP 레이트리밋(10/s, burst 20) + `authCircuitBreaker` |
| `product.posselect.com` | 그 외 (쓰기 `403` 차단) | `product-front.customer:3000` | 카탈로그/장바구니 UI |
| `admin.posselect.com` | `/api/login`, `/api/login/` (POST) | `admin-front.customer:3000` | IP 레이트리밋(burst 50, requestedTokens 10, replenish 1 -> 연속 5회 후 10초당 1회) |
| `admin.posselect.com` | `/api/**`, 그 외 | `admin-front.customer:3000` | `staff` realm 토큰은 BFF/백엔드가 직접 검증 (비-API 쓰기 `403`) |
| `partner.posselect.com` | `/api/login`, `/api/login/` (POST), `/api/**`, 그 외 | `partner-front.customer:3000` | `admin-front`와 동일 레이트리밋·BFF 패턴 (`partner` realm 직접 검증) |

> **라우트 순서 주의**: 각 프론트엔드 호스트의 `*-block-write` (`SetStatus=403`) 라우트보다 API 라우트가 반드시 앞에 위치해야 합니다. 또한 `keycloak-internal-only-block` 및 `posselect-shell-storybook-ref`도 포괄 호스트 라우트보다 앞서야 합니다.

---

## 3. 인증 필터 (`JwtAuthenticationFilter`)

`GatewaySecurityProperties`(`gateway.security.*`, `SHOP_*` 환경변수 오버라이드)로 호스트 정책을 관리합니다.

1. **위조 방지 헤더 제거**: 모든 요청 진입 시 클라이언트가 임의로 보낸 `X-User-Id`, `X-User-Email`, `X-User-Role`, `X-User-Name` 헤더를 무조건 삭제합니다.
2. **호스트/경로 분류**:
   - **선택 인증 (`optional-auth-hosts` 및 예외 경로)**: `product.posselect.com`, 그리고 `home.posselect.com`/`www.posselect.com` 의 `/api/auth/me`·`/api/wishlists/**` 요청은 `ACCESS_TOKEN` 쿠키가 유효할 때만 헤더를 주입하고, 없거나 실패해도 요청을 통과시킵니다.
   - **필수 인증 (`protected-hosts`)**: `customer.posselect.com` 은 공개 경로 외 모든 요청에서 `ACCESS_TOKEN` 쿠키 JWT를 Keycloak `customer` realm JWKS로 검증합니다(만료·서명·`iss` 클레임 확인). 실패 시 `https://customer.posselect.com/login?redirect_uri=...` 로 302 리다이렉트합니다.
   - **비대상 호스트**: `admin.posselect.com`, `partner.posselect.com` 등은 각 BFF와 백엔드가 `staff`/`partner` realm JWT를 직접 검증합니다.
3. **헤더 주입**: 검증 성공 시 `X-User-Id` (`sub` 불변 UUID), `X-User-Email`, `X-User-Name`(HTTP 헤더 ISO-8859-1 제약 때문에 UTF-8 URL 인코딩), `Authorization: Bearer <token>` 을 주입합니다.
4. **공개 화이트리스트**:
   - `PUBLIC_EXACT_PATHS`: `/api/auth/login`, `/api/auth/signup`, `/api/auth/logout`, `/api/auth/verify-email`, `/api/auth/resend-verification`, `/api/auth/refresh`, `/api/auth/find-id`, `/api/auth/callback`, `/api/auth/forgot-password`, `/api/auth/reset-password`, `/api/auth/phone/send-otp`, `/api/auth/phone/verify-otp`, `/verify`, `/api/agreements`, `/robots.txt`, `/api/csp-report`, `/auth/error`
   - `PUBLIC_PATH_PREFIXES`: `/login`, `/signup`, `/find-id`, `/find-password`, `/reset-password`, `/terms`, `/privacy`, `/_next/`, `/favicon.ico`, `/icon.svg`
   - 로그인 전 호출이 필요한 경로를 추가할 때는 반드시 이 화이트리스트를 함께 갱신해야 합니다.

---

## 4. 보조 필터 · 폴백 · 보안 엔드포인트

- **`PrivateHostRobotsFilter` (Order +5)**: `gateway.security.noindex-hosts` (`customer`, `partner`, `admin`, `monitoring`, `keycloak`, `minio.*`) 응답에 `X-Robots-Tag: noindex, nofollow` 를 부여하고 `GET/HEAD /robots.txt` 에 `Disallow: /` 를 즉시 반환합니다.
- **`CanonicalHostRedirectGatewayFilterFactory`**: 내장 `RedirectTo`가 경로를 버리는 문제를 해결하기 위해 `getRawPath()` + `getRawQuery()` 를 보존하는 301 리다이렉트를 수행합니다.
- **`RateLimiterConfig`**: `XForwardedRemoteAddressResolver.maxTrustedIndex(1)` 로 Traefik 직전 1홉의 실제 클라이언트 IP를 추출해 IP/사용자/파트너별 Redis Lua 토큰 버킷 레이트리밋을 제공합니다.
- **에러 페이지 · 서킷브레이커 (`/fallback`)**: Resilience4j 기본 설정(`slidingWindowSize: 10`, `failureRateThreshold: 50%`, `waitDurationInOpenState: 10s`, 타임아웃 `3s`)으로 폴백 시, 그리고 `GatewayErrorPageFilter` / `GatewayErrorWebExceptionHandler` 가 게이트웨이 자체 오류(400·401·403·404·429·500·502·503·504)를 처리할 때 브라우저 HTML 요청(`Accept: text/html`)이면 PosSelect 브랜드 HTML을, `/api/**` 및 JSON 요청이면 정제된 JSON을 반환합니다.
- **CSP 리포트 (`CspReportController`)**: `POST /api/csp-report` 로 레거시 `application/csp-report` 및 Reporting API(`application/reports+json`) 위반을 수집해 경고 로그로 남깁니다(최대 본문 16KB, 배치당 최대 20건, 제어문자 제거).
