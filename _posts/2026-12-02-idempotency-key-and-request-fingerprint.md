---
layout: post
title: "재전송해도 안전한 요청: 멱등키와 요청 지문"
date: 2026-12-02 09:00:00 +0900
categories: [til]
tags: [idempotency, api, offline-sync, backend, database]
---

오프라인 동기화 코드를 보다가, 서버가 멱등키 말고 **요청 본문의 해시**도 같이 저장하는 걸 봤다. 왜 키만으로는 부족한지 정리해 둔다.

## 문제: 응답이 사라지면 클라이언트는 모른다

요청은 서버에서 성공했는데 응답이 오는 길에 끊기면, 클라이언트는 실패로 보고 다시 보낸다. 결제나 생성 요청이면 두 번 반영된다.

## 멱등키: 같은 요청이면 저장해 둔 결과를 돌려준다

클라이언트가 요청마다 고유한 키(UUID)를 만들어 같이 보낸다. 서버는 처리 결과를 그 키와 함께 저장해 둔다.
같은 키가 다시 오면 다시 처리하지 않고 **저장해 둔 결과를 그대로 돌려준다(replay).**

클라이언트 쪽 규칙은 하나다. **키는 "시도"마다가 아니라 "의도"마다 만든다.**

```ts
// ❌ 재시도할 때마다 새 키 → 서버는 매번 새 요청으로 본다
await retry(() => api.post("/notes", body, { headers: { "Idempotency-Key": crypto.randomUUID() } }));

// ✅ 의도를 만들 때 키도 만들고, 큐에 같이 저장해서 재시도에도 그대로 쓴다
const op = { key: crypto.randomUUID(), body };
await queue.save(op);
await retry(() => api.post("/notes", op.body, { headers: { "Idempotency-Key": op.key } }));
```

## 핵심: 키와 함께 요청 지문을 저장한다

키만 저장하면 이런 일이 생긴다. 클라이언트 버그로 **같은 키를 다른 내용의 요청에 재사용**하면, 서버는 "이미 처리한 요청"이라며 옛 결과를 돌려준다. 클라이언트는 성공으로 알지만 새 변경은 어디에도 저장되지 않는다. 에러도 없이 데이터가 사라진다.

그래서 서버는 요청 본문의 해시(SHA-256 등, 이하 지문)를 키와 같이 저장하고, 다시 온 요청을 이렇게 나눈다.

| 키 | 지문 | 의미 | 응답 |
| --- | --- | --- | --- |
| 처음 봄 | - | 새 요청 | 처리하고 결과 저장 |
| 같음 | 같음 | 재전송 | 저장해 둔 결과를 그대로 반환 |
| 같음 | 다름 | 키 재사용 (클라이언트 버그) | **거절** |

"키 재사용"을 조용히 넘기지 않고 에러로 드러내는 게 포인트다. Stripe(API v1)도 들어온 파라미터를 원래 요청과 비교해서 다르면 에러를 낸다.

IETF `Idempotency-Key` 헤더 초안(draft-09, 2026-11 기준, 아직 RFC 아님)은 상태 코드를 이렇게 권한다(SHOULD).

| 상황 | 상태 코드 |
| --- | --- |
| 같은 키, 다른 본문 | `422 Unprocessable Content` |
| 같은 키의 원래 요청이 아직 처리 중 | `409 Conflict` |
| 키가 필요한 API인데 헤더가 없음 | `400 Bad Request` |

재밌는 건 초안에서 지문이 **선택(MAY)**이라는 점이다. 초안도 지문을 안 쓰는 서버는 다른 본문으로 키를 재사용해도 알아채지 못하고 중복으로 처리한다고 적어 두었다. 결국 `422`는 서버가 지문을 구현해야만 낼 수 있다.

## 키는 영원하지 않다

서버는 키를 무기한 보관하지 않는다. Stripe API v1은 최소 24시간 보관하고 그 뒤로는 지울 수 있다. 지워진 키로 다시 보내면 **새 요청으로 처리된다.** 그래서 Stripe는 재시도를 처음 요청 후 24시간 안으로 제한하라고 한다. 그 뒤에도 결과를 모르겠으면 새 키든 옛 키든 다시 보내지 말고, 조회해서 실제 결과를 확인하라고 한다.

