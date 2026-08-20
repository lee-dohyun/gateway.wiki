# 클러스터 운영 인시던트 & 함정 모음

leedohyun.com / posselect.com이 올라가 있는 단일 노드 K3s 클러스터를 운영하면서 실제로 겪은 장애와 반복되는 함정을 정리합니다. `gateway`가 전체 서비스의 단일 진입점이라 클러스터 전역에 걸친 이슈는 특정 서비스 저장소가 아니라 관례상 이 저장소 위키에 기록합니다.

> 이 페이지는 발생한 사고와 그 원인·조치·교훈을 남기는 용도입니다. 재발 방지를 위한 요약 규칙은 각 저장소의 `CLAUDE.md`/`AGENTS.md`에도 있습니다.

## 목차

- [인증서 / 프록시](#인증서--프록시)
- [배포 / 리소스 운영 사고](#배포--리소스-운영-사고)
- [2026-08-05 재부팅 폭풍 장애](#2026-08-05-재부팅-폭풍-장애)
- [새 서비스 저장소 추가 시 CI/CD 함정](#새-서비스-저장소-추가-시-cicd-함정)
- [게이트웨이 라우트 화이트리스트 함정](#게이트웨이-라우트-화이트리스트-함정)
- [하드웨어](#하드웨어)

---

## 인증서 / 프록시

### 와일드카드 인증서가 좁은 인증서로 조용히 덮어써짐 (2026-07-27)

네임스페이스마다 별개의 `Certificate` 리소스가 같은 이름의 시크릿(`leedohyun-wildcard-tls`)을 썼는데, 실제 SAN은 각자 좁게 발급돼 있어서 새 서브도메인을 추가하자 `ERR_CERT_AUTHORITY_INVALID`가 발생했다.

**조치**: `dnsNames: ["*.leedohyun.com"]`인 `Certificate` 하나(`default/leedohyun-real-wildcard`)로 통일.

**함정**: 여러 Ingress가 같은 시크릿 이름을 공유할 때 `cert-manager.io/cluster-issuer` 어노테이션을 지우지 않으면, ingress-shim이 그 Ingress 기준으로 좁은 범위의 인증서를 다시 만들어 와일드카드 인증서를 덮어쓴다. 실제로 이 문제로 인증서가 롤백된 적이 있다.

### 임베디드 관리 UI 프록시 시 Host/Origin/Referer 불일치 (2026-07-27)

내부 관리용 웹 UI를 서브도메인으로 프록시했더니 로그인 루프가 발생했다. 원인은 대상 애플리케이션이 Host/Origin/Referer 헤더를 자기 원래 도메인과 비교해 CSRF를 검증하기 때문— 게이트웨이가 클러스터 내부로 요청을 보낼 때 원본 Host를 보존하지 않고 대상 서비스 이름으로 덮어써서 검증에 실패했다.

**조치**: 프록시 계층에서 백엔드가 기대하는 Host/Origin/Referer 값으로 강제 고정.

**추가 발견**: 어떤 백엔드는 `X-Forwarded-Host`를 자동으로 신뢰해 문제가 없었지만, 그렇지 않은 백엔드는 무한 리다이렉트에 빠졌다. Host 기반으로 허용 도메인을 검증하는 프레임워크(Django `ALLOWED_HOSTS`, Rails, WordPress 등)를 프록시 뒤에 둘 때는 `X-Forwarded-Host`를 실제 Host로 승격하는 설정이 필요한지 먼저 확인해야 한다.

### Ingress의 네임스페이스 제약

Kubernetes Ingress는 다른 네임스페이스의 Service를 backend로 지정할 수 없다. 게이트웨이가 `default` 네임스페이스에 있다 보니, 다른 네임스페이스의 서비스를 노출하려면 그 네임스페이스의 기존 Ingress를 재사용하는 대신 `default`에 전용 Ingress와 TLS를 새로 만드는 방식이 필요했다.

---

## 배포 / 리소스 운영 사고

### 중복 Helm 릴리스 정리 중 전 도메인 장애 (2026-07-29)

유령 상태로 남아있던 `traefik` 네임스페이스의 Helm 릴리스를 정리 목적으로 `helm uninstall`했더니, 클러스터 전역 리소스인 `IngressClass traefik`까지 함께 삭제되어 전 도메인이 즉시 404가 됐다. `IngressClass`를 재생성해 수 초 내 복구.

**교훈**: Helm 릴리스를 삭제하기 전에는 `helm get manifest`로 그 릴리스가 `ClusterRole`/`IngressClass`처럼 다른 컨트롤러와 공유되는 클러스터 스코프 리소스를 갖고 있지 않은지 먼저 확인한다.

### RollingUpdate 중 PVC 동시 마운트로 DB 데이터 유실 (2026-07-29)

단일 노드 클러스터에서 local-path(RWO) PVC는 같은 노드 안에서 새 파드와 기존 파드가 같은 PVC를 동시에 마운트하는 것을 막아주지 않는다. Postgres Deployment의 리소스 limit을 변경하는 배포 중, 새 파드가 기존 파드 종료 전에 같은 PVC를 마운트하면서 DB 데이터가 유실됐다.

**조치**: PVC를 쓰는 단일 레플리카 Deployment 전체(8개)에 `strategy: Recreate` 적용.

**함정**: 같은 작업 중 오래된 매니페스트 파일의 PVC 이름이 실제와 달라서, apply했다면 빈 새 PVC가 생성될 뻔한 사례도 발견했다. 재배포 매니페스트를 적용하기 전에는 항상 `claimName`이 `kubectl get pvc` 결과와 일치하는지 대조하고, 새로 만드는 stateful Deployment는 처음부터 `Recreate`를 기본값으로 둔다.

### PVC 3개가 314일째 Terminating 상태로 멈춰있던 것 복구 (2026-07-27)

`pvc-protection` finalizer 때문에 삭제 요청이 걸린 채로 멈춰있던 PVC 3개를 데이터 무손실로 복구했다. 순서: PV의 `reclaimPolicy`를 `Retain`으로 변경 → 대상 Deployment를 replicas 0으로 스케일다운 → PVC 삭제 완료 대기 → PV의 `claimRef` 제거 → 같은 `volumeName`을 지정한 새 PVC 생성. 이후 클러스터 전체 PV의 `reclaimPolicy`를 `Retain`으로 통일했다.

---

## 2026-08-05 재부팅 폭풍 장애

2026-08-05 22:03~22:16 사이 서버가 13분 동안 비정상 재부팅을 4회 이상 반복했고, 게이트웨이가 단일 진입점이라 **전 도메인이 503 "no available server"** 로 응답했다. 재부팅 자체의 근본 원인은 확정하지 못했으나(하드웨어 크래시 로그를 확인할 권한이 없었음), 커널에 `clocksource(TSC) unstable` 경고가 남아있었고 같은 시기 RAM이 정격 3200MHz 대신 2133MHz로 언더클럭 운영 중이던 것과 시점이 겹친다. 바로 다음 날 RAM을 교체했고, 이후 재발 없이 연속 가동 중이다.

### 핵심 패턴 — "복구 시간 > probe 타임아웃"이면 무한 재시작 루프에 빠진다

재부팅 후 각 파드가 다시 뜨는 과정에서, 정상 기동보다 훨씬 오래 걸리는 1회성 복구 작업이 있으면 기본 liveness probe가 그 복구를 끝까지 기다려주지 못하고 파드를 죽여버려서 **복구가 처음부터 영원히 반복되는 자기파괴 루프**가 발생한다.

- **Postgres**: 비정상 종료 후 데이터 디렉터리 fsync 복구에 80초 이상 소요됐지만, 기존 probe(총 대기 60초)가 그 전에 파드를 kill. `initialDelaySeconds`/`failureThreshold`를 늘려 한 번에 끝까지 복구되도록 조치(데이터 손상 없음, WAL redo 정상 완료 확인).
- **Keycloak**: Quarkus 재증강(augmentation)에 163초가 걸렸지만 기존 probe(총 150초)가 그 전에 kill. probe 타임아웃을 완화해 해결.
- 그 외 서비스들은 DB가 죽어있는 동안 연결 실패로 함께 죽어있었을 뿐이라, DB 복구 후 파드만 강제 재생성하면 정상화됐다.

**적용 방법**: 노드 크래시나 대규모 파드 동시 재시작 이후 특정 파드가 계속 CrashLoopBackOff/Unknown 상태에 머물러 있다면, 먼저 `kubectl logs --previous`로 "정상 기동이 아니라 뭔가 복구 중인데 중간에 죽는" 패턴인지 확인한다. 맞다면 파드를 계속 재시작해봐야 소용없고, 해당 Deployment의 probe `initialDelaySeconds`/`failureThreshold`를 넉넉히 늘리는 것이 정답이다.

**미적용 후속 과제**: Java 서비스들의 트레이싱 에이전트 초기화 컨테이너가 `imagePullPolicy: Always`라, 재부팅마다 이미지를 재pull하느라(2~3분/회) 게이트웨이 복구가 가장 늦었다. `IfNotPresent`로 바꾸거나 이미지 태그를 고정하는 개선이 제안됐으나, 이후 재발이 없어 "재발 시 적용"으로 보류된 채 아직 미적용 상태다.

---

## 새 서비스 저장소 추가 시 CI/CD 함정

새 마이크로서비스 저장소를 추가할 때마다 반복됐던 함정들.

### 완전히 새 저장소를 만들 때 준비해야 하는 인프라 3가지 (order.api로 처음 겪음, 2026-07-29)

기존 서비스에 엔드포인트만 추가하는 것과 달리, **완전히 새 GitHub 저장소**를 만들 때는 CI/CD가 저절로 되지 않는다. 아래 3가지를 전부 사람이 직접(또는 API로) 준비해야 한다 — 하나라도 빠지면 push해도 배포가 안 된다.

1. **GitHub Actions repo secret**: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` — organization이 아니라 개인 계정이라 저장소마다 각각 설정해야 한다(공유 안 됨). GitHub REST API로도 등록 가능하지만 값 자체(토큰)는 어딘가에서 한 번은 사람이 입력해야 한다 — 로컬에 저장돼 있지 않고 기존 저장소에서 값을 복사해올 수도 없다(API로 조회 불가, write-only).
2. **저장소 전용 self-hosted runner**: `k3s-home` 러너는 저장소 간 공유가 아니라 **저장소마다 별도 등록**돼 있다(`~/actions-runner-<repo>/`에 압축 풀고 `./config.sh --url ... --token <registration-token> --labels k3s-home`로 등록). registration token은 `POST /repos/{owner}/{repo}/actions/runners/registration-token`으로 발급(1시간 유효). 등록 자체는 sudo 불필요하지만, **systemd 서비스로 상시 등록하는 마지막 단계(`sudo ./svc.sh install && sudo ./svc.sh start`)는 sudo가 필요**해서 사람이 직접 실행해야 한다.
3. **배포 전용 RBAC + kubeconfig**: 대상 네임스페이스에 `ci-<repo>-deployer` ServiceAccount + 그 Deployment 이름으로 `resourceNames` 스코프를 좁힌 Role/RoleBinding + 장기 토큰 Secret(`kubernetes.io/service-account-token` 타입, K8s 1.24+에서는 자동 생성 안 되므로 수동 생성) 만들고, 그 토큰으로 `~/.kube-ci/<repo>-deployer.kubeconfig`를 작성한다. 클러스터 API 권한만 있으면 되고 sudo 불필요.

셋 다 새 서비스(예: payment-api)마다 반복해야 하는 절차다. 기존 저장소에 엔드포인트만 추가하는 경우엔 전혀 필요 없다.

### Dockerfile target 미지정 → 프로덕션에 dev 서버가 뜸

multi-stage Dockerfile에서 CI가 `target: production`을 명시하지 않으면 Dockerfile의 마지막 스테이지(보통 dev용)가 기본으로 빌드된다. 실제로 프로덕션 컨테이너에 `next dev`가 떠 있던 사고가 있었다.

**조치**: 새 Next.js 저장소는 처음부터 `target: production`으로 CI를 구성하고 확인한다. dev 모드는 lock 파일 누락이나 ESLint 에러 같은 빌드 전용 버그를 조용히 삼켜버려서 나중에야 발견되는 경우가 반복됐다(예: git에 커밋된 적 없는 `package-lock.json`으로 `npm ci` 실패, 미사용 `catch (err)` 변수로 인한 ESLint 빌드 에러).

### GitHub Actions "Re-run failed jobs"는 그 커밋 시점의 workflow를 실행한다

"Re-run failed jobs"를 누르면 최신 workflow 파일이 아니라 **그 커밋 당시의 workflow 파일**이 실행된다. 재실행이 필요하면 새 커밋을 push하는 것이 안전하고, rerun 버튼에 의존하지 않는다.

### Hibernate `ddl-auto: update`는 기존 CHECK 제약을 넓혀주지 않는다

enum 필드에 새 값을 추가해도 `ddl-auto: update`는 DB에 이미 걸려있는 CHECK 제약을 자동으로 갱신하지 않는다. enum 값을 추가할 때는 `ALTER TABLE ... DROP CONSTRAINT ... ADD CONSTRAINT ...`로 수동 반영이 필요하다.

---

## 게이트웨이 라우트 화이트리스트 함정

`gateway`의 `JwtAuthenticationFilter`는 보호 대상 호스트로 오는 모든 요청을 검사해서, 인증 쿠키가 없으면 **에러 없이 조용히** 홈페이지로 302 리다이렉트시킨다. 라우팅(각 서비스 저장소의 페이지/API 정의)과 인증 강제(게이트웨이의 화이트리스트)가 서로 다른 저장소에 나뉘어 있어서, 한쪽 저장소에서만 작업이 끝나면 프로덕션에서 조용히 깨질 수 있다.

**실제로 겪은 사고**: 로그인 전에도 접근 가능해야 하는 새 페이지를 프론트엔드 저장소에 추가하면서, 그 페이지가 호출하는 API 경로는 게이트웨이에 화이트리스트했지만 **페이지 경로 자체**는 빠뜨렸다. 그 결과 로그인 전 사용자가 해당 페이지에 진입할 때마다 무조건 홈으로 튕겨나가는 버그가 발생했다.

**핵심**: 페이지 경로와 그 페이지가 호출하는 API 경로는 **서로 다른 화이트리스트 항목**이다. 하나를 화이트리스트해도 다른 하나는 자동으로 풀리지 않는다.

**적용 방법**: 인증이 필요 없는 새 pre-login 페이지나 API 엔드포인트를 추가할 때는 페이지 경로와 API 경로 양쪽 모두 게이트웨이의 화이트리스트 설정을 확인한다.

---

## 하드웨어

### 메모리 증설 32GB → 64GB (2026-08-07)

4개 슬롯 메인보드에 듀얼채널로 채워 64GB 풀뱅크 구성. 클러스터 메모리 사용률이 크게 낮아졌다. 슬롯이 이미 꽉 찬 상태라 추가 증설은 전체 교체뿐이며, 더 무거운 워크로드가 필요해지면 클라우드 이전을 우선 검토할 계획이다.
