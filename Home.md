# gateway 위키

`gateway`는 `leedohyun.com` / `posselect.com` 클러스터 전체 서비스의 **단일 진입점(Spring Cloud Gateway WebFlux/Netty)** 이자, 클러스터 전역 운영 지식(ADR·인시던트·도메인 용어 사전)의 허브입니다.

## gateway 문서

- [라우팅 · 인증 아키텍처](Routing-and-Auth-Architecture) — 호스트별 라우팅 테이블, `JwtAuthenticationFilter` 인증/헤더 주입, `PUBLIC_EXACT_PATHS` 화이트리스트, Redis 레이트리밋, 서킷브레이커, 에러 페이지, CSP 수집
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — `local` 프로필 실행, Gradle/Testcontainers 테스트, `verify.sh`, CI/CD·Trivy 게이트, `8081` management 포트 격리

## 클러스터 전역 지식 (SSOT)

- [클러스터 운영 인시던트 & 함정 모음](Cluster-Ops-Incidents-and-Gotchas) — 인증서/프록시, 배포 사고, 재부팅 장애, CI/CD 함정, 게이트웨이 라우트 화이트리스트 등
- [아키텍처 결정 기록 (ADR)](Architecture-Decision-Records) — 게이트웨이 단일 진입점, Keycloak 위임 인증, 단일 노드 유지, Outbox 우선, Redmine→GitHub Projects 전환, 캐시 계층·캐시 금지 목록
- [도메인 용어 사전 (Glossary)](Glossary) — enum 값·API 필드·i18n 키·UI 라벨의 단일 기준(다른 저장소에 복제하지 않음)
- [알림 대응 런북 (Alert Runbooks)](Alert-Runbooks)
- [공개 문서 허브 (architecture/docs)](https://github.com/lee-dohyun/architecture/blob/main/docs/README.md) — 전 저장소 문서·공통 표준·공개 ADR·위키 단일 인덱스 — Prometheus/Alertmanager 커스텀 알림별 1차 진단·복구 절차 (`runbook_url` 연결 대상)

---

## PosSelect / 클러스터 전체 위키 디렉터리

| 영역 | 저장소 | 위키 | 역할 |
|---|---|---|---|
| **진입점 · 인프라** | `gateway` | [gateway Wiki](https://github.com/lee-dohyun/gateway/wiki) | 전 도메인 단일 진입점, JWT 인증, 전역 ADR/인시던트/Glossary |
| **백엔드 API** | `auth.api` | [auth.api Wiki](https://github.com/lee-dohyun/auth.api/wiki) | Keycloak `customer` realm 어댑터, 회원·등급·배송지·알림·1:1 문의 |
| **백엔드 API** | `product.api` | [product.api Wiki](https://github.com/lee-dohyun/product.api/wiki) | 카탈로그·옵션/변형·재고·장바구니·찜·판매자/검수·리뷰·RAG Q&A |
| **백엔드 API** | `order.api` | [order.api Wiki](https://github.com/lee-dohyun/order.api/wiki) | 주문·결제(Mock)·환불·클레임(취소/반품/교환)·배송·재고 보상 |
| **고객 프론트** | `store.front` | [store.front Wiki](https://github.com/lee-dohyun/store.front/wiki) | 쇼핑몰 메인 랜딩 (`www.posselect.com` / `home.posselect.com`) |
| **고객 프론트** | `customer.front` | [customer.front Wiki](https://github.com/lee-dohyun/customer.front/wiki) | 로그인·가입·온보딩·마이페이지 (`customer.posselect.com`) |
| **고객 프론트** | `product.front` | [product.front Wiki](https://github.com/lee-dohyun/product.front/wiki) | 상품 목록·상세·장바구니·비회원 주문 조회 (`product.posselect.com`) |
| **관리 · 파트너** | `admin.front` | [admin.front Wiki](https://github.com/lee-dohyun/admin.front/wiki) | 직원 백오피스 (`admin.posselect.com`, Keycloak `staff` realm) |
| **관리 · 파트너** | `partner.front` | [partner.front Wiki](https://github.com/lee-dohyun/partner.front/wiki) | 판매자 파트너센터 (`partner.posselect.com`, Keycloak `partner` realm) |
| **개발 도구** | `tool.front` | [tool.front Wiki](https://github.com/lee-dohyun/tool.front/wiki) | PosSelect 사내 개발 도구 모음 · QR 생성기 (`tool.posselect.com`) |
| **공통 UI** | `posselect-ui` | [posselect-ui Wiki](https://github.com/lee-dohyun/posselect-ui/wiki) | `@posselect/ui` 디자인 시스템 (토큰·Tailwind·Storybook) |
| **공통 UI** | `posselect-shell` | [posselect-shell Wiki](https://github.com/lee-dohyun/posselect-shell/wiki) | 전 프론트 공통 런타임 Header/Footer 셸 (`shell.posselect.com`) |
| **시각화 · E2E** | `architecture` | [architecture Wiki](https://github.com/lee-dohyun/architecture/wiki) | 클러스터 구조도 웹앱 (`architecture.leedohyun.com`) & Playwright E2E |