참고로 Stripe API v2는 재시도 방식이 다르다. 같은 키로 30일 안에 다시 보내면 재전송으로 보고, 이미 성공한 작업은 다시 하지 않으며 실패했거나 일부만 된 작업은 다시 실행한다.

오프라인 큐처럼 며칠 뒤에 다시 보낼 수 있는 클라이언트라면 서버의 키 보관 기간을 꼭 확인해야 한다.

## 서버에서 하나 더: 동시에 같은 키가 오면

재시도가 빨라서 같은 키 요청 두 개가 동시에 들어오면, 둘 다 "처음 봄"으로 판단하고 둘 다 처리할 수 있다. 그래서 확인과 처리를 직렬화해야 한다.

- 대상 행을 `SELECT ... FOR UPDATE`로 잠그거나, 키 컬럼에 유니크 제약을 건다.
- 결과 저장은 실제 변경과 **같은 트랜잭션**에서 한다. 따로 하면 "변경은 됐는데 키 기록은 없는" 상태가 생긴다.

MySQL/MariaDB(InnoDB) 기본 격리 수준인 REPEATABLE READ에서는 **잠금을 키 조회보다 먼저** 잡아야 한다. 이 격리 수준에서는 트랜잭션 안의 일반 SELECT가 모두 **첫 읽기 시점의 스냅샷**을 본다. 키를 먼저 조회하면 그 순간 스냅샷이 정해진다. 그러면 잠금을 기다리는 사이 앞 요청이 키 기록을 커밋해도, 뒤 요청은 스냅샷 때문에 그 기록을 못 보고 또 처리한다. 잠금(`FOR UPDATE`)부터 잡으면, 잠금을 얻은 뒤의 첫 일반 SELECT에서 스냅샷이 정해지므로 앞 요청의 기록이 보인다.

참고로 MariaDB 11.6.2부터는 `innodb_snapshot_isolation`이 기본으로 켜져 있다(그 전 버전에서는 기본 OFF). 이 설정에서는 스냅샷 이후 다른 트랜잭션이 바꾼 행을 잠그려 하면 중복 처리 대신 `ER_CHECKREAD`(1020) 에러가 나고, 데드락처럼 트랜잭션 전체가 롤백된다. 순서가 틀렸을 때 조용히 중복 처리되느냐, 에러로 터지느냐는 버전과 설정에 따라 다르다. 기본값이 버전마다 다르니 MariaDB 문서도 이 값을 명시적으로 설정하라고 권한다. 어느 쪽이든 잠금을 먼저 잡는 게 답이다.

```text
1. 대상 행 잠금 (SELECT ... FOR UPDATE)   ← 가장 먼저
2. 키 조회 → 있으면 지문 비교 후 replay 또는 거절
3. 실제 변경
4. 키 + 지문 + 결과 저장                    ← 3과 같은 트랜잭션
```

## 정리

- 멱등키는 **의도마다** 만들고 재시도에는 같은 키와 같은 본문을 쓴다.
- 서버는 키와 함께 **요청 지문**을 저장해서 "재전송"과 "키 재사용"을 구분한다. 재사용은 거절한다(`422`). 표준 초안에서는 선택이지만, 이게 없으면 재사용을 알아챌 방법이 없다.
- 키에는 보관 기간이 있다. 그 기간이 지난 뒤의 재시도는 새 요청이 된다.
- 동시 요청은 잠금이나 유니크 제약으로 막고, 결과 기록은 변경과 같은 트랜잭션에 넣는다. REPEATABLE READ에서는 잠금이 먼저다.

## 참고

- [Idempotent requests - Stripe API](https://docs.stripe.com/api/idempotent_requests)
- [Idempotency - Stripe 저수준 에러 처리](https://docs.stripe.com/error-low-level)
- [API v2 overview: Idempotency - Stripe](https://docs.stripe.com/api-v2-overview)
- [The Idempotency-Key HTTP Header Field (draft-09) - IETF](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [REPEATABLE READ - MariaDB](https://mariadb.com/docs/server/reference/sql-statements/transactions/transactions-repeatable-read)
- [innodb_snapshot_isolation - MariaDB](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables)
- [SET TRANSACTION - MariaDB](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set-transaction)
