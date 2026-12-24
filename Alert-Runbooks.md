# PosSelect / 클러스터 알림 대응 런북 (Alert Runbooks)

이 문서는 클러스터 PrometheusRule(`posselect-service-alerts`, `minio-alerts`, `velero-offsite-alerts`)에 등록된 모든 커스텀 알림의 1차 진단·대응 절차를 정의한다.
각 알림의 `runbook_url` 어노테이션은 [gateway Wiki — Alert-Runbooks](https://github.com/lee-dohyun/gateway/wiki/Alert-Runbooks) 의 동일 섹션 앵커를 가리킨다.

> **공통 트리아지 도구**
> - **RED 대시보드**: `https://monitoring.posselect.com/d/posselect-service-red` (`$service` 드롭다운으로 서비스별 Rate/Error/Duration 확인)
> - **로그 ↔ 트레이스 상관 조회**: Grafana Explore(Loki)에서 `{namespace=~"default|customer"} | json` 으로 필터링한 뒤 로그의 `TraceID` 링크(`View Trace in Jaeger`) 또는 `RequestID` 링크(`Filter Logs by RequestID`)로 점프
> - **노드 리소스 확인**: `kubectl top nodes && kubectl top pods -A --sort-by=memory | head -20`

---

## GatewayHigh5xxRate

- **조건**: `spring-cloud-gateway-service`의 5xx 응답 비율이 5분 평균 5% 초과 (최소 처리량 `> 0.05 req/s`)
- **심각도**: `critical`
- **영향**: `posselect.com` / `leedohyun.com` 전 도메인이 게이트웨이를 경유하므로 사용자 요청 실패가 직결된다.

### 즉시 확인
1. **어느 라우트/백엔드에서 5xx가 나는지 분리**:
   - Grafana RED 대시보드의 **Top Error URIs**·**Errors** 패널 확인.
   - 또는 게이트웨이 로그 확인:
     ```bash
     kubectl -n default logs deploy/spring-cloud-gateway --tail=100 | grep -E '"level":"(ERROR|WARN)"|50[0-4]'
     ```
2. **백엔드 파드·엔드포인트 상태 확인**:
   ```bash
   kubectl get pods -n default -n customer
   kubectl get events -A --sort-by=.lastTimestamp | tail -20
   ```
3. **상관 ID로 종단 추적**:
   - 실패 로그의 `trace_id` 또는 `requestId`를 Grafana Explore(Loki)에서 검색해 게이트웨이 → `auth-api`/`product-api`/`order-api` 호출 체인과 예외 스택트레이스를 확인한다.

### 복구 절차
- 최근 배포 직후 급증했다면 직전 정상 이미지로 롤백:
  ```bash
  kubectl rollout history deploy/<name> -n <ns>
  kubectl rollout undo deploy/<name> -n <ns>
  ```
- 서킷브레이커 OPEN 상태라면 업스트림(`auth-api`/`product-api`/`order-api`/Postgres/Redis/Keycloak) 복구 후 자동 Half-Open 회복을 확인한다.
- 특정 파드가 OOMKilled(`Exit Code 137`)면 `kubectl describe pod`로 메모리 한도 및 직전 로그를 확인한다.

---

## GatewaySlowP95

- **조건**: Traefik → `spring-cloud-gateway` p95 응답 시간이 10분 연속 2초 초과
- **심각도**: `warning`

### 즉시 확인
1. **서비스별 지연 분리**:
   - Grafana RED 대시보드의 **Latency Percentiles (p50/p95/p99)** 및 **Avg & Max Latency by Service**로 어느 서비스가 느린지 확인한다.
2. **느린 트레이스 확인**:
   - Grafana Explore(Loki)에서 해당 시각 로그의 `TraceID`를 클릭해 Jaeger 스팬 워터폴에서 DB 쿼리 / 외부 호출(Keycloak, OpenAI, SMTP) / Redis 지연을 특정한다.
3. **단일 노드 리소스(특히 HDD I/O, CPU) 확인**:
   ```bash
   kubectl top nodes
   uptime
   iostat -xz 1 3 2>/dev/null || vmstat 1 3
   ```

### 복구 절차
- 동시 빌드/테스트(self-hosted runner, Gradle Testcontainers 등)나 백업 CronJob과 겹친 일시적 CPU/HDD 경합이면 종료 후 회복을 확인한다.
- 특정 API의 N+1 쿼리·인덱스 누락이 보이면 쿼리 플랜(`EXPLAIN ANALYZE`)을 점검한다.
- 단일 파드 JVM GC 스파이크라면 RED 대시보드 **JVM Heap Used %** 확인 후 필요 시 롤링 재시작한다.

---

## CertificateExpiringSoon

- **조건**: cert-manager 인증서 만료까지 14일 미만 (1시간 지속)
- **심각도**: `warning`
- **대상**: 와일드카드 인증서 2종(`leedohyun-real-wildcard-tls`, `posselect-real-wildcard-tls`)

### 즉시 확인
```bash
kubectl get certificate,certificaterequest,order,challenge -A
kubectl describe certificate -n <namespace> <name>
kubectl -n cert-manager logs deploy/cert-manager --tail=100
```

### 복구 절차
- DNS-01(Route 53) 챌린지 실패가 가장 흔하다: IAM 자격증명 Secret(`cert-manager` 네임스페이스)과 ClusterIssuer 상태를 확인한다(`kubectl describe clusterissuer`).
- 주의: Ingress에 `cert-manager.io/cluster-issuer` 어노테이션을 임의로 추가하지 말 것(와일드카드 인증서 덮어쓰기 사고 이력).
- 원인 해소 후 강제 재발급이 필요하면 `cert-manager`의 `cmctl renew` 또는 실패한 `CertificateRequest` 삭제로 재시도를 유도한다.

---

## CertificateMetricsMissing

- **조건**: `certmanager_certificate_expiration_timestamp_seconds` 메트릭이 30분 이상 부재
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n cert-manager get pods,svc,servicemonitor
kubectl -n monitoring get servicemonitor -A | grep cert-manager
```
- Prometheus Targets UI(`monitoring.posselect.com` 또는 `http://10.43.55.185:9090/targets`)에서 `cert-manager` 스크레이프 오류를 확인한다.

### 복구 절차
- `cert-manager` 파드가 내려갔다면 로그 확인 후 복구.
- ServiceMonitor가 누락/변경됐다면 `kubectl diff -f ~/msa/monitoring/cert-manager-servicemonitor.yaml` 확인 후 재적용한다.

---

## DbBackupFailed

- **조건**: `db-backup-*` CronJob(`customer` / `keycloak` 논리 백업, 매일 04:00/04:10 KST)이 재시도 소진 후 최종 실패
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl get jobs -n customer -n keycloak | grep db-backup
kubectl -n <namespace> logs job/<job_name> -c dump
kubectl -n <namespace> logs job/<job_name> -c upload
```

### 복구 절차
- `dump` 실패: Postgres 파드 상태(`kubectl -n <ns> get pods`), DB 자격증명 Secret, 디스크 여유(`df -h`) 확인.
- `upload` 실패: MinIO 파드 상태(`kubectl -n minio get pods`), `db-backups` 버킷 및 NetworkPolicy(`allow-minio-api`) 확인.
- 원인 해결 후 수동 1회 실행으로 회복 검증:
  ```bash
  kubectl -n <namespace> create job --from=cronjob/db-backup-<namespace> db-backup-manual-$(date +%Y%m%d%H%M)
  ```
- 복구 절차 상세: `~/msa/db-backup/RESTORE.md`.

---

## DbBackupStale

- **조건**: `db-backup-*` 최근 성공 완료 시각으로부터 30시간(`108000s`) 초과
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl get cronjob,jobs -n customer -n keycloak | grep db-backup
kubectl describe cronjob -n <namespace> db-backup-<namespace>
```

### 복구 절차
- CronJob이 `SUSPEND=True`로 묶여 있거나 이전 Job이 멈춰(`Active`) 있는지 확인한다.
- 실패한 Job이 있다면 [DbBackupFailed](#dbbackupfailed) 절차를 따른다.
- 정상화 후 수동 Job 실행으로 최신 백업을 확보한다.

---

## DbBackupNeverSucceeded

- **조건**: `customer` 또는 `keycloak` 네임스페이스에 `db-backup-*` 성공 완료 기록이 36시간 동안 부재
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl get cronjob -A | grep db-backup
kubectl get jobs -n customer -n keycloak | grep db-backup
```

### 복구 절차
- CronJob 매니페스트 배포 여부(`~/msa/db-backup/`)와 `successfulJobsHistoryLimit`(최소 1 이상 유지 필요)를 점검한다.
- 수동 Job을 실행해 완료(`Complete`) 및 MinIO `db-backups` 버킷 업로드를 확인한다.

---

## PgWalArchiveFailed

- **조건**: `customer` Postgres의 `pg_stat_archiver_failed_count`가 15분 내 증가
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n customer logs deploy/postgres --tail=100 | grep -iE "archive|wal|minio|error"
kubectl -n customer exec deploy/postgres -- psql -U postgres -c "SELECT archived_count, failed_count, last_archived_wal, last_failed_wal, last_failed_time FROM pg_stat_archiver;"
```

### 복구 절차
- MinIO 상태(`kubectl -n minio get pods`), `pg-pitr` 버킷, `customer` 네임스페이스의 NetworkPolicy(`allow-minio-api`) 및 PITR 자격증명 Secret을 점검한다.
- WAL 파일이 로컬 `pg_wal`에 누적돼 디스크를 채울 수 있으므로 장시간 방치하지 않는다(`df -h`).

---

## PgWalArchiveStale

- **조건**: `customer` Postgres의 마지막 WAL 아카이브 경과 시간이 25시간(`90000s`) 초과
- **심각도**: `warning`
- **배경**: 무부하 시에도 일일 `pg-basebackup-customer`(03:30 KST)가 최소 24시간마다 WAL 스위치를 유발하므로 25시간 초과는 아카이빙 정체 신호다.

### 즉시 확인
```bash
kubectl -n customer exec deploy/postgres -- psql -U postgres -c "SHOW archive_mode; SHOW archive_command; SELECT * FROM pg_stat_archiver;"
kubectl -n customer get cronjob,jobs | grep pg-basebackup
```

### 복구 절차
- `archive_mode`가 `on`인지 확인하고, `pg-basebackup-customer`가 정상 실행됐는지 확인한다.
- 필요 시 수동 WAL 스위치 테스트: `SELECT pg_switch_wal();` 후 `last_archived_time` 갱신을 확인한다.

---

## PgBaseBackupFailed

- **조건**: `pg-basebackup-*` CronJob(PITR 물리 베이스 백업, 매일 03:30 KST) 최종 실패
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n customer get jobs | grep pg-basebackup
kubectl -n customer logs job/<job_name> -c basebackup
kubectl -n customer logs job/<job_name> -c upload
```

### 복구 절차
- `basebackup` 실패: Postgres replication 권한·디스크 공간(`df -h`) 확인.
- `upload` 실패: MinIO `pg-pitr` 버킷 및 NetworkPolicy 확인.
- 원인 해결 후 수동 Job 실행으로 검증 (`~/msa/db-backup/RESTORE.md` 참고).

---

## PgBaseBackupStale

- **조건**: `pg-basebackup-*` 최근 성공 완료 시각으로부터 30시간(`108000s`) 초과
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n customer get cronjob,jobs | grep pg-basebackup
kubectl -n customer describe cronjob pg-basebackup-customer
```

### 복구 절차
- `SUSPEND` 상태, 멈춘 Active Job, 최근 실패 로그를 점검한 뒤 수동 실행으로 회복을 확인한다.

---

## PgBaseBackupNeverSucceeded

- **조건**: `customer` 네임스페이스에 `pg-basebackup-*` 성공 완료 기록이 36시간 동안 부재
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n customer get cronjob,jobs | grep pg-basebackup
```

### 복구 절차
- `~/msa/db-backup/pitr-basebackup.yaml` 적용 여부와 `successfulJobsHistoryLimit`를 확인하고 수동 1회 실행해 완료를 확인한다.

---

## MinioPodRestarted

- **조건**: `minio` 네임스페이스 MinIO 컨테이너가 15분 내 재시작됨
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n minio describe pod -l app=minio | grep -A 15 "Last State:"
kubectl -n minio logs deploy/minio --previous --tail=100
```

### 복구 절차
- `OOMKilled`이면 [MinioHighMemoryUsage](#miniohighmemoryusage) 절차를 따른다.
- 스토리지 오류면 호스트 디스크 용량(`df -h`)과 PVC(`local-path`) 상태를 확인한다.
- MinIO는 이미지(`cdn`), Velero 백업, DB/PITR 백업 저장소이므로 기동 후 `kubectl -n minio get pods` Ready 및 `static.leedohyun.com` 응답을 검증한다.

---

## MinioHighMemoryUsage

- **조건**: MinIO 컨테이너 working set 메모리가 limit의 85% 초과 (5분 지속)
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n minio top pod
kubectl -n minio logs deploy/minio --tail=50
kubectl get jobs -A | grep -E "backup|velero|kopia"
```

### 복구 절차
- Velero/DB 백업 업로드 등 대용량 스트리밍 작업과 겹친 일시적 상승인지 확인한다.
- 지속적으로 85%를 넘으면 `~/msa/minio/` Deployment의 memory limit 조정을 검토한다(단일 노드 `strategy: Recreate` 유지).

---

## VeleroOffsiteSyncFailed

- **조건**: `velero-offsite-sync-*` CronJob(매일 05:00 KST, rclone crypt 동기화) 최종 실패
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n velero get jobs | grep velero-offsite-sync
kubectl -n velero logs job/<job_name>
```

### 복구 절차
- `--max-delete` 한도 초과로 중단됐다면 **원본 버킷(`velero-backups`/`db-backups`)의 대량 삭제·손상 여부부터** 확인한다(오프사이트 사본 덮어쓰기 방지 안전장치).
- 네트워크/자격증명 오류라면 `velero/velero-offsite` Secret 및 대상 스토리지 접근성을 점검한다(`~/msa/velero/offsite/RESTORE.md`).

---

## VeleroOffsiteSyncStale

- **조건**: `velero-offsite-sync-*` 최근 성공 완료 시각으로부터 36시간(`129600s`) 초과
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n velero get cronjob,jobs | grep velero-offsite-sync
kubectl -n velero describe cronjob velero-offsite-sync
```

### 복구 절차
- 멈춘 Active Job 또는 실패 원인([VeleroOffsiteSyncFailed](#velerooffsitesyncfailed))을 해결한 뒤 수동 Job으로 동기화를 재개한다.

---

## VeleroOffsiteSyncNeverSucceeded

- **조건**: `velero` 네임스페이스에 `velero-offsite-sync-*` 성공 완료 기록이 36시간 동안 부재
- **심각도**: `warning`

### 즉시 확인
```bash
kubectl -n velero get cronjob,jobs | grep velero-offsite-sync
```

### 복구 절차
- `~/msa/velero/offsite/cronjob.yaml` 배포 상태와 `secret/velero-offsite` 존재 여부를 확인한 뒤 수동 실행으로 1회 완료를 검증한다.

---

## OrderInventoryCompensationStuck

- **조건**: `max(order_inventory_compensations_pending{job="order-api", status="RESTORING"}) > 0` (15분 지속)
- **심각도**: `critical`
- **원인**: 결제 실패·환불·클레임 처리 후 재고 복원(`product-api` 내부 호출)이 15분 이상 완료되지 않았다. `WATCHING`은 결제 진행 중 잠시 생기는 정상 상태이나, `RESTORING` 정체는 해당 상품의 재고 잠김·이탈 위험 신호다.

### 즉시 확인
- **Prometheus 쿼리**:
  ```promql
  max(order_inventory_compensations_pending{job="order-api", status="RESTORING"})
  ```
- **파드 및 로그 확인**:
  ```bash
  kubectl -n customer get pods -l 'app in (order-api,product-api)'
  kubectl -n customer logs deploy/order-api --tail=150 | grep -iE "compensation|restor|product|error|warn"
  ```
- **DB 정체 건 조회**:
  ```bash
  kubectl -n customer exec deploy/postgres -- psql -U postgres -d ordersdb -c \
    "SELECT id, order_id, reason, status, attempts, last_error, updated_at FROM inventory_compensations WHERE status <> 'DONE' ORDER BY updated_at ASC;"
  ```

### 복구 절차
1. `product-api` 가용성 및 `customer` 네임스페이스 네트워크·DB 상태를 확인해 장애 원인을 제거한다.
2. `order-api`의 보상 스윕(`InventoryCompensator`, 60초 주기)은 `EXHAUSTED` 없이 무한 재시도하므로 원인이 해소되면 자동 복구된다.
3. `last_error`가 4xx(데이터 불일치 등 재시도로 해결 불가)라면 해당 `order_id`의 실제 상품 재고와 주문 상태를 대조한 뒤 수동 보정한다.
4. `max(order_inventory_compensations_pending{job="order-api", status="RESTORING"}) == 0` 복귀를 확인한다.

---

## OrderNotificationFailureBacklog

- **조건**: `max(order_notification_failures_pending{job="order-api", status="EXHAUSTED"}) > 0` 또는 `max(order_notification_failures_pending{job="order-api", status="PENDING"}) > 10` (15분 지속)
- **심각도**: `warning`
- **원인**: `notification_failures` 테이블에 재시도 한도(최대 10회 / 24시간)를 소진한 `EXHAUSTED` 건이 발생했거나, 일시 실패로 `PENDING` 백로그가 10건을 초과했다.

### 즉시 확인
- **Prometheus 쿼리**:
  ```promql
  order_notification_failures_pending{job="order-api"}
  ```
- **DB 백로그 상세 조회** (이메일 등 개인정보 원문 미저장):
  ```bash
  kubectl -n customer exec deploy/postgres -- psql -U postgres -d ordersdb -c \
    "SELECT status, kind, attempts, next_retry_at, last_error, count(*) FROM notification_failures WHERE status <> 'RESOLVED' GROUP BY 1,2,3,4,5 ORDER BY count(*) DESC LIMIT 30;"
  ```
- **하위 서비스 확인**:
  ```bash
  kubectl -n mail get pods
  kubectl -n customer get pods -l app=auth-api
  kubectl -n customer logs deploy/order-api --tail=150 | grep -iE "notification|mail|smtp|authapi|error"
  ```

### 복구 절차
1. `PENDING` 누적: `mail` 서버(SMTP 587+SASL) 또는 `auth-api` `/internal/notifications` 장애를 먼저 복구한다. 복구 후 `NotificationRetryWorker`(60초 주기)가 자동 재시도한다.
2. `EXHAUSTED` 발생: 원인(수신자 주소 오류, 외부 SMTP 차단, `auth-api` 서킷브레이커 OPEN 등)을 확인하고, 필요한 경우 고객에게 수동 안내한 뒤 해당 행을 `RESOLVED`로 전환한다.
3. `order_notification_failures_pending{job="order-api"}`가 0으로 수렴하는지 확인한다.

---

## OrderNotificationHighFailureRate

- **조건**: 최근 15분 `order_notification_total{job="order-api"}` 중 `outcome="failed"` 비율이 20% 초과이고 실패 건수가 3건 이상 (5분 지속)
- **심각도**: `warning`
- **원인**: 단기간에 SMTP 발송 또는 `auth-api` 알림함 등록이 연속 실패하고 있다(백로그 임계치에 닿기 전 조기 감지).

### 즉시 확인
- **Prometheus 쿼리** (실패 종류별 분리):
  ```promql
  sum by (kind, outcome) (increase(order_notification_total{job="order-api"}[15m]))
  ```
- **로그 상관 조회** (Grafana Explore / Loki):
  ```logql
  {namespace="customer", app="order-api"} |= "notification" |= "ERROR"
  ```
  - `kind="PAID_INBOX"` 위주 실패 → `auth-api` `/internal/notifications` 장애·서킷브레이커 점검.
  - `kind="PAID"|"SHIPPED"|"DELIVERED"|"REFUNDED"` 위주 실패 → `mail` 서버·SMTP 릴레이 자격증명·네트워크 정책 점검.

### 복구 절차
1. `kind`별로 실패 대상(`auth-api` vs `mail`/SMTP)을 좁혀 복구한다.
2. `gateway#358`(외부 SMTP 릴레이) 전환 전후로 인증 실패가 났다면 `order-api`의 `MAIL_*` Secret 값과 `mail` 파드 로그를 대조한다.
3. 실패율이 정상화되고 적체된 `PENDING` 건은 [OrderNotificationFailureBacklog](#ordernotificationfailurebacklog) 절차에 따라 해소 여부를 확인한다.
