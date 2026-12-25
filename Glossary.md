# Glossary — 도메인 용어 사전

> **기준 문서.** enum 값·API 필드·DB 컬럼·i18n 키·UI 라벨에서 같은 개념에는 여기 적힌 이름을 쓴다. 새 개념·상태값은 **코드보다 먼저** 여기에 한 줄 등록한다(캐논 §3 "범위 / 근거 / 용어", gateway#239).
> **출처는 코드**(enum·Flyway 마이그레이션)다. 코드와 이 문서가 어긋나면 코드가 맞고 이 문서를 고친다. 각 표의 "출처" 열이 검증 경로다.
> 저장소별로 복제하지 않는다 — 한 곳(여기)에만 둔다. 마지막 검증: 2026-08-22.

## 목차
1. [주문 상태](#1-주문-상태-orderstatus)
2. [배송 상태](#2-배송-상태-shipmentstatus)
3. [결제 상태](#3-결제-상태-paymentstatus)
4. [환불 상태](#4-환불-상태-refundstatus)
5. [재고 거래 유형](#5-재고-거래-유형-inventorytransactiontype)
6. [회원 등급](#6-회원-등급-member_grades)
7. [권한(역할)](#7-권한역할)
8. [사용자 식별자](#8-사용자-식별자)
9. [미확정 용어](#9-미확정-용어--결정-시-여기-먼저)
10. [운영 규칙](#10-운영-규칙)

---

## 1. 주문 상태 (`OrderStatus`)
출처: `order.api` `com.dh.order.domain.OrderStatus` (선언 순서 그대로)

| 값 | 뜻 | 비고 |
|----|----|------|
| `CREATED` | 주문 생성 (결제 전) | 다음 상태 `PAID` |
| `PAID` | 결제 완료 | |
| `PREPARING` | 상품 준비 중 | `ShipmentStatus.PREPARING` 과 **같은 단어가 두 enum 에 존재** — 코드에서 어느 쪽인지 타입으로 구분 |
| `SHIPPED` | 발송됨 | `ShipmentStatus.SHIPPED` 와 동일 단어 |
| `DELIVERED` | 배송 완료 | `ShipmentStatus.DELIVERED` 와 동일 단어 |
| `CANCELLED` | 취소 | 철자 `CANCELLED`(L 두 개). `CANCELED` 만들지 말 것 |
| `REFUNDED` | 환불 완료 (주문 관점 최종) | 환불 처리 자체의 진행 상태는 `RefundStatus` |

## 2. 배송 상태 (`ShipmentStatus`)
출처: `order.api` `com.dh.order.domain.ShipmentStatus`

| 값 | 뜻 |
|----|----|
| `PREPARING` | 준비 중 |
| `SHIPPED` | 발송됨 |
| `DELIVERED` | 배송 완료 |

## 3. 결제 상태 (`PaymentStatus`)
출처: `order.api` `com.dh.order.payment.PaymentStatus`

| 값 | 뜻 |
|----|----|
| `COMPLETED` | 승인 완료 |
| `FAILED` | 실패 |

> ⚠️ **`PENDING`(대기) 값이 없다** — 승인 결과만 저장한다. 비동기 결제(가상계좌 등)를 붙이며 대기 상태가 필요해지면 **여기에 먼저 등록**하고 enum·CHECK 제약을 함께 넓힌다(캐논 §3 DB 규칙).

## 4. 환불 상태 (`RefundStatus`)
출처: `order.api` `com.dh.order.payment.RefundStatus`

| 값 | 뜻 |
|----|----|
| `REQUESTED` | 환불 요청됨 |
| `COMPLETED` | 환불 완료 |
| `REJECTED` | 거절 |

## 5. 재고 거래 유형 (`InventoryTransactionType`)
출처: `product.api` `com.dh.product.domain.InventoryTransactionType`

| 값 | 뜻 |
|----|----|
| `RESTOCK` | 입고(재고 증가) |
| `ADJUSTMENT` | 수동 조정 |
| `ORDER_DEDUCT` | 주문에 의한 차감 |
| `ORDER_RESTORE` | 주문 취소/환불에 의한 복원 |

## 5-1. 재고 보상 기록 (`inventory_compensations`, 2026-10-02, order.api#34)
출처: `order.api` `V8__inventory_compensations.sql` / `InventoryCompensationStore` — 내부 테이블이라 API·화면에는 노출되지 않는다.

| `kind` | 뜻 |
|----|----|
| `PAYMENT` | 결제 시도. 재고 차감을 보내기 전에 남긴다(주문당 1행) |
| `REFUND` | 환불에 따른 재고 복원 |

| `status` | 뜻 |
|----|----|
| `WATCHING` | 차감이 나갔을 수 있고 결제 결과는 아직 모른다. 오래 남으면 중간에 죽은 시도 |
| `RESTORING` | 재고를 되돌려야 한다 — 성공할 때까지 재시도. 이 상태의 주문은 결제를 받지 않는다 |
| `DONE` | 정리 끝 |

## 5-2. 고객 통지 실패 기록 (`notification_failures`, 2026-12-22, order.api#80)
출처: `order.api` `V19__notification_failures_retry.sql`·`com.dh.order.service.NotificationKind`

| 값 (`status`) | 뜻 |
|----|------|
| `PENDING` | 재시도 대기. `next_retry_at` 이 지나면 재시도 워커가 다시 보낸다 |
| `RESOLVED` | 재시도로 보냈거나, 받을 대상이 없어져 더 할 일이 없다 |
| `EXHAUSTED` | 재시도 상한·유효 시간을 넘겨 자동으로는 더 보내지 않는다. 운영자가 판단한다 |

통지 종류(`kind`): `PAID`(결제 완료 메일) / `PAID_INBOX`(결제 완료 알림함 등록) / `SHIPPED` / `DELIVERED` / `REFUNDED`(각각 메일)

## 6. 회원 등급 (`member_grades`)
출처: `auth.api` `db/migration/V1__member_phone_grade.sql` 시드, 엔티티 `com.dh.auth.entity.MemberGrade`

| `code` | `name` | `discount_rate`(%) | `sort_order` | `is_default` |
|--------|--------|--------------------|--------------|--------------|
| `GENERAL` | 일반 | 0 | 1 | ✅ |
| `SILVER` | 실버 | 2.0 | 2 | |
| `GOLD` | 골드 | 5.0 | 3 | |
| `VIP` | VIP | 10.0 | 4 | |

- 등급 **코드는 `code` 컬럼 값**을 쓴다(`GENERAL`…). 표시명은 `name`. 둘을 섞어 키로 쓰지 말 것.
- 승급 기준 `min_spend_amount` 는 **V1~V7 마이그레이션 어디서도 값이 설정되지 않는다**(NULL). 산정 로직은 `auth.api` `MemberService` / 등급 산정 배치를 본다.
- 변경 이력은 `member_grade_history` 에 남는다(가입 시 기본 등급 부여 포함).
- 2026-08-22 기준 **등급 산정만 동작하고 `discount_rate` 적용(할인)은 미구현**이다 — 할인을 구현할 때 값의 의미(%)를 바꾸지 말 것.

## 6-1. 가입 마무리 — 온보딩 (2026-10-02, auth.api#42)
출처: `auth.api` `OnboardingController` / `MemberService.isOnboardingRequired`, `customer.front` `app/onboarding`

| 층 | 이름 |
|---|---|
| 화면 라벨(고객에게 보이는 말) | **가입 마무리** |
| 코드·API 경로 | `onboarding` (`GET`/`POST /api/auth/onboarding`, 페이지 `/onboarding`) |
| 응답 필드 | `required` (boolean) |
| 거부 코드 | `AGREEMENTS_REQUIRED`, `PHONE_NOT_VERIFIED`(회원가입과 같은 코드) |

- 뜻: 소셜 로그인으로 만들어진 회원이 **필수 약관 동의 + 휴대폰 번호 등록**을 마치는 절차. 일반 가입은 이 둘을 가입 시점에 받으므로 대상이 아니다.
- **"온보딩 필요"의 판정 기준은 `members.current_phone_number IS NULL` 하나다.** 별도 상태 컬럼·enum 을 만들지 않았다 — 새로 만들면 두 기준이 어긋난다.
- 파트너 포털의 **입점**(판매자 서류 심사, §8-1)과 다른 개념이다. 입점을 "온보딩"이라고 부르지 말 것.
- 필수 약관 **동의 시각은 저장하지 않는다**(일반 가입도 같다 — 데이터 부재).

- 2026-12-24부터 문자 인증을 임시로 꺼 두어 번호의 형식과 중복만 확인한다(gateway#437). 켜면 번호 인증도 요구한다.

## 6-1-1. 가입 이메일 인증번호 (2026-12-24, gateway#437)
출처: `auth.api` `EmailOtpController` / `email_verifications`, `customer.front` `app/signup`

| 용어(화면) | 코드·컬럼·필드 | 뜻 |
|---|---|---|
| **이메일 인증번호** | `POST /api/auth/email/send-otp`·`verify-otp` | 가입 전에 메일로 보내는 6자리 숫자. 기존 회원의 링크 인증(`verify-email`)과 다르다 |
| (화면에 없음) | `emailVerificationToken` | 인증번호를 확인한 사람에게만 주는 값. 가입 요청에 실어야 한다 |
| (거부 코드) | `EMAIL_NOT_VERIFIED` | 가입: 이메일 인증이 없거나 30분이 지났다. 로그인: 이메일 미인증 계정 |
| **문자 인증** 켜기/끄기 | `SMS_VERIFICATION_ENABLED` | 가입·가입 마무리에 휴대폰 문자 인증을 요구할지. 기본 `false` |

- 인증된 휴대폰 번호와 입력만 받은 번호는 `phone_verifications` 에 회원과 연결된 행이 있는지로 구분한다.

## 6-2. 등급 수동 조정·고정 (2026-10-02, auth.api#49)
출처: `auth.api` `AdminMemberGradeService`, `MemberGradeRecalculationService`, `members.grade_locked` / `grade_locked_until`

| 용어(화면) | 코드·컬럼·필드 | 뜻 |
|---|---|---|
| **수동 조정** | 이력 사유 접두어 `수동 조정: ` | 직원이 회원 등급을 직접 바꾸는 것. 구매확정액 기준 **정기 재산정**(매월 1일)과 구별한다 |
| **등급 고정** | `members.grade_locked`(boolean), API `lock.locked` | 수동 조정한 등급을 정기 재산정이 건너뛰는 상태. **수동 조정하면 항상 고정된다** |
| **유지 기한** | `members.grade_locked_until`(DATE), API `lockedUntil` / `lock.until` | 고정이 유효한 **마지막 날**(그날 포함, KST 기준). 비어 있으면 해제할 때까지 |
| **고정 해제** | `DELETE /api/admin/members/{sub}/grade/lock` | 고정만 푼다. 등급은 그대로 두고 다음 정기 재산정부터 다시 계산된다 |

- 기한이 지난 고정은 다음 정기 재산정이 지운다(`grade_locked=false`). 그 전에도 "유효한 고정"으로 취급하지 않는다.
- "고정"을 `lock` 이외의 이름(`pin`, `freeze`, `hold`)으로 부르지 말 것.

## 6-3. 회원 알림함 (2026-10-04, gateway#180)
출처: `auth.api` `V11__notifications.sql`·`com.dh.auth.entity.Notification`, `order.api` `OrderNotificationService`

| 용어 | 이름(코드) | 뜻 | 비고 |
|------|-----------|----|------|
| 알림함 | `notifications` (auth.api) | 회원에게 온 알림 목록. 공통 헤더의 「알림」 버튼이 보여 준다 | 조회·읽음은 `/api/auth/notifications/**`, 등록은 클러스터 내부 전용 `/internal/notifications` |
| 알림 종류 | `type` | 대문자·숫자·밑줄(`[A-Z][A-Z0-9_]*`)의 문자열. DB CHECK 로 묶지 않는다 | 새 종류를 만들면 아래 표에 먼저 등록 |
| 중복 방지 키 | `dedupKey` | (회원, 키) 가 같으면 알림을 다시 만들지 않는다 | 형식: `<종류 소문자-하이픈>:<대상 id>` |
| 읽음 | `read` (응답) / `read_at` (DB) | 회원이 알림을 눌렀거나 「모두 읽음」을 누른 상태 | |

알림 종류 값:

| 값 | 언제 | 보내는 쪽 | dedupKey |
|----|------|-----------|----------|
| `ORDER_PAID` | 주문 결제 완료 직후 | order.api | `order-paid:<주문 id>` |
| `RESTOCK_ALERT` | 품절 옵션 재고 `0 → >0` 복구 시 | product.api | `restock-alert:<alert publicId>` |
| `PRODUCT_QUESTION_ANSWERED` | 상품 Q&A 답변 등록 시 | product.api | `question-answered:<question publicId>` |

## 6-4. 사업 문의 — 입점·광고 (2026-12-22, gateway#412)
출처: `auth.api` `V15__business_inquiries.sql`·`com.dh.auth.entity.BusinessInquiry`

비로그인 방문자가 `www.posselect.com/partners`·`/ads` 에서 남기는 문의. 회원의 **1:1 문의**(`customer_inquiries`, gateway#335)와 다른 개념이고, 접수만으로 판매자 계정이 생기지 않는다(입점 심사는 §8-1 `sellers`).

| 용어(화면) | 이름(코드) | 뜻 |
|------|-----------|----|
| 사업 문의 | `business_inquiries`, API `/api/business-inquiries` | 입점 문의와 광고 문의를 묶은 이름 |
| 접수 번호 | `publicId` / `public_id` | UUIDv7. 순번 PK 는 노출하지 않는다 |
| 문의 종류 | `type` | `PARTNERSHIP` 입점 문의 · `ADVERTISING` 광고 문의 |
| 처리 상태 | `status` | `RECEIVED` 접수 · `REVIEWING` 검토 중 · `COMPLETED` 완료 |

## 6-5. 공지사항·FAQ (2026-12-22, gateway#417)
출처: `auth.api` `V17__notices_and_faqs.sql`·`com.dh.auth.entity.Notice`·`Faq`

직원이 백오피스에서 쓰고 `www.posselect.com/notices`·`/faq` 에 나오는 글. 본문은 서식 없는 일반 텍스트다.

| 용어(화면) | 이름(코드) | 뜻 |
|------|-----------|----|
| 공지사항 | `notices`, API `/api/notices` | 분류 `category`: `NOTICE` 공지 · `EVENT` 이벤트 · `MAINTENANCE` 점검 |
| 자주 묻는 질문 | `faqs`, API `/api/faqs` | 분류 `category`: `DELIVERY` 배송 · `RETURN_EXCHANGE` 교환/반품 · `MEMBER` 회원 · `ORDER_PAYMENT` 주문/결제 |
| 공지 주소의 식별자 | `publicId` / `public_id` | `/notices/{publicId}`. 이관한 글은 옛 번호(`1`~`9`) 그대로, 새 글은 UUIDv7 |
| 게시 / 비공개 | `published` | `false` 면 쇼핑몰에 나오지 않고 상세는 404 |
| 게시일 | `postedOn` / `posted_on` | 화면에 보이는 날짜. 예약 게시가 아니다 |
| 표시 순서 | `sortOrder` / `sort_order` | FAQ 전용. 작은 숫자가 먼저 |

## 6-6. 상품 Q&A·재입고 알림·리뷰 공식 답글 (2026-12-25, gateway#461·#462·#465)
출처: `product.api` `V33__product_questions.sql`·`V34__restock_alerts.sql`·`V35__review_helpful_and_reply.sql`

OpenAI 키 없이 동작하는 상품별 고객↔판매자/관리자 문의 게시판(`product_questions`), 품절 옵션 재입고 알림(`restock_alerts`), 상품 리뷰 공식 답글(`product_reviews.reply_*`).

| 용어(화면) | 이름(코드) | 뜻 |
|------|-----------|----|
| 상품 Q&A | `product_questions`, API `/api/products/{id}/questions`·`/api/questions/**` | 외부 키 비의존 DB 기반 상품 문의. AI 카탈로그 추천(`/api/products/qa`)과 구별 |
| 질문 식별자 | `publicId` / `public_id` | UUID. 순번 PK 는 외부에 노출하지 않는다 |
| 질문 상태 | `status` | `OPEN` 답변 대기 · `ANSWERED` 답변 완료 |
| 답변 주체 | `answeredByRole` / `answered_by_role` | `ADMIN` 관리자 답변 · `SELLER` 판매자 답변 |
| 비밀글 | `secret` | `true` 면 작성자·해당 판매자·관리자 외에는 `masked=true`, 제목 `"비밀글입니다."`, 본문·답변 `null` |
| 재입고 알림 | `restock_alerts`, API `/api/restock-alerts/**` | 품절 옵션(`stockQuantity === 0`)의 재고 `0 → >0` 전환 시 알림함 발송 |
| 재입고 알림 상태 | `status` | `ACTIVE` 신청 중 · `NOTIFIED` 발송 완료 · `CANCELLED` 해지 |
| 리뷰 공식 답글 작성자 구분 | `replyAuthorType` / `reply_author_type` | `ADMIN` 관리자 답글 · `SELLER` 판매자 답글 |
| 리뷰 도움이 돼요 | `helpfulCount` / `helpfulByMe`, `product_review_helpful_votes` | 본인 리뷰 투표 불가(409), 1인 1회 멱등 |

## 7. 권한(역할)
출처: 역할 이름이 등장하는 곳 — `gateway`, `product.api`, `order.api`, `auth.api` 코드 + Keycloak realm

| 역할 | 용도 |
|------|------|
| `PRODUCT_MANAGER` | 상품/카탈로그 관리 API |
| `ORDER_MANAGER` | 주문 관리 API |

- 2026-08-22 이전에는 코드가 이 역할을 검사했지만 **Keycloak 에 역할 자체가 없어** RBAC 이 이름뿐이었다(수정·배포 완료). 새 역할을 만들면 **Keycloak realm 등록 + 검사하는 서비스 코드**를 같은 작업에서 함께 바꾼다.

## 8. 사용자 식별자
출처: 캐논 §3 "보안 / 인가" (posselect #210, #214)

| 이름 | 뜻 | 규칙 |
|------|----|------|
| `X-User-Id` | Keycloak `sub` | **소유자 키는 이것만.** 게이트웨이가 항상 덮어쓴다 |
| `X-User-Email` | 로그인 이메일 | 변경 가능하므로 **식별자로 쓰지 않는다** |
| `public_id` | 외부 노출용 ID (UUIDv7/ULID) | 새로 노출되는 리소스는 순번 PK 대신 이것 |

## 8-1. 판매자·파트너 (2026-09-28 확정, gateway#214)
| 이름 | 뜻 | 규칙 |
|------|----|------|
| `SELLER` / `sellers` | 상품을 파는 주체(자사 포함). 도메인 엔티티 | 코드·DB·API 필드는 전부 `seller` (`seller_id`, `SellerStatus`). `VENDOR` 쓰지 말 것 |
| `partner` | **외부 판매자가 쓰는 포털·인증 영역의 이름** | Keycloak realm `partner`, 호스트 `partner.posselect.com`, 저장소 `partner.front`, API 경로 `/api/partner/**`. 도메인 개념이 아니라 "입구" 이름이다 |
| `seller_id` (JWT 클레임) | partner realm 토큰이 가리키는 `sellers.id` | 데이터 범위 판정의 유일한 근거. 게이트웨이 헤더로 전달받지 않는다 |
| staff 역할 `PARTNER` | **직원** 역할 — 입점 심사·판매자 관리 담당 | 외부 파트너 계정이 아니다(외부 파트너는 partner realm). 이름이 겹치니 주의 |

## 8-2. 상품 판매 정책 (2026-09-29 확정, product.api#79)
상품 1개당 1행 `product_policies`. 상품 응답(`ProductResponse`, Redis 캐시)과 분리된 별도 리소스(`.../policy`).

| 이름 | 값 | 뜻 |
|------|----|----|
| `taxType` / `tax_type` | `TAXABLE` 과세 · `TAX_FREE` 면세 · `ZERO_RATED` 영세 | 부가세 과세 구분 |
| `kcCertType` / `kc_cert_type` | `NONE` 대상 아님 · `SAFETY_CERT` 안전인증 · `SAFETY_CONFIRM` 안전확인 · `SUPPLIER_CONFORMITY` 공급자적합성확인 | KC 인증 유형(전기·생활용품/어린이제품). 번호는 `kcCertNumber` |
| `shippingFeeType` / `shipping_fee_type` | `FREE` 무료 · `CONDITIONAL` 조건부 무료 · `PAID` 유료 | 배송비 정책. 조건부면 `freeShippingThreshold`(이 금액 이상 무료) |
| `shippingFee` | 원 | 기본 배송비(유료·조건부) |
| `shippingLeadDays` | 일 | 결제 후 출고까지 영업일 |
| `jejuExtraFee` / `islandExtraFee` | 원 | 제주 / 도서산간 추가 배송비 |
| `returnShippingFee` / `exchangeShippingFee` | 원 | 반품(편도) / 교환(왕복) 배송비 |
| `returnAddress` | 문자열 | 반품·교환 받을 주소 |
| `saleStartAt` / `saleEndAt` | 시각(없으면 제한 없음) | 판매 기간 |
| `maxPurchaseQuantity` | 개(없으면 제한 없음) | 1회 주문 최대 수량 |

- 상품의 기존 `freeShipping`(배지용 불리언)은 `shippingFeeType == FREE` 에서 파생해 맞춘다 — 둘이 어긋나지 않게.
- 오퍼(`offers.shipping_fee`/`lead_time_days`)는 3P 판매자별 조건 자리로 남겨 둔다. 지금 화면·검수가 보는 기준은 `product_policies`.

## 9. 미확정 용어 — 결정 시 여기 먼저
| 개념 | 후보 | 상태 |
|------|------|------|
| i18n 키 네이밍 | (예: `order.status.PAID`) | **미확정.** 프론트 i18n 실구현 0% — 첫 구현 PR 에서 규칙을 정해 여기 등록 |

## 10. 운영 규칙
- **enum 값·상태값을 추가/변경하는 PR 은 이 문서 갱신을 같은 작업에 포함**한다(PR 설명에 링크).
- 같은 개념을 서비스마다 다른 이름으로 만들지 않는다. 이미 갈라진 것을 발견하면 고치지 말고(범위 밖) 이슈로 남긴다.
- 뜻이 불명확한 값은 **추측으로 적지 않는다** — 코드 주석·이슈에서 근거를 찾아 적고, 없으면 "근거 없음"으로 둔다(캐논 §4-1).
- 정합성 점검: `~/msa/scripts/wiki-lint.sh --repo gateway`.
