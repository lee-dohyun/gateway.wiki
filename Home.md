# gateway 위키

`gateway`는 leedohyun.com / posselect.com 전체 서비스의 단일 진입점(Spring Cloud Gateway)입니다. 이 위키는 특정 서비스 저장소 하나에 속하지 않는 **클러스터 전역 운영 지식**을 기록하는 곳입니다.

## 페이지

- [클러스터 운영 인시던트 & 함정 모음](Cluster-Ops-Incidents-and-Gotchas) — 인증서/프록시, 배포 사고, 재부팅 장애, CI/CD 함정, 게이트웨이 라우트 화이트리스트 등
- [아키텍처 결정 기록 (ADR)](Architecture-Decision-Records) — 왜 이렇게 설계했는가: 게이트웨이 단일 진입점, Keycloak 위임 인증, 단일 노드 유지, Outbox 우선, Redmine→GitHub Projects 전환, 캐시 계층·캐시 금지 목록
- [도메인 용어 사전 (Glossary)](Glossary) — enum 값·API 필드·i18n 키·UI 라벨의 기준. 주문/배송/결제/환불/재고/등급/권한/식별자, 미확정 용어(판매자·i18n 키)
